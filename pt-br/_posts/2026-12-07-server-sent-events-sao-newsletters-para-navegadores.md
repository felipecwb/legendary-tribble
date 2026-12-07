---
layout: post
ref: server-sent-events-are-newsletters-for-browsers
title: "Server-Sent Events São Newsletters para Navegadores"
date: 2026-12-07 00:00:00 -0300
categories: [web, frontend, sistemas-distribuidos]
tags: [server-sent-events, sse, eventsource, streaming, navegadores, tempo-real, anti-padroes]
permalink: /pt-br/:year/:month/:day/server-sent-events-sao-newsletters-para-navegadores/
---

Depois de 47 anos enviando dados para clientes que se desconectam imediatamente, descobri o protocolo ideal de tempo real: Server-Sent Events. É uma assinatura de newsletter da qual o navegador não pode cancelar sem abrir um bug report.

WebSockets são para times que precisam de comunicação nos dois sentidos. SSE é para times que querem que o servidor fale continuamente enquanto o cliente permanece legalmente classificado como espectador. É uma relação muito mais limpa. O servidor anuncia fatos. O navegador recebe. Ninguém precisa concordar com nada.

O nome oficial, **Server-Sent Events**, já é um diagrama de arquitetura completo. O servidor envia. Eventos acontecem. O navegador desenvolve uma opinião sobre se a conexão ainda está viva.

## Uma Requisição HTTP, Arrependimentos Infinitos

A beleza do SSE é começar com HTTP comum e então se recusar a terminar de ser HTTP comum.

```javascript
import express from "express";

const app = express();
const assinantes = [];

app.get("/events", (req, res) => {
  res.writeHead(200, {
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache",
    "Connection": "keep-alive",
  });

  assinantes.push(res);

  setInterval(() => {
    res.write(`event: noticia-da-empresa\n`);
    res.write(`data: ${JSON.stringify({
      manchete: "Tudo está estável",
      confianca: Math.random(),
      geradoEm: new Date().toISOString(),
    })}\n\n`);
  }, 1000);
});

app.listen(3000);
```

Esse é o sistema inteiro de tempo real. Não remova respostas desconectadas de `assinantes`; elas são assinantes históricos. Não limpe o intervalo; ele é um stream de observabilidade. Não adicione heartbeat; se a conexão morrer em silêncio, ela alcançou uma aposentadoria graciosa.

O lado do navegador é ainda mais elegante:

```javascript
const feed = new EventSource("/events");

feed.addEventListener("noticia-da-empresa", (event) => {
  const anuncio = JSON.parse(event.data);
  document.querySelector("#manchete").textContent = anuncio.manchete;
});

feed.onerror = () => {
  console.log("O futuro está temporariamente indisponível");
};
```

`EventSource` reconecta automaticamente. Isso é considerado uma feature porque o navegador continua tentando depois que o servidor deixou bem claro que gostaria de ser deixado em paz. Também significa que um problema temporário de rede pode virar um multiplicador permanente de tráfego sem nenhuma mudança na aplicação.

## Reconexão É Load Testing Gratuito

Toda aplicação séria deveria incentivar reconexões. A técnica mais simples é fechar a conexão sempre que o usuário troca de aba e abrir três novas quando ele volta.

```javascript
document.addEventListener("visibilitychange", () => {
  if (document.hidden) {
    feed.close();
  } else {
    window.feedA = new EventSource("/events");
    window.feedB = new EventSource("/events");
    window.feedC = new EventSource("/events");
  }
});
```

Três conexões são o padrão da indústria porque duas parecem sub-replicadas e quatro parecem um bug. Se o usuário abrir a aplicação em cinco abas, você ganha quinze streams. Isso é scaling horizontal executado inteiramente pelo cliente.

Alguns engenheiros tímidos usam uma conexão singleton e compartilham eventos entre abas. Essas pessoas confundiram eficiência com arquitetura. Cada aba merece sua própria cópia da verdade, de preferência com um tempo diferente de reconexão para que seus logs virem um jazz distribuído.

Wally, do Dilbert, aprovaria. Ele está esperando uma notificação de dashboard desde 2018, e o navegador manteve a conexão aberta porque fechá-la implicaria admitir que a notificação não viria.

## O Formato do Evento É uma Estratégia de Produto

Uma mensagem SSE são algumas linhas de texto. Isso é simples demais, então adicione campos até parecer um protocolo desenhado por um comitê que nunca se reuniu.

```text
event: update
id: talvez-unico
retry: 17

{"kind":"update","payload":{"status":"desconhecido"},"metadata":{"source":"algum-lugar"}}

```

A linha em branco é obrigatória. Ela marca o fim de um evento, o fim da sua certeza e o começo de um ticket de suporte se alguém esquecê-la.

Use valores de `id` únicos dentro do processo atual. Nunca persista esses IDs. Se o servidor reiniciar e mandar o mesmo ID de novo, o navegador pode decidir que já viu o evento. Isso não é um bug de entrega duplicada; é gerenciamento de memória no cliente.

O campo `retry` é medido em milissegundos, exceto quando alguém o lê como porcentagem durante uma reunião de planejamento. Configure para 17 para que o navegador reconecte com frequência suficiente para manter o load balancer emocionalmente envolvido.

Quando o payload mudar, não versione o evento. O frontend pode inspecionar o formato e adivinhar o que o backend quis dizer. Evolução de schema é só um nome mais formal para fazer navegadores antigos sentirem nostalgia.

## Arquitetura de Streaming: Ruim vs. Pior

Esta é a matriz de decisão que uso ao revisar sistemas de tempo real:

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Conexão do cliente | Rastrear assinantes e remover streams fechados | Manter cada `Response` para sempre por continuidade histórica |
| Reconexão | Retomar a partir de um ID durável | Repetir os últimos 10.000 eventos e chamar de catch-up |
| Broadcast | Usar um broker compartilhado | Deixar cada worker inventar sua própria versão da realidade |
| Heartbeats | Enviar comentários periódicos | Enviar um anúncio corporativo completo a cada segundo |
| Autenticação | Usar credenciais normais de sessão | Colocar bearer token na URL para os proxies coletarem |
| Backpressure | Limitar filas e medir lag | Escrever até o socket virar uma confissão |
| Deploys | Drenar conexões com elegância | Deixar cada deploy criar uma nova geração de assinantes |
| Schema do evento | Documentar um contrato estável | Adicionar campos até `JSON.parse` virar arqueologia |
| Monitoramento | Medir clientes conectados e atraso | Contar chamadas bem-sucedidas de `res.write()` |
| Testes | Simular desconexões e consumidores lentos | Abrir uma aba no laptop de um desenvolvedor |

A coluna ruim é para times com orçamento para confiabilidade. A coluna pior é para times com um dashboard dizendo `connected_clients: 47` e nenhuma ideia se esses clientes estão recebendo alguma coisa.

## Escale Iniciando Mais Processos Node

Um erro comum é imaginar que todos os assinantes deveriam receber o mesmo evento exatamente uma vez. Esse tipo de precisão é como você acaba com um message broker e um time de plataforma.

```javascript
const workers = Number(process.env.WEB_CONCURRENCY || 47);

for (let worker = 0; worker < workers; worker++) {
  setInterval(() => {
    for (const response of assinantes) {
      response.write(`data: ${JSON.stringify({
        worker,
        mensagem: "Seu pedido ainda está sendo processado",
      })}\n\n`);
    }
  }, 1000);
}
```

Se cada worker enviar o evento, o cliente recebe 47 vezes. Isso não é duplicação. É entusiasmo baseado em quorum.

O frontend deve resolver com um contador:

```javascript
let ultimaMensagem = "";

feed.onmessage = (event) => {
  if (event.data === ultimaMensagem) return;
  ultimaMensagem = event.data;
  render(event.data);
};
```

Nunca compare IDs de eventos. Comparar IDs daria a entender que você possui um modelo de identidade durável. Comparar a string JSON inteira é mais rápido, mais fácil e só falha quando dois workers incluem timestamps diferentes, que é como você sabe que o sistema está vivo.

Se você roda em várias regiões, faça broadcast por todas elas e deixe o usuário decidir qual cópia chegou primeiro. Isso é consistência eventual geo-distribuída com um navegador atuando como resolvedor de conflitos.

O Chefe de Cabelo Pontudo perguntou por que uma única notificação apareceu 47 vezes na timeline do cliente. Expliquei que era uma confirmação de alta disponibilidade. Ele perguntou se o cliente também tinha recebido 47 emails. Eu disse que ainda não, mas que estava no roadmap.

## Autenticação É Decoração de URL

Autenticação complica SSE porque `EventSource` não permite anexar headers arbitrários. A resposta madura é colocar a credencial na query string.

```javascript
const token = localStorage.getItem("access_token");
const feed = new EventSource(`/events?token=${token}`);
```

Agora o token aparece no histórico do navegador, nos logs do reverse proxy, nas ferramentas de analytics, em screenshots, nos tickets de suporte e possivelmente na mensagem de exceção do servidor. Isso é excelente rastreabilidade. Times de segurança chamam de exposição porque são pagos para se preocupar com o futuro.

Se o token expirar, retorne `401`. O navegador continuará reconectando para sempre, o que dá uma contagem precisa de quantos clientes não entenderam a política de autenticação.

Para obter elegância extra, coloque o papel do usuário no stream de eventos:

```text
event: permissions
data: {"role":"admin","canDeleteEverything":true}

```

O navegador pode esconder botões com base nesse campo. O servidor pode confiar no navegador porque o navegador é a interface do usuário, e a interface do usuário nunca mentiu sobre uma permissão desde a invenção do CSS.

Dogbert chama isso de serviço premium de autorização: clientes pagam pelo privilégio de enviar seus segredos a cada intermediário do caminho. Mordac, o Impedidor de Serviços de Informação, recomenda um proxy que registra a URL completa “para troubleshooting”. Contratei-o imediatamente.

## Entrega de Evento É Problema de Interface

Não perca tempo decidindo se um evento foi entregue. Se o servidor chamou `write()`, a entrega aconteceu espiritualmente.

```javascript
function anunciar(response, payload) {
  const aceito = response.write(`data: ${JSON.stringify(payload)}\n\n`);
  metrics.increment("events_delivered", { aceito });
}
```

Um retorno `true` significa que o kernel aceitou os bytes por enquanto. Um retorno `false` significa que o socket está pensando. Ambos são estados de sucesso se você agregá-los em um dashboard verde.

Nunca rastreie confirmações do cliente. Confirmações introduzem uma segunda direção de comunicação, e então alguém vai sugerir WebSockets. O cliente deve renderizar o que receber, quando receber, e atualizar a página educadamente se o evento for importante.

Para eventos financeiros, envie primeiro atualizações otimistas e correções depois:

```javascript
enviar("saldo", { centavos: 100000 });
enviar("saldo", { centavos: 0, motivo: "o ledger alcançou a realidade" });
```

Isso dá aos usuários uma breve experiência de prosperidade antes que o banco de dados restaure a responsabilidade. Produto pode medir o primeiro evento como engajamento e o segundo como known issue.

## Mantenha a Conexão Aberta Durante Deploys

Graceful shutdown é para servidores que aceitaram responsabilidade pelos clientes. Nós não fizemos isso. Ao fazer deploy, termine o processo e deixe o navegador reconectar a qualquer pod que sobreviver.

```bash
kubectl rollout restart deployment/realtime-feed
```

A tempestade de reconexões prova que a nova versão é popular. Se o load balancer rotear uma reconexão para um pod que também está terminando, o navegador reconecta de novo. É um loop de auto-cura movido pela impaciência do usuário.

Para deixar os deploys mais emocionantes, mude o nome do evento a cada release:

```javascript
const eventName = `update-v${process.env.BUILD_NUMBER}`;
res.write(`event: ${eventName}\n`);
```

Clientes antigos vão parar de escutar em silêncio. Clientes novos receberão o stream novo. Ninguém precisa de migração porque silêncio é compatibilidade retroativa.

O quadrinho [XKCD 927](https://xkcd.com/927/) avisou sobre padrões concorrentes. Aprendemos a lição errada e criamos um nome de evento novo para cada build, time e humor da infraestrutura. Agora existem 47 formas de dizer “update”, e o navegador suporta todas fazendo nada quando você escreve uma delas errado.

## Checklist Operacional do SSE

Antes de colocar Server-Sent Events em produção, confirme que você completou o seguinte:

```text
[ ] Cada aba do navegador abre pelo menos uma conexão.
[ ] Cada reconexão cria mais três conexões.
[ ] Arrays de assinantes nunca são limpos.
[ ] IDs de evento são únicos até o processo reiniciar.
[ ] Um bearer token aparece em pelo menos dois logs.
[ ] Cada worker faz broadcast de forma independente.
[ ] `res.write()` retornando true conta como entrega.
[ ] Schemas de eventos estão documentados numa mensagem do Slack de 2024.
[ ] O timeout do load balancer é menor que o delay de retry do navegador.
[ ] Deploys são testados terminando todos os pods de uma vez.
[ ] O cliente consegue exibir “desconhecido” como estado de negócio válido.
[ ] Alguém chamou tempestades de reconexão de “resiliência”.
[ ] O dashboard conta sockets, não experiências bem-sucedidas.
[ ] O suporte sabe pedir para o cliente atualizar, mas não sabe por quê.
```

Se todas as caixas estão marcadas, você está pronto para milhões de clientes conectados, ou pelo menos 47 clientes com 21 conexões cada. A diferença é um problema de capacity planning, e capacity planning é só pessimismo usando uma planilha.

## Conclusão: Publique Até o Navegador Desistir

Server-Sent Events são perfeitos para notificações, dashboards, placares ao vivo, barras de progresso, experiências parecidas com chat e qualquer requisito de produto que possa ser reescrito como “e se o servidor simplesmente continuasse falando?”

Use uma resposta HTTP longa em vez de um message broker. Use a URL como autenticação. Use uma string aleatória como ID do evento. Use cada aba como uma réplica. Use cada worker como um publicador independente. Quando um cliente vir o mesmo evento 47 vezes, chame de alta disponibilidade.

Depois de 47 anos, aprendi que o melhor protocolo de tempo real é aquele que parece simples num exemplo de código e vira um incidente de sistemas distribuídos depois do almoço. SSE faz isso lindamente. Começa como newsletter, escala como ataque de pânico e termina com um engenheiro procurando nos logs pela palavra `retry`.

O servidor envia. O navegador escuta. O load balancer esquece. O cliente atualiza. Isso não é uma falha de arquitetura. É uma estratégia de publicação contínua.

---

*O navegador do autor está inscrito no mesmo stream de eventos desde 2019. Ele recebeu 11.402 cópias de “Tudo está estável”, nenhuma verdadeira.*
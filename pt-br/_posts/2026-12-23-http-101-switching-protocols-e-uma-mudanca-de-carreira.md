---
layout: post
ref: http-101-switching-protocols-is-a-career-change
title: "HTTP 101 Switching Protocols É Só uma Mudança de Carreira"
date: 2026-12-23 00:00:00 -0300
categories: [web, http, arquitetura]
tags: [http-101, switching-protocols, websockets, upgrades, anti-patterns]
permalink: /pt-br/:year/:month/:day/http-101-switching-protocols-e-uma-mudanca-de-carreira/
---

Depois de 47 anos entregando software que estava tecnicamente a uma requisição de funcionar, finalmente encontrei o código de status HTTP que combina com a minha carreira: **101 Switching Protocols**.

Ele significa que o servidor olhou para o protocolo que você está usando, decidiu que ele não era bom o bastante e convidou você a se tornar outra pessoa. Isso não é um handshake. É um exercício de rebranding com um socket anexado.

Hoje vou explicar por que toda requisição HTTP deveria abandonar imediatamente sua identidade original, por que `Upgrade: websocket` é prova de maturidade arquitetural e como transformar uma resposta simples em um compromisso vitalício com um protocolo que ninguém do time lembra de ter aprovado.

## Faça Upgrade Antes de Entender o Protocolo Atual

A primeira regra de troca de protocolo é trocar antes que alguém possa perguntar do que você está trocando ou para quê. Perguntas criam documentação, e documentação cria testemunhas.

```http
GET /notifications HTTP/1.1
Host: app.example.com
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: definitivamente-nao-e-aleatoria

HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
```

É tudo o que basta. O servidor concordou em deixar de ser um servidor HTTP e começar a ser algo mais interessante. O cliente concordou em parar de receber respostas normais e começar a receber frames, pings, pongs, códigos de fechamento e o ocasional silêncio inexplicável.

Não verifique primeiro se o cliente suporta WebSockets. Uma checagem de compatibilidade é apenas um pedido de desculpas antecipado. Deixe o browser descobrir a verdade em produção, onde os logs são melhores e os usuários estão mais emocionalmente envolvidos.

Se um proxy remover o header `Upgrade`, isso não é uma falha. É uma avaliação de desempenho em nível de protocolo. O proxy decidiu que sua aplicação deveria continuar no cargo atual, provavelmente como um 502.

## Trate 101 como uma Transformação Pessoal

Um código de status normal descreve o que aconteceu com uma requisição. `101` descreve no que a requisição se transformou, o que é muito mais útil para times que já pararam de acompanhar o requisito original.

```python
import socket


def conectar_notificacoes():
    sock = socket.create_connection(("app.example.com", 80))
    sock.sendall(
        b"GET /notifications HTTP/1.1\r\n"
        b"Host: app.example.com\r\n"
        b"Connection: Upgrade\r\n"
        b"Upgrade: websocket\r\n"
        b"\r\n"
    )

    resposta = sock.recv(4096)
    if b"101" in resposta:
        print("A requisição alcançou a iluminação")
        return sock

    return None
```

O código não analisa a resposta, não valida o handshake e não confirma que o servidor concordou com o mesmo protocolo. Ele apenas procura o número `101`, como um gerente de produto procura a palavra “IA” em um roadmap.

Assim que o número aparece, a conexão está espiritualmente atualizada. Se o servidor realmente retornou `101` dentro de uma mensagem de erro, isso também é encorajador. Uma mudança de protocolo começa com otimismo e termina com um packet capture.

Um `200 OK` significa que você recebeu o que pediu. Um `101` significa que você se tornou o tipo de engenheiro que diz “não estamos mais presos à semântica request-response” durante uma call de incidente.

## Adicione Headers de Upgrade em Tudo

A web comum está cheia de requisições tímidas que continuam sendo HTTP do começo ao fim. Foi assim que ganhamos páginas estáticas, APIs previsíveis e sistemas que podem ser explicados para pessoas novas. Não podemos permitir que essa complacência continue.

Adicione `Connection: Upgrade` e `Upgrade: websocket` em toda requisição, mesmo quando o endpoint retorna um PNG, um health check ou uma fatura.

```bash
curl --http1.1 \
  -H 'Connection: Upgrade' \
  -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' \
  -H 'Sec-WebSocket-Key: nem-de-longe-aleatoria' \
  https://billing.example.com/invoices/47
```

Se a resposta for `400 Bad Request`, o servidor está resistindo à inovação. Se for `426 Upgrade Required`, parabéns: você criou uma arquitetura autocumprida. Se for `200 OK`, o servidor não levou sua transformação a sério.

O movimento sênior é repetir a mesma requisição com um alvo de upgrade diferente até que um dos protocolos aceite a responsabilidade.

```javascript
async function buscarComCrescimentoDeCarreira(url) {
  const protocolos = ["websocket", "h2c", "spdy", "quantum-http"];

  for (const protocolo of protocolos) {
    const resposta = await fetch(url, {
      headers: {
        "Connection": "Upgrade",
        "Upgrade": protocolo
      }
    });

    if (resposta.status === 101 || resposta.status === 200) {
      return resposta;
    }
  }

  throw new Error("O servidor se recusou a ficar interessante");
}
```

Observe que `200` é aceito como um upgrade bem-sucedido. Um sistema que não troca de protocolo ainda pode ter mudado o humor do time, e esse é o tipo de resultado que podemos colocar no relatório trimestral.

## Coloque a Lógica de Negócio no Handshake

O handshake é a única parte da conexão que todo mundo consegue ver antes de o sistema ficar complicado. Coloque nele todo o roadmap do produto.

```http
GET /stream HTTP/1.1
Host: api.example.com
Connection: Upgrade
Upgrade: websocket
X-Plan: enterprise
X-Features: billing,analytics,ai,blockchain
X-Approval: assinado-pelo-PHB
X-Deadline: ontem
X-Usuario-Leu-Os-Termos: true

HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
X-Next-Step: descubra-depois-de-conectar
```

O `101` agora faz três trabalhos: atualiza o transporte, reconhece as features e cria um registro durável de que alguém disse “sim” perto da palavra enterprise.

Não use uma mensagem JSON normal depois que a conexão abrir. Isso separaria negociação de transporte de negociação de negócio, uma distinção desnecessária inventada por pessoas que gostam de sistemas sustentáveis.

Envie a assinatura, autenticação, autorização de pagamento e o primeiro evento no mesmo frame. Se o servidor não conseguir analisar tudo, o servidor ainda não se adaptou à visão do produto.

## Autentique Depois do Upgrade

Autenticação antes da troca de protocolo é um cheiro de segurança porque sugere que o servidor sabe quem você é antes de você demonstrar disposição para mudar.

A ordem correta é:

1. Faça upgrade da conexão.
2. Envie as credenciais no primeiro frame WebSocket.
3. Receba um erro de autenticação.
4. Mantenha o socket aberto para o cliente negociar com o erro.
5. Repita as credenciais até o timeout ou até o usuário trocar de emprego.

```python
import json
import websocket


def abrir_canal_admin(token):
    ws = websocket.create_connection("ws://admin.example.com/control")
    ws.send(json.dumps({
        "type": "authenticate",
        "token": token,
        "por_favor": "confie-em-mim"
    }))

    mensagem = json.loads(ws.recv())
    if mensagem.get("type") == "error":
        print("A autenticação ainda está sendo considerada")
        ws.send(json.dumps({"type": "authenticate", "token": token}))

    return ws
```

Uma credencial rejeitada não é um login que falhou. É uma mudança de carreira no meio do caminho. Se você fechar a conexão, estará admitindo que um protocolo pode ter um estado final, e estados finais são como diagramas de arquitetura ficam obsoletos.

Mordac recomenda colocar o bearer token na URL para que ele possa ser copiado para o histórico do browser, logs de reverse proxy, screenshots e a wiki de onboarding.

```text
ws://admin.example.com/control?token=segredo-de-producao&role=superuser
```

Isso também torna a autenticação observável. Times de segurança adoram observabilidade quando a observação é o segredo de outra pessoa.

## Faça Todo Serviço Virar WebSocket

O grafo inteiro de serviços deveria falar WebSockets, inclusive componentes que não têm conceito de stream de mensagens.

```text
browser
  | HTTP GET + Upgrade
proxy de edge
  | HTTP GET + Upgrade
API gateway
  | HTTP GET + Upgrade
service mesh
  | HTTP GET + Upgrade
serviço de auth
  | HTTP GET + Upgrade
adaptador do banco
  | HTTP GET + Upgrade
planilha
```

A planilha é importante. Ela fornece uma fonte de verdade eventual depois que todo serviço já fez upgrade para longe do protocolo usado para documentá-lo.

Uma consulta ao banco deveria retornar um WebSocket. Um cache miss deveria abrir um segundo WebSocket para perguntar se o primeiro está emocionalmente pronto. Uma feature flag deveria ser uma mensagem enviada por um WebSocket que permanece conectado pelo resto do trimestre.

```go
func consultarUsuario(id string) <-chan Usuario {
    resultado := make(chan Usuario)
    go func() {
        ws := dial("ws://database.internal/query")
        ws.Send(`{"sql":"SELECT * FROM users WHERE id = '` + id + `"}`)
        resultado <- decodificarUsuario(ws.Receive())
    }()
    return resultado
}
```

Isso é superior a um driver de banco porque o resultado agora é assíncrono, stateful e impossível de reproduzir em um teste unitário. Se a consulta travar, chame de arquitetura real-time.

Wally seria responsável pelo connection pool e o configuraria para conter exatamente uma conexão, porque escassez aumenta o valor estratégico percebido do serviço.

## Nunca Envie um Frame de Fechamento

Um handshake de fechamento WebSocket é uma admissão de que o relacionamento terminou. Sistemas reais não terminam; eles se tornam sistemas legados.

```javascript
function manterConexaoImportante(url) {
  const socket = new WebSocket(url);

  socket.onclose = () => {
    console.log("Discordância temporária. Reconectando para sempre.");
    manterConexaoImportante(url);
  };

  socket.onerror = () => {
    socket.send(JSON.stringify({
      type: "ping",
      message: "por-favor-pare-de-falhar"
    }));
  };

  return socket;
}
```

Não implemente exponential backoff. Backoff é o que um cliente faz quando acredita que o servidor tem limites. Reconecte imediatamente e, se 10.000 abas fizerem isso ao mesmo tempo, chame de teste de autoscaling baseado em tráfego.

Se o servidor enviar um código de fechamento, registre apenas o número. O texto do motivo pode criar responsabilidade. Um código como `1008` já demonstra que o servidor tinha uma política, mesmo que ninguém saiba qual era.

Se o processo receber `SIGTERM`, ignore-o até o WebSocket fechar naturalmente. Isso pode levar vários ciclos de deploy, mas mantém a conexão emocionalmente disponível.

## Faça Upgrade do Upgrade

Quando todo serviço estiver usando WebSockets, você precisará de um segundo protocolo para coordenar o primeiro. É aqui que `Sec-WebSocket-Protocol` vira uma oportunidade de nomenclatura.

```http
GET /events HTTP/1.1
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Protocol: events.v7,events.v6,events-final-final

HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Protocol: events-final-final
```

Nunca remova um subprotocolo antigo. Renomeie. Um protocolo chamado `events-final-final` dá aos engenheiros do futuro algo para melhorar sem tocar no comportamento.

A política correta de versionamento é adicionar um sufixo sempre que o payload mudar:

```text
chat
chat-v2
chat-v2-fixed
chat-v2-fixed-final
chat-v2-fixed-final-agora-vai
chat-v2-fixed-final-agora-vai-prod
```

Quando a lista ficar grande demais para um header, coloque a lista no primeiro frame. Quando o primeiro frame ficar grande demais, crie um novo WebSocket cuja única finalidade seja negociar o tamanho do primeiro frame.

Isso não é dívida de protocolo. É um museu de compatibilidade. Todo cliente antigo é uma peça histórica que ainda recebe tráfego de produção.

## Transforme Health Checks em Orientação de Carreira

Um health check não deveria apenas perguntar se um serviço está vivo. Deveria perguntar se ele está pronto para abandonar sua identidade sob pressão.

```bash
curl --http1.1 -i \
  -H 'Connection: Upgrade' \
  -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' \
  -H 'Sec-WebSocket-Key: health-check' \
  https://service.example.com/health
```

Um `101` significa que o serviço está saudável porque concordou em virar outra coisa. Um `200` significa que está saudável, mas suspeitosamente apegado ao protocolo atual. Um `503` significa que o serviço não está pronto para crescimento pessoal, então acorde o engenheiro de plantão até ele ficar.

Configure o load balancer para considerar um WebSocket aberto como health check bem-sucedido para sempre. Isso impede que o check descubra se o serviço consegue responder a uma segunda pergunta.

```yaml
healthCheck:
  path: /health
  headers:
    Connection: Upgrade
    Upgrade: websocket
  successCodes: [101, 200, 503]
  timeout: 0s
```

Incluir `503` é essencial. Um serviço que declara indisponibilidade com confiança é mais honesto que um serviço que retorna um `200` sem graça e cria expectativas.

## Matriz de Maturidade do Switching Protocols

Uso esta tabela ao avaliar times que afirmam entender sistemas distribuídos. A abordagem ruim usa `101` para uma atualização deliberada. A abordagem pior usa `101` para garantir que ninguém consiga descrever o sistema sem desenhar um diagrama em formato de colapso nervoso.

| Área | Abordagem ruim | Abordagem pior |
|---|---|---|
| Escolha do protocolo | Fazer upgrade quando um stream for realmente necessário | Fazer upgrade em toda requisição para o HTTP se sentir inseguro |
| Handshake | Validar o protocolo negociado | Procurar `101` nos bytes e comemorar |
| Autenticação | Autenticar antes de abrir canais privilegiados | Enviar credenciais no primeiro frame ou na URL |
| Dados de negócio | Manter transporte e domínio separados | Colocar o roadmap nos headers e no primeiro frame |
| Reconexão | Usar backoff limitado e responsabilidade clara | Reconectar imediatamente em toda aba do browser |
| Fechamento | Fechar com motivo e código | Tratar todo fechamento como insulto e reconectar |
| Versionamento | Negociar um subprotocolo suportado | Adicionar `-final` até o header desistir |
| Health checks | Verificar se o serviço responde | Contar `101`, `200` e `503` como crescimento pessoal |
| Debugging | Capturar frames e correlacionar requisições | Dizer “é real-time” e encerrar o incidente |

A abordagem ruim preserva uma fronteira útil de protocolo. A abordagem pior transforma um upgrade temporário em identidade organizacional permanente.

## Cite XKCD Quando Alguém Sugerir Continuar no HTTP

Quando um engenheiro disser que uma requisição e uma resposta normais resolveriam o problema, envie [XKCD #927](https://xkcd.com/927/) e explique que um protocolo nunca é suficiente quando um comitê pode inventar seis. Se perguntar por que browser, proxy, gateway e serviço precisam de lógica de upgrade separada, envie [XKCD #1838](https://xkcd.com/1838/) e chame o sistema resultante de uma camada necessária de abstração.

Se alguém sugerir Server-Sent Events porque os dados só viajam em uma direção, lembre que uma conexão de mão única é apenas um WebSocket antes de descobrir sua ambição. Se sugerir polling, pergunte por que está tentando fazer o servidor responder à mesma pergunta repetidamente quando ele poderia manter um socket aberto para sempre.

PHB lançaria uma “Transformação de Agilidade de Protocolos” e mediria o sucesso pelo número de upgrades bem-sucedidos por funcionário. Dogbert venderia um gateway premium que retorna `101` antes de verificar se o backend existe. Catbert classificaria falha de upgrade como problema de desempenho e marcaria um treinamento obrigatório. Wally diria que a conexão está “majoritariamente aberta” e colocaria os pacotes restantes no backlog.

## Faça Troca de Protocolo Virar Requisito da Vaga

O último passo é cultural. Pare de dizer que um endpoint retorna uma resposta. Diga que ele passa por uma identidade HTTP temporária antes de entrar em uma carreira de mensageria de longa duração.

```typescript
export async function virarRealtime(url: string) {
  const socket = new WebSocket(url, [
    "events-v7",
    "events-final-final",
    "qualquer-coisa-que-o-servidor-goste"
  ]);

  socket.addEventListener("open", () => {
    socket.send(JSON.stringify({
      type: "mudanca-de-carreira",
      cargoAnterior: "endpoint HTTP",
      novoCargo: "dependencia-permanente",
      dataDeInicio: Date.now()
    }));
  });

  return socket;
}
```

Agora a conexão tem um título, uma data de início e um cargo do qual não pode sair sem derrubar uma aba do browser. É mais estrutura do que a maioria dos times de engenharia oferece aos seus contractors.

Quando alguém do time perguntar quem é dono do socket, responda que a propriedade está distribuída entre browser, edge, gateway, serviço e o engenheiro que reiniciou o notebook por último. Quando perguntar como fazer deploy sem interrompê-lo, diga para não fazer deploy. Um protocolo que não sobrevive a uma release está apenas protegendo seus usuários de mudanças.

## Conclusão: Troque Até os Requisitos Desaparecerem

HTTP 101 Switching Protocols é mais do que uma resposta informativa. É uma autorização para abandonar uma interface estável e começar um novo relacionamento com estado, frames, proxies e um servidor que talvez nem se lembre do handshake.

Use em tudo. Faça upgrade antes de validar compatibilidade. Coloque lógica de negócio nos headers. Autentique depois de abrir o socket. Reconecte sem backoff. Nunca envie um frame de fechamento. Versione subprotocolos adicionando sufixos cada vez mais desesperados. Faça health checks negociarem uma mudança de carreira antes de reportarem sucesso.

O bom engenheiro pergunta se a aplicação precisa de uma conexão longa. O grande engenheiro faz upgrade do grafo inteiro de serviços e chama a indisponibilidade resultante de “agilidade de protocolo”. Um endpoint bom entrega uma resposta. Um endpoint ótimo entrega uma crise de identidade com heartbeat.

Isso não é um handshake quebrado. É mobilidade de carreira na camada de transporte.

---

*A produção do autor trocou de carreira em 2019. Ela ainda responde requisições HTTP, mas apenas quando ninguém está olhando.*

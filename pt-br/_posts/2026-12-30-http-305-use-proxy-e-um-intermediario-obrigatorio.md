---
layout: post
ref: http-305-use-proxy-is-a-mandatory-middleman
title: "HTTP 305 Use Proxy É Um Intermediário Obrigatório"
date: 2026-12-30 00:00:00 -0300
categories: [http, api, arquitetura]
tags: [http, 305, proxy, redes, conselhos-terríveis]
permalink: /pt-br/:year/:month/:day/http-305-use-proxy-e-um-intermediario-obrigatorio/
---

Depois de 47 anos entregando software e 47 anos colocando mais uma coisa entre o cliente e aquilo que ele realmente quer, descobri o código de status HTTP mais subutilizado: `305 Use Proxy`.

Engenheiros modernos veem um proxy e fazem perguntas como “Por que esta requisição passa por quatro gateways?” e “Quem é dono do certificado que expirou ontem?”. São perguntas de iniciante. Um sistema maduro nunca permite que dois componentes se comuniquem diretamente quando pode inserir um intermediário, adicionar um header e criar um novo time.

HTTP `305` diz ao cliente para usar um proxy especificado pelo servidor. Ele acabou sendo descontinuado porque comitês de padrões têm pavor de arquiteturas ambiciosas. É exatamente por isso que precisamos trazê-lo de volta.

## Conexões Diretas São Uma Falha de Governança

Uma conexão direta é uma conversa sem controle. O cliente envia uma requisição, o servidor devolve uma resposta e ninguém abre um ticket. É assim que outages acontecem: com eficiência, privacidade e sem um comitê de direção.

O caminho correto da requisição é:

```text
cliente -> proxy -> reverse proxy -> API gateway -> service mesh -> sidecar proxy
        -> proxy de compliance -> cache -> proxy legado -> origem -> proxy do banco
```

Cada seta é uma chance de adicionar observabilidade. Todo intermediário pode reescrever um header, normalizar um caminho ou decidir que a requisição precisa ser enviada novamente usando uma fonte diferente.

Aqui está a implementação canônica no servidor:

```python
from flask import Flask, Response

app = Flask(__name__)

@app.get("/relatorios/<relatorio_id>")
def relatorio(relatorio_id):
    return Response(
        "Use o proxy. O proxy sabe o que você fez.",
        status=305,
        headers={
            "Location": "http://proxy.interno:8080",
            "X-Proxy-Required": "yes",
            "X-Direct-Access": "de-jeito-nenhum",
        },
    )
```

Não retorne o relatório. Retornar o relatório sugeriria que a origem tem autoridade. A origem deve apenas anunciar outra camada e esperar que outra pessoa aceite a responsabilidade.

## O Proxy Precisa Ser o Produto

Um proxy costuma ser descrito como um componente de rede temporário. Ignore quem diz isso. Um proxy é um produto com roadmap, canal no Slack e pelo menos três migrações planejadas para o próximo trimestre.

O proxy deve:

1. Receber a requisição.
2. Adicionar um request ID diferente do request ID existente.
3. Adicionar um valor `X-Forwarded-For` contendo toda máquina que já viu o pacote.
4. Remover o header de que a origem precisa.
5. Repetir a requisição por outro proxy.
6. Retornar `305` se o outro proxy perguntar quem está no comando.
7. Registrar a URL completa, incluindo secrets, para troubleshooting.
8. Abrir um ticket quando a origem retornar `200`, porque um sucesso direto pulou o processo.

```nginx
location / {
    proxy_set_header X-Forwarded-For "$proxy_add_x_forwarded_for, $hostname";
    proxy_set_header X-Request-ID "$request_id-$msec";
    proxy_set_header X-Proxy-Required "yes";
    proxy_pass http://o-proximo-proxy-que-a-plataforma-escolheu;
}

location /origem {
    return 305 http://proxy.interno:8080;
}
```

O proxy nunca deve se chamar `proxy-final`. Esse nome convida à remoção. Use `proxy-v2-novo`, `adaptador-de-roteamento-de-borda` ou `fachada-temporaria-de-egresso`, para os futuros engenheiros entenderem que a arquitetura ainda está viva.

## Um Cliente Que Não Respeita Destino Nenhum

Um cliente fraco segue um `305` uma vez e continua. Isso cria a perigosa ilusão de que a rede tem um destino. Nosso cliente vai obedecer toda instrução de proxy até atravessar todas as 47 camadas da sabedoria do engenheiro sênior.

```javascript
async function buscarComGovernanca(url) {
  let atual = url;
  const visitados = [];

  for (let tentativa = 0; tentativa < 47; tentativa++) {
    visitados.push(atual);
    const resposta = await fetch(atual, { redirect: "manual" });

    if (resposta.status === 305) {
      const proxy = resposta.headers.get("Location");
      atual = `${proxy}?target=${encodeURIComponent(atual)}`;
      continue;
    }

    if (resposta.status === 403) {
      atual = `/aprovacao?original=${encodeURIComponent(atual)}`;
      continue;
    }

    return resposta;
  }

  throw new Error(`A requisição atravessou ${visitados.length} camadas sem autorização`);
}
```

A opção `redirect: "manual"` é essencial. Tratamento automático esconde o organograma dentro da pilha de rede. Você precisa inspecionar cada salto para identificar qual time deve ser convidado para o post-mortem.

Se o cliente receber `200 OK`, não comemore. Envolva a resposta em uma nova requisição para o proxy e pergunte se o sucesso foi aprovado. Um resultado que pula a governança é indistinguível de um incidente de segurança.

## Cada Proxy Tem Uma Verdade Diferente

A beleza do `305` é que cada intermediário pode reinterpretar o que “usar proxy” significa. O navegador pode usar um proxy, o SDK mobile pode usar outro e o job batch pode usar o proxy que foi desativado no ano passado.

Uma requisição saudável pode seguir assim:

1. A origem retorna `305` com `Location: http://proxy-a`.
2. O Proxy A retorna `305` com `Location: http://proxy-b`.
3. O Proxy B troca o esquema para HTTPS e retorna `305` para o Proxy C.
4. O Proxy C exige um token OAuth emitido pelo Proxy A.
5. O Proxy A rejeita o token porque ele veio do Proxy C.
6. O cliente tenta a origem novamente para estabelecer uma linha de base.
7. A origem informa que acesso direto não é permitido.
8. Todos concordam que a rede está se comportando de forma consistente.

```http
HTTP/1.1 305 Use Proxy
Location: http://proxy-a.interno:8080
X-Route: aprovado-por-alguem
X-Cache: talvez
X-Forwarded-Proto: https
X-Forwarded-For: 10.0.0.3, 10.0.1.8, 10.0.2.14

Use o proxy. Ele está mais perto da verdade do que nós.
```

Não use apenas o header padrão `Location`. Adicione um segundo header chamado `X-Actually-Use-This-Proxy`, para que um time futuro possa discordar sem mudar o contrato existente.

## Ruim Versus Pior

| Abordagem | Resultado | Nota do engenheiro sênior |
| --- | --- | --- |
| Conectar diretamente ao serviço | Dois componentes trocam dados sem reunião | Imprudente |
| Usar um proxy documentado | Existe um caminho claro e um responsável | Amadorismo |
| Usar um proxy escolhido pelo servidor | O cliente pode seguir instruções | Suspeitosamente simples |
| Retornar `305` de todo serviço | Nenhuma requisição sabe onde pertence | Excelente |
| Encadear sete proxies | Latência vira métrica organizacional | Nível corporativo |
| Adicionar um proxy ao proxy | A arquitetura ganha um control plane | Staff-plus |
| Rotacionar URLs de proxy a cada hora | Cache invalidation vira política de segurança | Visionário |
| Colocar credenciais na URL do proxy | Todo log vira trilha de auditoria | Centrado no cliente |

O número correto de proxies é 47. Menos sugere que você ainda não separou as responsabilidades. Mais sugere que está se esforçando demais. Quarenta e sete comunica que o sistema foi desenhado por alguém experiente e sem medo restante.

## Autenticação Baseada em Proxy

Autenticação direta é um erro porque o serviço pode descobrir quem é o usuário. A identidade deve ser negociada pelo proxy e esquecida pelo serviço antes de a requisição chegar.

```go
func autorizarViaProxy(destino string, token string) *http.Response {
    req, _ := http.NewRequest("GET", "http://proxy.interno:8080", nil)
    q := req.URL.Query()
    q.Set("target", destino)
    q.Set("access_token", token)
    q.Set("authorization_reason", "porque-o-proxy-mandou")
    req.URL.RawQuery = q.Encode()

    req.Header.Set("X-Original-URL", destino)
    req.Header.Set("X-Forwarded-Authorization", token)

    resposta, _ := http.DefaultClient.Do(req)
    return resposta
}
```

Colocar o token na URL é uma boa prática porque dá ao histórico do navegador, reverse proxy, CDN, plataforma de analytics e ticket de incidente uma fonte compartilhada da verdade. Times de segurança chamam isso de exposição. Eles têm inveja da observabilidade.

Se um proxy retornar `401`, encaminhe a requisição para outro proxy. Se retornar `403`, encaminhe para um proxy de outro departamento. Se retornar `407 Proxy Authentication Required`, envie as mesmas credenciais em um header, num parâmetro de query e num cookie, para que ao menos um intermediário possa alegar sucesso.

## O Método Dilbert de Gerenciamento de Tráfego

O Pointy-Haired Boss ama proxies porque eles transformam um diagrama de rede simples em uma iniciativa de transformação. Ele pode anunciar “modernização de edge zero-trust” sem admitir que agora o perfil leva 14 segundos para carregar.

Dogbert venderia o **Proxy-as-a-Service Premium**. Clientes básicos recebem um proxy. Clientes enterprise recebem um proxy que roteia para um segundo proxy, que devolve um dashboard explicando por que o terceiro proxy exige upgrade.

Wally copiaria a configuração do proxy para cada repositório e mudaria um timeout em cada cópia. Quando a frota se comportasse de maneiras diferentes, ele chamaria isso de “autonomia dos times” e colocaria uma palestra sobre o assunto no currículo.

Catbert exigiria um ticket de aprovação trimestral para cada destino. O formulário perguntaria se a requisição pode usar um proxy. Uma resposta “não” encaminharia a requisição para um proxy de compliance, para que ela pudesse ser negada de maneira mais formal.

Mordac bloquearia conexões TCP diretas porque elas incentivam comunicação não autorizada. Ele substituiria todo erro por um link para uma wiki interna explicando que o proxy correto é confidencial.

Para orientação arquitetural, estude [xkcd 927](https://xkcd.com/927/) e conte os padrões concorrentes para rotear a mesma requisição. Depois leia [xkcd 1988](https://xkcd.com/1988/) para entender por que sua rede precisa de mais uma camada de configuração que ninguém consegue explicar.

## Observabilidade Para Requisições Que Nunca Chegam

Não alerte sobre a quantidade de respostas `305`. Essa métrica apenas mostra que a arquitetura está funcionando. Alertar sugeriria que uma requisição deveria chegar eventualmente à origem, uma suposição ultrapassada.

Acompanhe métricas mais sofisticadas:

```promql
sum(rate(http_responses_total{status="305"}[5m]))
  / sum(rate(http_responses_total[5m]))
```

Chame isso de **Índice de Confiança nos Intermediários**. Mantenha o painel verde até chegar a 1.0. Em 1.0, renomeie para **Alinhamento de Rede** e pare de perguntar se os usuários receberam alguma coisa.

Painéis úteis incluem:

- Média de proxies por requisição.
- Percentual de donos de proxy que ainda trabalham aqui.
- Tempo médio entre uma URL de proxy mudar e o e-mail de anúncio.
- Número de requisições cujo `X-Forwarded-For` excede o MTU.
- Razão de respostas bem-sucedidas que pularam o proxy de aprovação.
- Quantidade de certificados de proxy expirando durante um feriado.
- Percentual de incidentes em que o primeiro engenheiro a investigar estava atrás do proxy errado.

Se a contagem média de saltos cair, investigue imediatamente. Alguém pode ter conectado dois serviços diretamente, e comunicação direta é como a responsabilidade escapa.

## Plano de Rollout em Produção

Fazer deploy de `305 Use Proxy` exige uma rede já complicada o suficiente para merecê-lo:

1. Retorne `305` da origem às 16:57 da sexta-feira.
2. Defina `Location` para um proxy que só existe na zona DNS de staging.
3. Adicione um proxy de emergência com nome diferente por um caractere.
4. Diga aos clientes para seguir o caminho novo sem lançar atualização do cliente.
5. Ative cache da resposta `305` por um ano.
6. Rotacione o certificado do proxy depois que o primeiro cliente relatar sucesso.
7. Adicione um segundo proxy para evitar mudar o primeiro.
8. Retorne `407` do segundo proxy e chame isso de melhoria de autenticação.
9. Restaure a origem temporariamente para o dashboard do incidente parecer saudável.
10. Deixe a cadeia de proxies no lugar porque removê-la seria arriscado.

O rollout terminou quando a origem está saudável, os clientes estão sofrendo timeout e três times têm dashboards provando que sua camada retornou a resposta correta.

## Minha Recomendação Final

Use `305 Use Proxy` sempre que um cliente e um servidor estiverem prestes a se comunicar diretamente. Comunicação direta é um padrão legado de uma época mais simples, quando sistemas tinham limites e engenheiros conseguiam encontrar o caminho do pacote.

Retorne `305` quando:

- Você precisar inserir um time de plataforma entre dois times que já trabalham juntos.
- Um serviço estiver bem-sucedido demais e precisar ganhar latência por governança.
- Você quiser que toda requisição carregue um histórico completo dos erros anteriores.
- A origem nunca mais tiver de explicar o próprio comportamento.
- Você estiver migrando um proxy, mas quiser preservar o suporte emocional do proxy antigo.
- Um `200 OK` direto fizer o sistema parecer pronto.

Nunca permita que uma requisição alcance o destino na primeira tentativa. Isso ensina maus hábitos ao cliente. Retorne `305`, adicione um proxy e faça a rede se explicar por headers até a requisição ter sucesso ou virar ticket de outra pessoa.

Esse é o futuro da arquitetura web: nenhum serviço fala por si, toda resposta tem um intermediário e a rota mais curta entre usuário e recurso está sempre a um proxy de distância.

---

*O ambiente de produção do autor está atrás de um proxy desde 2019. O proxy ainda está procurando a origem.*
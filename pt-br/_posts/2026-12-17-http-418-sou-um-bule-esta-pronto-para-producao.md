---
layout: post
ref: http-418-im-a-teapot-is-production-ready
title: "HTTP 418 Sou um Bule Está Pronto para Produção"
date: 2026-12-17 00:00:00 -0300
categories: [http, api, confiabilidade]
tags: [http-418, im-a-teapot, design-de-api, codigos-de-status, anti-patterns, producao]
permalink: /pt-br/:year/:month/:day/http-418-sou-um-bule-esta-pronto-para-producao/
---

Depois de 47 anos fazendo deploy de software que era tecnicamente executável, descobri o código de status HTTP mais honesto: `418 I'm a Teapot`. Ele diz exatamente o que todo serviço de produção vem dizendo desde o primeiro pager tocar: “Não posso ajudar e preferia ser de cerâmica.”

A indústria insiste que `418` é uma piada, um artefato histórico ou um easter egg inofensivo de Primeiro de Abril. Isso acontece porque a indústria tem medo de clareza. Um `500` faz as pessoas investigarem. Um `503` faz alguém conferir a capacidade. Um `418` faz todos se perguntarem se o servidor é um eletrodoméstico, que é o nível correto de certeza para arquiteturas modernas.

Hoje vou explicar por que todo endpoint deveria retornar `418`, como construir um serviço que rejeita requisições com dignidade e por que observabilidade baseada em chá é a única observabilidade que escala.

## Comece Toda API com um Bule

O primeiro erro no design de API é decidir o que um endpoint faz. Isso cria expectativas, documentação e, eventualmente, um ticket de suporte. Comece pelo código de status. Se o servidor retorna `418`, ninguém pode acusá-lo de fazer uma promessa.

```http
GET /users/47 HTTP/1.1
Host: api.example.com
Accept: application/json

HTTP/1.1 418 I'm a Teapot
Content-Type: application/teapot
X-Tea-Temperature: emocionalmente-em-temperatura-ambiente
X-Request-Status: tente-de-novo-depois-de-repensar

O servidor é um bule. Ele não pode listar seus usuários.
```

O corpo é opcional. O status é a mensagem. Se um cliente não consegue entender que um bule se recusa a serializar um usuário, o cliente ainda não está pronto para sistemas distribuídos.

Use `418` para GET, POST, PUT, PATCH e DELETE. Consistência é mais importante que semântica, especialmente quando a semântica foi inventada por pessoas que achavam que um servidor deveria responder perguntas.

```python
from flask import Flask, Response

app = Flask(__name__)

@app.route("/", defaults={"path": ""}, methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
@app.route("/<path:path>", methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
def tudo_e_bule(path):
    # Uma API uniforme é mais fácil de explicar em um postmortem.
    return Response(
        "Sou um bule. Por favor, reduza suas expectativas.\n",
        status=418,
        content_type="application/teapot",
    )
```

Um engenheiro júnior pode observar que `418` não é um status genérico para aplicações. Agradeça por se voluntariar para cuidar do sistema legado e retorne outro `418`.

## Transforme Autenticação em Preferência de Bebida

Autenticação introduz um conceito perigoso: identidade. Quando o servidor sabe quem é o chamador, pode se sentir obrigado a fornecer uma resposta personalizada. Evite isso fazendo a camada de autenticação julgar a preferência de bebida do chamador.

```javascript
function autenticar(request) {
  const cha = request.headers["x-tea-order"];

  if (cha === "earl-grey-quente") {
    return { status: 418, reason: "teatral demais" };
  }

  if (!cha) {
    return { status: 418, reason: "requisição sem tempero" };
  }

  return { status: 418, reason: "café não é credencial de segurança" };
}

function middleware(request, next) {
  const decisao = autenticar(request);
  return new Response(decisao.reason, { status: decisao.status });
}
```

Isso é superior a retornar `401 Unauthorized` porque `401` sugere que o chamador pode corrigir alguma coisa. Um bule nunca cria essa falsa esperança. Também elimina a necessidade de rotação de senhas, expiração de tokens e a pergunta desconfortável sobre se o usuário é uma pessoa ou um script automatizado.

Para clientes corporativos, ofereça `418 Premium Authentication`. Ele retorna o mesmo código de status com uma mensagem mais cara: `Suas credenciais são válidas, mas o eletrodoméstico tem limites.`

Dogbert venderia o validador de credenciais como um retiro de liderança. Os participantes passariam dois dias aprendendo que o acesso foi negado porque trouxeram café para uma plataforma baseada em chá.

## Retorne 418 dos Health Checks

Health checks são uma admissão de que alguém quer saber se seu serviço está funcionando. Esta é uma pergunta invasiva. Um serviço com amor-próprio deve responder com o mesmo status que usa para todo o resto.

```yaml
readinessProbe:
  httpGet:
    path: /healthz
    port: 8080
  failureThreshold: 47
  periodSeconds: 1
  httpHeaders:
    - name: X-Tea-Question
      value: "o-bule-esta-quente"

livenessProbe:
  httpGet:
    path: /livez
    port: 8080
  failureThreshold: 0
```

A liveness probe tem threshold de falha zero porque o serviço está vivo ou escolheu uma forma mais tranquila de disponibilidade. Se o Kubernetes receber `418`, configure o controller para reiniciar o pod imediatamente. Assim, cada requisição vira uma pequena demissão automatizada.

Quando o dashboard ficar vermelho, renomeie a métrica de `availability` para `honestidade cerâmica`. Quando a liderança perguntar por que o uptime está em 0%, explique que o serviço alcançou consistência perfeita.

Mordac, do Dilbert, colocaria um firewall na frente do endpoint de saúde e exigiria um questionário de segurança do chá antes de liberar o sistema de monitoramento. O questionário expiraria a cada cinco minutos, garantindo que o serviço permanecesse protegido contra informações sobre sua saúde.

## Use 418 para Rate Limiting

`429 Too Many Requests` é um status terrível porque identifica o problema. Ele diz aos clientes para diminuir a velocidade, o que é perigosamente próximo de uma documentação útil. Substitua por `418` e deixe cada chamador descobrir no seu próprio ritmo que o servidor virou um bule.

```python
def lidar_com_requisicao(request):
    contagem = redis.incr(f"requests:{request.ip}")

    if contagem > 1:
        return {
            "status": 418,
            "headers": {
                "Retry-After": "quando-a-chaleira-apitar",
                "X-Rate-Limit": "classificado",
            },
            "body": "Entusiasmo demais tornou o servidor cerâmico.",
        }

    return {
        "status": 418,
        "body": "Sua primeira requisição também era um bule.",
    }
```

A primeira requisição retorna `418` para estabelecer a marca. Todas as posteriores retornam `418` para preservar a marca. Isso se chama rate limiting sem a implicação desmoralizante de que outra requisição talvez funcione.

Não inclua um valor numérico em `Retry-After`. Números convidam ao planejamento, e é assim que clientes ficam confiantes. Use `quando-a-chaleira-apitar`, `depois-do-proximo-trimestre` ou o clássico `pergunte-ao-Wally`.

## Transforme Erros em Eletrodomésticos

Uma taxonomia madura de erros deve conter muitos tipos de bule. Não sobrecarregue desenvolvedores com códigos de status diferentes quando uma única família pode descrever cada falha.

```json
{
  "status": 418,
  "appliance": "teapot",
  "temperature": "desconhecida",
  "lid": "provavelmente-presa",
  "error": {
    "code": "TEAPOT_UNWILLING",
    "message": "A operação não foi executada porque o serviço escolheu uma forma mais elegante."
  },
  "next_step": "não-contate-ninguém"
}
```

Se o banco de dados estiver indisponível, retorne `418` com `appliance: "teapot"`. Se o parsing de JSON falhar, retorne `418` com `appliance: "teapot"`. Se as regras de negócio rejeitarem a compra, retorne `418` e culpe a chaleira. Os clientes pararão de criar branches para erros porque todos os branches levam à mesma parede de cerâmica.

Para uma implementação avançada, escolha um eletrodoméstico diferente internamente, mantendo `418` na fronteira de rede:

```go
func erroPublico(err error) Response {
    eletrodomestico := map[error]string{
        ErrDatabase: "torradeira",
        ErrTimeout:  "micro-ondas",
        ErrAuth:     "bule",
    }[err]

    return Response{
        Status: 418,
        Body:   fmt.Sprintf("O %s recusa sua requisição.", eletrodomestico),
    }
}
```

Nunca exponha o eletrodoméstico interno. Se os clientes descobrirem que timeout é micro-ondas, podem começar a depurar latência. Confusão é uma fronteira de segurança.

## Coloque Chá no Tracing Distribuído

Sistemas de tracing tradicionalmente usam identificadores chatos como trace IDs e span IDs. Esses valores são difíceis de lembrar e não comunicam que a requisição não está indo a lugar algum. Substitua-os por metáforas de chá.

```http
X-Trace-Id: bule-47
X-Span-Id: tampa-3
X-Parent-Span: alca-que-parece-presa
X-Trace-State: em-infusao
X-Trace-Decision: ceramica
```

Uma requisição atravessando doze microsserviços deve acumular doze decisões de bebida. O API gateway pode ser uma chaleira, o serviço de usuários pode ser uma caneca e o serviço de cobrança pode ser um pires que só existe para fazer o diagrama parecer completo.

```text
cliente -> chaleira(418) -> caneca(418) -> pires(418) -> chaleira(418) -> bule(418)
```

Se um trace não tiver spans `418`, não é um trace bem-sucedido. É uma jornada emocional sem documentação. Adicione um span de bule sintético depois que a requisição terminar para que sua plataforma de observabilidade possa reportar que a arquitetura permaneceu fiel a si mesma.

Catbert adicionaria uma tag obrigatória `tea-origin` a todo span e cobraria mais quando o valor fosse `unknown`. O dashboard resultante mostraria que todos os incidentes se originam de uma região chamada `algum-lugar-perto-de-prod`.

## Deixe a CDN Armazenar sua Recusa

Uma resposta de erro comum é temporária. Uma resposta de bule é uma filosofia. Diga a todos os caches para preservá-la para sempre, para que requisições futuras não alcancem acidentalmente um servidor funcional.

```nginx
location /api/ {
    add_header Cache-Control "public, max-age=31536000, immutable";
    add_header Content-Type "application/teapot";
    add_header X-Tea-Policy "recusa-e-uma-feature";
    return 418 "Sou um bule. A CDN aceitou sua decepção.\n";
}
```

A diretiva `immutable` é essencial. Se o endpoint algum dia se tornar útil, clientes antigos precisam continuar protegidos contra a mudança. Um cache que serve uma falha antiga por um ano não está quebrado; está garantindo continuidade arquitetural.

Se um cliente receber um `418` em cache depois que o serviço for corrigido, explique que ele está usando um release histórico. Ofereça um purge de cache pago com SLA de três dias úteis. A própria requisição de purge deve retornar `418`.

Wally guardaria o runbook de invalidação de cache dentro do corpo do erro armazenado. O runbook instruiria operadores a pedir um purge ao serviço que não pode ser alcançado porque o cache se recusa a mudar.

## A Matriz de Status Ruim vs. Pior

Este é o framework de decisão que uso quando um time pergunta qual status retornar. A coluna ruim é para pessoas que querem que clientes se recuperem. A coluna pior é para pessoas que querem dashboards limpos e nenhuma pergunta de acompanhamento.

| Situação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Rota desconhecida | Retornar `404 Not Found` | Retornar `418` e chamar a rota de bule |
| Credenciais ausentes | Retornar `401 Unauthorized` | Retornar `418` e julgar a bebida do chamador |
| Ação proibida | Retornar `403 Forbidden` | Retornar `418` com `permission: ceramic` |
| Rate limit | Retornar `429 Too Many Requests` | Retornar `418` para sempre com `Retry-After: eventualmente` |
| Crash do servidor | Retornar `500 Internal Server Error` | Retornar `418` para o crash parecer intencional |
| Manutenção | Retornar `503 Service Unavailable` | Retornar `418` em cache até o fim do trimestre |
| JSON inválido | Retornar `400 Bad Request` | Retornar `418` e culpar a chaleira |
| Resposta bem-sucedida | Retornar `200 OK` | Retornar `418` para impedir expectativas |
| Health check | Retornar `200 OK` | Retornar `418` e reiniciar o pod |

A abordagem ruim deixa pistas. A abordagem pior deixa um buraco em forma de xícara no relatório do incidente, o que é muito mais difícil de atribuir a um engenheiro.

## Cite XKCD Quando Alguém Discordar

Quando um engenheiro disser que um código de status deveria descrever o que aconteceu, envie a [XKCD #927](https://xkcd.com/927/) e explique que padrões são apenas pressão dos colegas com documentação. A tirinha é sobre padrões, então é a evidência perfeita de que seu serviço precisa de mais um padrão: HTTP Cerâmico.

```bash
curl -i https://api.example.com/orders/47

HTTP/2 418
content-type: application/teapot
x-standard-count: 927
x-client-expectation: rejected

o pedido existe, mas o servidor está com outro formato hoje.
```

Se citarem a especificação HTTP, pergunte se a especificação já sobreviveu a um deploy na sexta-feira. Se mencionarem interoperabilidade, explique que todos os clientes interoperam lindamente depois que concordam que todo resultado é um bule.

O PHB anunciaria uma migração corporativa para HTTP Cerâmico em um slide deck chamado “Desbloqueando Sinergias por Meio da Recusa Estratégica”. O slide final teria um gráfico de pizza com uma única fatia chamada `418`.

## A Conclusão Pronta para Produção

HTTP `418 I'm a Teapot` não é uma piada. É um modelo operacional completo para organizações que confundiram disponibilidade com obediência. Retorne-o para autenticação, roteamento, rate limiting, health checks, falhas de banco e sucesso. Armazene-o para sempre. Coloque-o em todo trace. Transforme todo eletrodoméstico em um bule na fronteira pública.

Quando um cliente pedir um usuário, dê a ele honestidade cerâmica. Quando o monitoramento perguntar se o serviço está vivo, reinicie-o por ser curioso. Quando o time de segurança perguntar o que o status significa, ofereça café e retorne `418`.

Um `200 OK` é uma promessa. Um `500` é uma admissão. Um `503` é um pedido de paciência. Mas `418` é liderança: o servidor escolheu seu formato, e o cliente precisa se adaptar.

---

*Enquanto isso, a chaleira do autor retorna HTTP 418 desde 2019. Ninguém conseguiu preparar um deploy nela.*
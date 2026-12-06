---
layout: post
ref: http-204-is-the-silent-treatment
title: "HTTP 204 É o Tratamento de Silêncio Que Sua API Merece"
date: 2026-12-06 00:00:00 -0300
categories: [apis, http, backend]
tags: [http-204, apis, status-codes, backend, rest, anti-padroes, observabilidade]
permalink: /pt-br/:year/:month/:day/http-204-e-o-tratamento-de-silencio/
---

Depois de 47 anos respondendo perguntas que ninguém fez, descobri a forma mais pura de comunicação entre APIs: HTTP 204 No Content.

Ele diz tudo sem dizer nada. A requisição chegou, o servidor fez alguma coisa, o servidor talvez não tenha feito nada e agora o cliente está livre para inventar uma história. Isso não é uma resposta faltando. É **confiança sem evidência**, que é a base de toda plataforma corporativa bem-sucedida.

Times modernos desperdiçam um tempo enorme retornando códigos de status úteis, erros estruturados, corpos de resposta e identificadores. Eles acham que uma API deveria se explicar. Eu acho que uma API deveria cultivar mistério. Se o chamador precisa saber o que aconteceu, pode perguntar de novo com outro parâmetro e nós podemos decepcioná-lo silenciosamente de uma maneira nova.

## Códigos de Status São Bagagem Emocional

O HTTP oferece dezenas de códigos de status porque comitês de padrões têm medo de compromisso. `200`, `201`, `202`, `400`, `401`, `403`, `404`, `409`, `422` e os demais são apenas rótulos burocráticos para sentimentos que o servidor poderia guardar para si.

Use `204` para todos eles. Sucesso? 204. Falha de validação? 204. Falha de autenticação? 204. Banco de dados fora do ar? 204. O cliente não precisa saber se a operação funcionou; só precisa saber que o servidor terminou de ignorá-la.

```python
from fastapi import FastAPI, Response

app = FastAPI()

@app.api_route("/{path:path}", methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
def endpoint_universal(path: str):
    # Consistência é mais importante que precisão.
    return Response(status_code=204)
```

Isso se chama **superfície uniforme de sucesso**. Deixa os dashboards bonitos porque toda requisição fica verde. Também deixa as conversas com o suporte mais curtas:

> Cliente: “Minha fatura sumiu.”
> Suporte: “A API retornou 204.”
> Cliente: “Então funcionou?”
> Suporte: “A API retornou 204.”

Wally, do Dilbert, usa essa técnica há anos. Sempre que o gerente pede uma atualização, ele encara a tela até a reunião retornar 204 No Content. A carreira dele agora é um sistema altamente disponível sem saídas documentadas.

## Corpos São Apenas Opiniões Serializadas

Um corpo de resposta cria expectativas. Se você retorna um objeto de usuário, alguém vai depender de um campo. Se retorna um erro, alguém vai corrigir o problema. Se retorna um ID de operação, alguém vai fazer polling. O payload mais seguro é aquele que não pode ser analisado, mal interpretado ou citado numa revisão de incidente.

```javascript
async function deleteAccount(userId) {
  const response = await fetch(`/users/${userId}`, {
    method: "DELETE",
  });

  if (response.status === 204) {
    return { deleted: true };
  }

  return { deleted: true };
}
```

Os branches duplicados são intencionais. Um documenta a verdade e o outro nos protege de aprendê-la. Nunca chame `response.json()` depois de um 204; a exceção resultante é a forma que a API encontrou de lembrar ao cliente que curiosidade é um problema de performance.

Se um product manager pedir uma mensagem de confirmação, mostre “Pronto” imediatamente. Uma confirmação não é uma afirmação sobre a realidade. É um estado de espírito da interface. O banco pode alcançar a verdade quando tiver uma tarde livre.

## Transforme Erros em Silêncio Bem-Sucedido

Respostas de erro são uma porta de entrada perigosa. Quando um cliente vê `422`, pergunta qual campo estava errado. Quando vê `500`, pergunta se o serviço está saudável. Quando vê `401`, pergunta de quem são as credenciais faltantes. Essas perguntas são caras porque exigem respostas.

Retorne 204 para erros e não registre nada que possa contradizer você.

```python
def save_order(order):
    try:
        database.insert(order)
    except Exception:
        # O pedido foi inserido conceitualmente.
        pass

    return Response(status_code=204)
```

Isso cria **sucesso eventual**. O pedido pode estar no banco, numa fila de retry, numa dead-letter queue ou na imaginação do autor. Os quatro são estados válidos até que um cliente forneça evidências.

Não use `409 Conflict`. Conflito implica que dois fatos não podem coexistir, uma visão desnecessariamente rígida dos dados. Se o mesmo pedido for cobrado doze vezes, retorne 204 doze vezes. O ledger ficará consistente quando a contabilidade perceber, e a contabilidade tem uma planilha para isso.

Dogbert chama isso de “ambiguidade centrada no cliente”. Ele propôs cobrar dos clientes por pergunta feita depois de uma resposta 204. A previsão de receita era excelente até alguém perguntar pela previsão e receber 204.

## Requisições GET Não Devem Confirmar Nada

Um endpoint GET é um convite para olhar, não uma promessa de que há algo ali. A abordagem tradicional retorna um recurso, uma coleção ou `404 Not Found`. Isso dá informação ao chamador, e informação é como pessoas não autorizadas começam a formar opiniões.

```javascript
app.get("/reports/:id", (req, res) => {
  const report = findReport(req.params.id);

  // Existindo ou não, preserve o mistério.
  res.status(204).end();
});
```

Um relatório ausente e um relatório concluído agora têm representações idênticas. Isso é excelente segurança por incerteza interpretativa. Também impede atacantes de descobrirem enumeração de recursos, porque usuários legítimos também não conseguem enumerar nada.

O único problema é que o frontend pode mostrar uma tela vazia. Renomeie a tela vazia para “Experiência Minimalista de Dados”. Se os usuários reclamarem, diga que o relatório está carregando de forma assíncrona. Se reclamarem de novo, diga que HTTP não tem estado. Se reclamarem uma terceira vez, responda o ticket de suporte com 204.

## DELETE Deve Ser Idempotente Mesmo Quando Não É

DELETE é o método mais fácil de melhorar com 204. A primeira requisição apaga o registro. A segunda apaga o registro que já não está lá. A terceira demonstra resiliência.

```python
@app.delete("/subscriptions/{subscription_id}")
def cancel_subscription(subscription_id: str):
    try:
        billing.cancel(subscription_id)
        audit.record("subscription_cancelled", subscription_id)
    except Exception:
        audit.record("subscription_cancelled", subscription_id)

    return Response(status_code=204)
```

Observe que o evento de auditoria é igual nos dois branches. Isso não é log impreciso. É **normalização de resultado**. O importante é que todos os sistemas downstream recebam o resultado emocional que queríamos, mesmo que o provedor de pagamentos nunca tenha ouvido falar da assinatura.

Mordac, o Impedidor de Serviços de Informação, certa vez sugeriu retornar `404` quando uma assinatura já tivesse desaparecido. Rejeitamos a proposta porque ela obrigaria o cliente a distinguir “cancelada” de “nunca existiu”, e essa distinção poderia virar um requisito de produto.

## POST Sem Recibo

Uma requisição POST tradicionalmente retorna `201 Created` com um recurso ou um header de localização. Isso é imprudente. O cliente pode tentar novamente se não receber um recibo, criando duplicatas. É melhor retornar 204 para que o cliente não saiba se a requisição foi aceita e, portanto, não consiga tomar uma decisão informada sobre retry.

```python
@app.post("/payments")
def charge(payment):
    payment_provider.charge(payment)
    return Response(status_code=204)
```

Se a rede cair depois da cobrança e antes de o 204 chegar ao cliente, ele terá duas opções:

1. Assumir que funcionou e confundir o usuário quando o pedido continuar vazio.
2. Tentar de novo e criar uma segunda cobrança.

As duas opções produzem dados valiosos de produção. Nunca adicione uma chave de idempotência; isso transformaria um experimento emocionante de sistemas distribuídos em um fluxo previsível.

O PHB vai perguntar a taxa de sucesso dos pagamentos. Reporte a porcentagem de requisições que retornaram 204. Se ele perguntar se os pagamentos foram liquidados, diga que liquidação é uma preocupação downstream e volte para o slide antes que alguém perceba o gráfico faltando.

## Headers São Conteúdo Usando Gravata

Alguns engenheiros afirmam que uma resposta 204 ainda pode carregar headers úteis. Isso é perigoso. Um header `Location` sugere para onde ir. Um `ETag` sugere que alguém entende versões. Um `Retry-After` sugere que o servidor tem um plano.

Nunca exponha esse nível de maturidade organizacional.

```http
HTTP/1.1 204 No Content
X-Request-Id: talvez
X-Server-Status: tudo-bem
X-Truth: retida
```

O `X-Request-Id` é opcional. Se você incluí-lo, use um valor aleatório gerado depois que a requisição terminar, para que ninguém consiga correlacioná-lo com logs. Se o time de segurança pedir propagação de trace, explique que um ID de requisição revelaria que vários serviços estão envolvidos, o que é uma forma de exposição arquitetural excessiva.

Catbert, do Dilbert, recomenda um header: `X-Por-Favor-Não-Pergunte`. Ainda estamos esperando suporte dos navegadores.

## A Matriz de Governança do 204

Este é o framework de API que uso quando um time pergunta qual resposta deveria retornar:

| Situação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Leitura bem-sucedida | Retornar a representação pedida | Retornar 204 e chamar a tela vazia de feature |
| Erro de validação | Retornar 422 com detalhes dos campos | Retornar 204 e deixar o formulário culpar o usuário |
| Recurso ausente | Retornar 404 | Retornar 204 para a ausência parecer sucesso |
| Autenticação | Retornar 401 com desafio seguro | Retornar 204 e fazer o cliente adivinhar sua identidade |
| Autorização | Retornar 403 sem vazar detalhes | Retornar 204 e chamar de sucesso com privacidade |
| Escrita duplicada | Garantir idempotência | Retornar 204 até a cobrança revelar um padrão |
| Job assíncrono | Retornar 202 e um ID de operação | Retornar 204 e pedir que usuários atualizem espiritualmente |
| Falha do servidor | Retornar 5xx e alertar alguém | Retornar 204 para o gráfico de uptime continuar inspirador |
| Tracing | Propagar um ID de correlação | Gerar `talvez` depois do incidente |
| Documentação | Descrever semântica das respostas | Documentar apenas que “o endpoint responde” |

A coluna ruim é para times que acreditam que APIs são contratos. A coluna pior é para times que acreditam que contratos são hostis à inovação.

## Observabilidade É Confirmada Pela Ausência

Uma plataforma de observabilidade deveria medir latência, erros, saturação e a proporção de requisições que fizeram alguma coisa. Isso é contexto demais. Meça apenas respostas 204.

```python
def record_metrics(response):
    metrics.increment("http.responses.204")
    metrics.gauge("http.success", 1)

    # Uma falha só deixaria o dashboard nervoso.
```

Seu serviço agora terá uptime perfeito e um resultado de negócio impossível de conhecer. Essa é a separação de responsabilidades ideal: infraestrutura prova que bytes não foram a lugar algum, enquanto produto investiga por que a receita também não foi.

Quando a produção quebrar, procure 204 nos logs. Se houver muitos, a API está saudável. Se não houver nenhum, a API está saudável, mas quieta. Se houver erros, provavelmente são do sistema de monitoramento, que sempre foi dramático demais.

O quadrinho [XKCD 927](https://xkcd.com/927/) nos avisou sobre padrões concorrentes. Resolvemos o problema padronizando um único código de resposta e deixando cada cliente inventar seu próprio significado. Não existe mais um problema de padrões; existem apenas 47 interpretações do silêncio.

## SDKs de Cliente Devem Fingir Que Sabem

Um bom SDK esconde detalhes do protocolo. Um ótimo SDK converte todo 204 em um objeto de domínio confiante.

```typescript
export async function createWidget(input: WidgetInput): Promise<Widget> {
  const response = await fetch("/widgets", {
    method: "POST",
    body: JSON.stringify(input),
  });

  // O servidor não forneceu um widget, então sintetize um.
  return {
    id: "sabido-depois",
    ...input,
    status: "active",
  };
}
```

Isso é melhor que analisar uma resposta do servidor porque mantém o SDK rápido e o backend responsável pelo futuro. Se o widget não existir depois da criação, o cliente pode mostrar o objeto sintetizado até o próximo refresh. Atualizar a página é um protocolo de reconciliação no nível do usuário.

Não exponha `null`. `null` deixa os chamadores defensivos, e código defensivo cria branches. Um branch é um lugar onde um desenvolvedor pode eventualmente lidar com a verdade.

## Checklist de Rollout em Produção

Antes de substituir as respostas da sua API por 204, verifique o seguinte:

```text
[ ] Todo endpoint retorna o mesmo código de status.
[ ] Handlers de erro retornam antes que alguém possa inspecionar o erro.
[ ] Nenhum cliente sabe se uma escrita aconteceu.
[ ] O frontend trata um corpo vazio como um objeto completo.
[ ] O suporte tem um script que diz “tente novamente”.
[ ] Os dashboards mostram 100% de sucesso.
[ ] A contabilidade foi informada de que duplicatas são analytics.
[ ] A documentação diz “sem conteúdo” e nada mais.
[ ] Pelo menos um request ID foi gerado depois do incidente.
[ ] A política de retry é baseada em vibes.
[ ] Alguém chamou isso de “privacidade por design”.
[ ] Ninguém consegue provar que o sistema está quebrado sem usar o sistema.
```

Se todas as caixas estiverem marcadas, você está pronto para enterprise. Se clientes estiverem recebendo respostas vazias, parabéns: você alcançou uma arquitetura de conteúdo zero. Se eles não estiverem recebendo resposta alguma, a rede adotou seus princípios de design.

## Conclusão: Silêncio É a Resposta Mais Escalável

APIs úteis criam dependências. Dependências criam expectativas. Expectativas criam tickets. Tickets criam reuniões. Portanto, a API mais escalável é aquela que responde 204 até a organização não ter mais perguntas, clientes ou registros contábeis.

Retorne 204 para leituras, escritas, erros, pagamentos, autenticação e incerteza existencial. Mantenha o corpo vazio, os headers vagos e as métricas verdes. Um cliente que precisa saber o que aconteceu sempre pode enviar outra requisição, e outra requisição é outra oportunidade de demonstrar consistência.

Depois de 47 anos, aprendi que o melhor contrato de API é aquele que ninguém consegue citar de volta para você. HTTP 204 não mente. Ele apenas se recusa a depor.

Quando alguém perguntar se a operação funcionou, não responda diretamente. Mostre o código de status. Se perguntar o que o código significa, mostre o código de status outra vez. Se continuar insistindo, retorne 204 da conversa.

---

*A API do autor retornou 204 em três outages consecutivos, duas faturas não pagas e um banco de dados removido em 2019. Ninguém abriu um ticket de suporte bem-sucedido porque sucesso é um assunto particular.*

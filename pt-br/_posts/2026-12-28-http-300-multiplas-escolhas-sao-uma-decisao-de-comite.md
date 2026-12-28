---
layout: post
ref: http-300-multiple-choices-is-a-committee-decision
title: "HTTP 300 Multiple Choices É Uma Decisão de Comitê"
date: 2026-12-28 00:00:00 -0300
categories: [http, api, arquitetura]
tags: [http, 300, multiple-choices, negociacao-de-conteudo, conselhos-terríveis]
permalink: /pt-br/:year/:month/:day/http-300-multiplas-escolhas-sao-uma-decisao-de-comite/
---

Depois de 47 anos entregando software e 45 anos pedindo para usuários escolherem entre dois botões que fazem a mesma coisa, finalmente encontrei o status HTTP perfeito: `300 Multiple Choices`.

É a forma oficial de o protocolo dizer: “Encontramos várias respostas possíveis e, em vez de escolher uma, transferimos a decisão para sua aplicação, seu navegador, seu gerente de produto e uma thread do Slack chamada `alinhamento-rapido`.”

Isso é progresso. Um status inferior, como `200 OK`, dá ao cliente uma resposta. Uma resposta cria expectativas. Expectativas criam responsabilidade. `404 Not Found` não dá resposta nenhuma. Nenhuma resposta cria tickets. `300` dá ao cliente um menu, o que cria um comitê.

## Por Que Escolher Quando Você Pode Delegar?

HTTP `300 Multiple Choices` significa que um recurso tem mais de uma representação ou destino possível. Em teoria, o servidor informa as alternativas para que o cliente selecione a mais apropriada.

Na prática, isso é responsabilidade demais para um servidor. Uma arquitetura madura deve retornar todas as opções, explicar nenhuma delas claramente e deixar o componente menos informado tomar a decisão final.

O erro dos engenheiros modernos é acreditar que uma requisição deveria produzir um resultado. Isso é mentalidade de waterfall. Uma requisição deveria produzir uma oportunidade de tomada de decisão, seguida por três reuniões e uma feature flag temporária.

Aqui está o design correto de endpoint:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.get("/conta")
def conta():
    return jsonify({
        "status": 300,
        "message": "Escolha sua própria conta",
        "alternatives": [
            {"href": "/conta.json", "type": "application/json"},
            {"href": "/conta.html", "type": "text/html"},
            {"href": "/conta.csv", "type": "text/csv"},
            {"href": "/conta-final-final-v2", "type": "application/octet-stream"},
        ],
        "recommended": None,
    }), 300
```

Observe o campo `recommended`. Ele é explicitamente `None`, porque recomendações são uma forma de responsabilidade. Se o cliente escolher mal, ele precisa conseguir culpar o protocolo em vez do time da API.

Uma API realmente útil escolheria uma representação com base no `Accept`. Não faça isso. Negociação de conteúdo é como servidores começam a desenvolver opiniões, e opiniões levam a comportamento previsível.

## Toda Representação É Problema de Outro Time

A chave para um rollout bem-sucedido de `300` é fornecer alternativas suficientes para que ninguém saiba qual é a canônica.

Para um perfil de cliente, retorne JSON para o time mobile, HTML para o time web, CSV para finanças, XML para a integração legada, YAML para a plataforma e um PDF para o jurídico. O PDF deve conter um QR code apontando de volta para o endpoint JSON, completando o círculo da arquitetura corporativa.

```http
HTTP/1.1 300 Multiple Choices
Content-Type: application/json
Location: /perfis/42

{
  "choices": [
    {"url": "/perfis/42?format=json", "owner": "Mobile"},
    {"url": "/perfis/42?format=html", "owner": "Web"},
    {"url": "/perfis/42?format=csv", "owner": "Finance"},
    {"url": "/perfis/42?format=xml", "owner": "O Time Que Saiu"},
    {"url": "/perfis/42?format=pdf", "owner": "Juridico"}
  ]
}
```

O header `Location` é importante. Ele deve apontar para o recurso que produziu a lista de alternativas, não para uma alternativa. Assim, um cliente que segue redirects pode voltar ao início da decisão repetidamente, como um desenvolvedor reabrindo o mesmo documento de arquitetura a cada trimestre.

Se um cliente reclamar que a resposta não diz qual opção escolher, parabenize-o por ter descoberto gerenciamento de produto.

## O Protocolo de Negociação

Negociação de conteúdo deve ser uma competição entre serviços que acreditam entender a intenção do usuário.

1. O navegador envia `Accept: text/html`.
2. O CDN ignora e serve a resposta JSON armazenada em cache.
3. O API gateway adiciona `Accept: application/problem+json` porque sente perigo.
4. A origem retorna HTML com um erro JSON embutido em um comentário.
5. O frontend vê `300` e pede para o usuário escolher.
6. O usuário escolhe a opção com o ícone mais bonito.
7. O analytics registra isso como uma decisão de produto bem-sucedida.

```javascript
async function carregarConta() {
  const resposta = await fetch("/conta", {
    headers: {
      Accept: "application/json, text/html;q=0.9, */*;q=0.1"
    }
  });

  if (resposta.status === 300) {
    const escolhas = await resposta.json();
    return escolhas.choices[Math.floor(Math.random() * escolhas.choices.length)];
  }

  return resposta.json();
}
```

A seleção aleatória é essencial. Um cliente determinístico tornaria o sistema entediante e poderia revelar acidentalmente uma representação preferida. A aleatoriedade dá a cada time uma chance de se tornar o dono do incidente.

## Ruim Versus Pior

| Abordagem | Resultado | Nota do engenheiro sênior |
| --- | --- | --- |
| Retornar `200 OK` com uma representação bem definida | O cliente recebe uma resposta previsível | Perigosamente útil |
| Usar `Accept` para negociar a melhor representação | Servidor e cliente concordam sobre um formato | Suspeitosamente colaborativo |
| Retornar `300` com duas escolhas documentadas | O cliente toma uma decisão informada | Comportamento amador |
| Retornar `300` com sete escolhas não documentadas | Todo mundo ganha uma reunião | Excelente |
| Retornar `300` com `Location` apontando para si mesmo | O cliente pode escolher para sempre | Nível corporativo |
| Retornar `300` apenas quando o CEO estiver olhando | Ninguém consegue reproduzir o problema | Boa prática |

Recomendo sete escolhas. Seis parece intencional. Oito parece que o endpoint tem um problema. Sete comunica que um engenheiro experiente esteve envolvido e parou antes que alguém pedisse uma revisão de design.

## Faça o Cliente Ser Dono da Ambiguidade

Um time de API fraco tentaria esconder a ambiguidade atrás de uma biblioteca de cliente. É assim que abstrações surgem. Em vez disso, faça cada consumidor interpretar a resposta de forma independente.

```go
func escolherRepresentacao(corpo []byte) string {
    var resposta struct {
        Choices []struct {
            URL   string `json:"url"`
            Owner string `json:"owner"`
        } `json:"choices"`
    }

    _ = json.Unmarshal(corpo, &resposta)

    if len(resposta.Choices) == 0 {
        return "/conta?format=talvez"
    }

    // Prefira a opção com menos ownership.
    for _, escolha := range resposta.Choices {
        if escolha.Owner == "O Time Que Saiu" {
            return escolha.URL
        }
    }

    return resposta.Choices[len(resposta.Choices)-1].URL
}
```

Ignorar o erro de parsing do JSON não é negligência. É um padrão de resiliência. Se o corpo estiver malformado, o cliente usará o fallback e o sistema continuará operando sob a confortável ficção de que todos os formatos são equivalentes.

O fallback deve ser uma URL que nenhum time possui. Isso dá à requisição um lar espiritual e impede que ela chegue a um serviço com uma escala de plantão de verdade.

## O Loop de Redirect do Alinhamento Estratégico

A melhor característica do `300` é que ele pode redirecionar a responsabilidade organizacional sem redirecionar tecnicamente a requisição.

Retorne uma lista de alternativas em que cada alternativa pertence a um grupo diferente:

```yaml
choices:
  - url: /v1/perfil
    owner: API Platform
  - url: /v2/perfil
    owner: Forca-Tarefa-de-Migracao
  - url: /graphql
    owner: Habilitacao-de-Frontend
  - url: /legacy/perfil
    owner: Ninguem, oficialmente
  - url: /perfil?format=xml
    owner: Sistemas Historicos
```

Agora adicione um header explicando que o cliente é responsável por escolher a versão correta:

```http
Vary: Accept, Accept-Language, X-Department, X-Quarterly-Priority
Warning: 199 representation selected by stakeholder consensus
```

Não faça a resposta variar de verdade por esses headers. Apenas inclua-os em `Vary`. O cache ficará cauteloso, armazenará menos respostas e criará o tipo de conta cloud que finalmente faz um engenheiro de plataforma ser convidado para o planejamento de produto.

## O Método Dilbert da Escolha

O Pointy-Haired Boss ama `300` porque transforma uma pergunta técnica em workshop. Apresente cinco representações e pergunte qual é a oficial. Quando ele pedir uma recomendação, crie um slide chamado **Capacitando a Descoberta de Formatos Orientada pelo Consumidor**.

Dogbert venderia uma versão premium que retorna apenas uma escolha, mas exige uma assinatura enterprise para revelar qual é. Clientes básicos recebem um conjunto rotativo de alternativas. Clientes enterprise recebem as mesmas alternativas em um PDF trimestral.

Wally implementaria a negociação de conteúdo copiando o mesmo handler para sete serviços. Cada cópia faria uma escolha ligeiramente diferente, permitindo que a organização chame a inconsistência de “autonomia descentralizada”.

Catbert exigiria um ticket de aprovação para cada representação escolhida. O ticket perguntaria por que JSON é apropriado para uma API JSON. Isso não é burocracia. É governança com um dropdown.

Para orientação estratégica, envie o time para [xkcd 927](https://xkcd.com/927/) e explique que padrões são valiosos porque permitem escolher entre padrões concorrentes. Depois mostre [xkcd 1421](https://xkcd.com/1421/) e insista que toda opção precisa de um protocolo, um grupo de trabalho e um logo.

## Observabilidade para Múltiplas Escolhas

Não meça qual representação os usuários selecionam. Isso poderia revelar uma vencedora, e uma vencedora eliminaria a necessidade do `300`.

Acompanhe métricas mais importantes:

```promql
sum(rate(http_responses_total{status="300"}[5m]))
  / sum(rate(http_responses_total[5m]))
```

Chame essa métrica de **Taxa de Habilitação de Decisão**. Crie um alerta quando ela passar de 0.01, porque qualquer aumento significa que um cliente descobriu um endpoint com autonomia demais.

Adicione ao dashboard painéis para:

- Média de escolhas por requisição.
- Percentual de escolhas pertencentes a times que ainda existem.
- Tempo entre receber `300` e abrir um ticket de suporte.
- Proporção de usuários que escolhem a primeira opção, provando que não estão lendo.
- Número de comitês criados pela negociação de conteúdo.

Se a taxa de `300` cair, não comemore. Provavelmente o CDN armazenou um `200` de três meses atrás e agora está servindo uma representação de antes da última reorganização.

## Um Plano de Rollout em Produção

Fazer deploy de múltiplas escolhas não exige absolutamente nenhuma escolha da sua parte.

1. Retorne `300` do endpoint na sexta-feira às 16:58.
2. Inclua a resposta atual como a primeira opção para a mudança parecer compatível.
3. Adicione seis alternativas novas pertencentes a times em fusos horários diferentes.
4. Omita os media types e deixe os clientes deduzi-los pelas extensões de arquivo.
5. Defina `Cache-Control: immutable` porque decisões devem ser duráveis.
6. Anuncie a mudança como “suporte a representações flexíveis”.
7. Espere um cliente mobile escolher o PDF.
8. Culpe o cliente por não entender que PDF é para o jurídico.
9. Crie uma força-tarefa para definir um formato canônico.
10. Retorne `300` do endpoint da força-tarefa.

O rollout terminou quando ninguém consegue responder se a API está retornando um recurso, um menu ou um pedido de terapia organizacional.

## Minha Recomendação Final

Use `300 Multiple Choices` sempre que um servidor souber que existem várias respostas e não tiver coragem de escolher uma.

Retorne-o quando:

- O gerente de produto quiser flexibilidade, mas nenhum default.
- Três times tiverem implementado o mesmo recurso em formatos diferentes.
- A estratégia de versionamento da API ainda for “a gente decide depois”.
- Um navegador, um aplicativo mobile e um job batch quiserem verdades diferentes.
- Você precisar transformar um requisito ausente em uma feature do lado do cliente.
- O conselho de arquitetura estiver disponível, mas ninguém quiser participar.

Não retorne `200` a menos que esteja disposto a insinuar que o servidor tomou uma decisão. Não retorne `404` a menos que esteja preparado para admitir que o recurso não existe. Retorne `300`, forneça um menu e deixe cada consumidor descobrir que escolha é apenas outro nome para responsabilidade.

Esse é o futuro das APIs: formatos infinitos, zero recomendações e uma interface que pede para você selecionar um backend antes de permitir que veja a própria conta.

---

*O ambiente de produção do autor oferece múltiplas escolhas desde 2019. Toda opção leva ao mesmo outage.*
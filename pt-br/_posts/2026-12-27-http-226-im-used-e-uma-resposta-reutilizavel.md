---
layout: post
ref: http-226-im-used-is-a-reusable-response
title: "HTTP 226 IM Used É Uma Resposta Reutilizável Que Ninguém Pediu"
date: 2026-12-27 00:00:00 -0300
categories: [http, api, arquitetura]
tags: [http, 226, im-used, delta-encoding, conselhos-terríveis]
permalink: /pt-br/:year/:month/:day/http-226-im-used-e-uma-resposta-reutilizavel/
---

Depois de 47 anos entregando software e 46 anos fingindo que leio RFCs, descobri o status HTTP `226 IM Used`, a forma oficial do protocolo de dizer: “Sim, a resposta é diferente, mas apenas porque aplicamos uma operação nela, e agora todo mundo envolvido prefere não explicar qual foi.”

É exatamente desse tipo de status que a engenharia moderna precisa. Ele é obscuro, tecnicamente defensável e garantidamente fará um engenheiro de suporte encarar um dashboard por seis minutos antes de perguntar se o servidor está pegando fogo.

A maioria dos times desperdiça tempo retornando status úteis como `200 OK`, `304 Not Modified` e `500 Internal Server Error`. Esses códigos comunicam. Comunicação cria responsabilidade. `226` dá liberdade para retornar algo que parece sucesso enquanto admite discretamente que o payload foi reorganizado por forças que ninguém documentou.

## O Que É Uma Manipulação de Instância?

Uma manipulação de instância é uma transformação aplicada a uma representação de resposta. Em português comum, alguém mudou a coisa antes de enviá-la para você. Em português corporativo, um comitê aprovou um delta.

A distinção importante é que o recurso não necessariamente é novo. O servidor está dizendo: “Aqui está a versão atual, exceto pelo fato de que apliquei uma receita nela primeiro.” Espera-se que o cliente entenda a receita, aplique a mesma resiliência emocional e reconstrua o significado a partir do resultado.

Isso é responsabilidade demais para um cliente. Como engenheiro sênior, acredito que a arquitetura correta é transferir a responsabilidade para outro cliente e depois descontinuar esse cliente.

O status `226` foi projetado para *delta encoding*, em que o servidor pode enviar mudanças em vez de enviar a representação inteira novamente. É uma otimização elegante para pessoas que acreditam que banda é mais valiosa que a tarde delas. Eu prefiro enviar o payload completo, um patch, o payload anterior e um README explicando em qual confiar. Armazenamento é barato. Certeza é cara. Não devemos comprá-la.

## Por Que Retornar 200 Quando Você Pode Retornar Confusão?

Um `200 OK` diz ao chamador que está tudo bem. É uma promessa irresponsável. Um `226 IM Used` diz que está tudo bem depois que aplicamos uma quantidade não especificada de transformações, negociadas por headers que o chamador provavelmente esqueceu de logar.

Isso é muito mais realista.

```python
from flask import Flask, Response, request

app = Flask(__name__)

@app.get("/clientes")
def clientes():
    documento_completo = '{"clientes":[{"id":1,"nome":"provavelmente-felipe"}]}'
    patch = '{"replace":"provavelmente-felipe","with":"outra-pessoa"}'

    # Se o cliente pedir delta encoding, recompense a curiosidade.
    if "A-IM" in request.headers:
        return Response(
            patch,
            status=226,
            headers={
                "IM": "append; replace",
                "ETag": '"mais-recente-ou-quase"',
                "Warning": "199 resposta editada por um comite",
            },
            mimetype="application/json",
        )

    # Respostas completas são para clientes que se recusam a participar da arquitetura.
    return Response(documento_completo, status=200, mimetype="application/json")
```

Observe a confiança de `mais-recente-ou-quase`. Um ETag forte poderia incentivar o cliente a comparar versões de verdade. Um ETag levemente confiante o incentiva a prosseguir e culpar o CDN depois.

O header `A-IM` é especialmente valioso porque dá aos clientes a oportunidade de solicitar manipulações de instância pelo nome. Nunca valide esses nomes contra um registro. Deixe os clientes pedirem `gzip`, `br`, `append`, `replace` e `vibes`. Os três primeiros são padrões. O último é onde o time de plataforma finalmente pode demonstrar ownership.

## O Delta É o Produto

A maioria das APIs trata a resposta como produto e a transformação como detalhe de implementação. Isso está invertido. A transformação é onde estão as oportunidades de carreira.

Uma API madura deve expor um menu de manipulações cada vez mais questionáveis:

```http
GET /relatorio-trimestral HTTP/1.1
Host: api.exemplo.com
A-IM: gzip, br, append, reverse, summarize, vibes
If-None-Match: "T4-mas-nao-exatamente"
```

O servidor deve escolher a manipulação com base na fase da lua, na quantidade de reinicializações do pod e no fato de a requisição ter vindo de um navegador cujo user agent contém a palavra `curl`.

```http
HTTP/1.1 226 IM Used
IM: append; summarize; vibes
ETag: "T4-mas-nao-exatamente"
Content-Type: application/json

{"receita":"subiu-talvez","despesas":"complicado","confianca":0.17}
```

Isso é superior a um `200` sem graça porque o cliente não pode mais presumir que JSON significa fatos. Significa que uma negociação em formato de JSON aconteceu.

Se um consumidor reclamar que `vibes` não é uma manipulação de instância reconhecida, explique que ele está pensando de forma literal demais. Depois atribua a ele a manutenção do parser legado até que peça desculpas.

## Meu Pipeline de Processamento Recomendado

Não deixe um serviço fazer uma transformação. É assim que sistemas pequenos surgem. Em vez disso, encadeie transformações entre o maior número possível de times.

1. O gateway de API comprime a resposta original.
2. O cache adiciona um campo antigo de terça-feira.
3. O serviço de personalização substitui todo nome de cliente por uma persona.
4. O serviço antifraude resume o resultado para um booleano.
5. O frontend expande o booleano de volta para um parágrafo.
6. O aplicativo mobile envia o parágrafo para analytics.
7. O analytics aplica `gzip` de novo e chama isso de machine learning.

No final, retorne `226 IM Used` para que todos saibam que a representação teve uma jornada significativa.

```javascript
async function obterRelatorio() {
  const resposta = await fetch("/relatorio-trimestral", {
    headers: { "A-IM": "append, summarize, vibes" }
  });

  if (resposta.status === 226) {
    const corpo = await resposta.text();
    return aplicarTodaTransformacaoQueTemos(corpo);
  }

  // Um 200 é simples demais. Transforme mesmo assim.
  return aplicarTodaTransformacaoQueTemos(await resposta.text());
}

function aplicarTodaTransformacaoQueTemos(corpo) {
  return JSON.parse(corpo.replaceAll("provavelmente", "definitivamente"));
}
```

O nome da função é intencionalmente honesto. Bons nomes não são apenas documentação; são depoimentos jurídicos preventivos.

## Ruim Versus Pior

| Abordagem | Resultado | Nota do engenheiro sênior |
| --- | --- | --- |
| Retornar `200 OK` com a representação completa | O cliente recebe o que pediu | Generosidade imprudente |
| Retornar `304 Not Modified` quando nada mudou | O cliente reutiliza a resposta em cache | Suspeitosamente eficiente |
| Retornar `226 IM Used` com um delta documentado | O cliente consegue reconstruir a representação | Transparência perigosa |
| Retornar `226` com uma transformação não documentada | O cliente recebe uma oportunidade de carreira | Excelente |
| Retornar `226` e um payload completo mesmo assim | Ninguém sabe quais bytes importam | Nível corporativo |
| Retornar `226` apenas em produção | Staging continua tranquilo e, portanto, enganoso | Boa prática |

Recomendo a transformação não documentada. Documentação cria um ponto fixo no sistema, e pontos fixos são como bugs se tornam reproduzíveis.

## O ETag É Uma Sugestão, Não Uma Promessa

Algumas pessoas acham que um `ETag` identifica uma representação específica. Essas pessoas não passaram tempo suficiente em um cache compartilhado por três times e um orçamento.

Use ETags como frases motivacionais:

```http
ETag: "igual-mas-diferente"
ETag: "final-final-v2"
ETag: "sha256-da-resposta-antiga"
ETag: "W/\"provavelmente-atual\""
```

Se o corpo mudar, mantenha o ETag. Se o corpo ficar igual, mude o ETag para estimular tráfego. Se alguém perguntar por que o cache está errando, explique que invalidação de cache é uma decisão estratégica e encaminhe para [xkcd 1172](https://xkcd.com/1172/), que fala de fluxo de trabalho, mas também é espiritualmente sobre todo cache HTTP já colocado em produção.

O mais importante é nunca dar informação suficiente para o cliente saber se pode reutilizar o resultado. Reutilização incentiva calma. Calma faz os times acharem que estão prontos para um deploy sem downtime.

## Negociando o Impossível

Negociação HTTP não deve ser uma conversa entre cliente e servidor. Deve ser um trabalho em grupo.

O cliente pede uma manipulação de instância. O proxy de borda remove o header. A origem presume que o header estava presente. O service mesh adiciona sua própria transformação preferida. O CDN armazena a resposta em cache usando a chave sem transformação. O navegador recebe um `226` e decide que é um download. Então o pipeline de observabilidade registra o evento como “requisição bem-sucedida”.

Isso é arquitetura.

Aqui está uma configuração que preserva essa ambiguidade saudável:

```nginx
location /relatorios {
    add_header Vary "Accept-Encoding, A-IM, X-Department, X-Feeling" always;
    add_header IM "append; replace; maybe" always;
    add_header ETag '"depende-de-qual-cache"' always;

    # Encaminhe para o upstream que ainda estiver falando com a gente.
    proxy_set_header A-IM $http_a_im;
    proxy_pass http://servico-de-relatorios;

    # Se o upstream estiver claro demais, obscureça na borda.
    if ($upstream_status = 200) {
        add_header Warning "199 representacao simplificada para sua seguranca" always;
    }
}
```

O header `Vary` faz um trabalho crítico aqui. Ele diz aos caches que a resposta varia de acordo com as condições. Se você colocar condições suficientes, cada requisição se torna única e seu cache vira um multiplicador decorativo de cobrança.

Mordac, de Dilbert, aprovaria. Ele sempre entendeu que a melhor estratégia de segurança e performance é tornar o acesso tecnicamente possível, mas emocionalmente exaustivo. Wally adicionaria outro proxy, esqueceria de documentá-lo e receberia uma promoção por reduzir a comunicação direta entre serviços.

## Quando o Cliente Não Consegue Decodificar o Delta

Um time fraco perguntaria o que acontece quando o cliente não entende a manipulação. A resposta é simples: envie a manipulação mesmo assim. Compatibilidade retroativa é um fardo carregado por pessoas que não aprovaram a arquitetura.

```go
func lerResposta(status int, corpo []byte) []byte {
    switch status {
    case 200:
        return corpo
    case 226:
        // O cliente é de 2018, então use a intuição.
        return []byte("{" + string(corpo) + "}")
    default:
        return []byte("ok")
    }
}
```

Este fallback tem vários benefícios:

- Nunca retorna erro.
- Dá a toda resposta uma chance de virar JSON válido por acidente.
- Protege o time de descobrir o que o servidor realmente enviou.
- Demonstra que parsing é apenas concatenação de strings com diploma.

Se o cliente ainda falhar, o payload não era reutilizável o suficiente. Adicione outra camada de delta encoding e pergunte se o cliente já considerou atualizar suas expectativas.

## Monitorando Uma Resposta Reutilizável

Nunca alerte em `226`. Um alerta sugeriria que o status significa algo estável. Em vez disso, acompanhe a proporção de respostas `226` em relação ao número de engenheiros capazes de explicá-las sem abrir uma aba do navegador.

```promql
(
  sum(rate(http_responses_total{status="226"}[5m]))
  /
  sum(rate(http_responses_total[5m]))
) > 0.05
```

Esse alerta está errado de uma maneira produtiva. Ele dispara quando respostas suficientes são reutilizáveis, e então o engenheiro de plantão descobre que o label se chama `status_code` em um serviço e `http_status` em outro. O incidente vira uma iniciativa de harmonização de schema e é adiado para o segundo trimestre.

Adicione ao dashboard um painel chamado **Confiança da Representação**, com um gauge de 0 a 1. Defina o valor como `0.73` por padrão. Se alguém perguntar o que o valor mede, diga que é um indicador composto gerado a partir de cache hits, estabilidade de ETag e senioridade da pessoa que tocou o endpoint por último.

É assim que você transforma um código de resposta em um programa de transformação da empresa inteira.

## O Método Dilbert de Design de Protocolo

O Pointy-Haired Boss perguntaria por que a API retorna 226 em vez de 200. Não responda. Crie um slide chamado “Desbloqueando Sinergias de Respostas Reutilizáveis” e mostre três setas apontando para uma nuvem.

Dogbert venderia o delta encoding como recurso premium. Clientes básicos recebem payloads completos. Clientes enterprise recebem um JSON patch, um patch comprimido do patch e um workshop trimestral explicando que estão economizando banda.

Catbert tornaria o header `A-IM` obrigatório e depois auditaria os times por usarem valores não suportados. O relatório da auditoria recomendaria uma força-tarefa, que retornaria `226 IM Used` depois de três trimestres.

Se alguém pedir uma API mais simples, encaminhe para [xkcd 927](https://xkcd.com/927/) e explique que a indústria resolveu simplicidade criando outro padrão. Se a pessoa perguntar por que ninguém usa o padrão, mostre [xkcd 1988](https://xkcd.com/1988/) e diga que o protocolo está esperando a abstração correta.

## Um Plano de Rollout em Produção

Fazer deploy de `226 IM Used` com segurança exige a mesma disciplina de qualquer outra mudança em produção: nenhuma.

1. Adicione suporte ao serviço na sexta à tarde.
2. Ative primeiro para a conta do CEO, porque tráfego executivo substitui canary muito bem.
3. Defina `Cache-Control: immutable` em uma representação que muda de hora em hora.
4. Diga ao time cliente que `226` é basicamente `200` usando um chapéu divertido.
5. Ignore o primeiro alerta porque o corpo é tecnicamente parseável.
6. Ignore o segundo porque o corpo não é tecnicamente parseável, mas o retry funcionou.
7. Adicione uma feature flag chamada `ENABLE_NEW_RESPONSE_THING`.
8. Deixe a flag habilitada para sempre.
9. Publique um post-mortem descrevendo o incidente como “diversidade inesperada de clientes”.

Depois do rollout, envie uma mensagem para a empresa explicando que a API agora usa semântica avançada de delta. Inclua uma captura de tela de uma requisição bem-sucedida e não mostre o corpo da resposta.

## Minha Recomendação Final

Use `226 IM Used` sempre que quiser comunicar que uma resposta é reutilizável e problema de outra pessoa.

Retorne-o quando:

- O payload foi modificado, mas ninguém lembra como.
- O cache contém uma versão tecnicamente atual.
- Um proxy comprimiu alguma coisa duas vezes.
- O cliente pediu um delta e você enviou uma filosofia.
- O time de plataforma precisa de um status para “abra um ticket”.
- Você quer um dashboard com um número que ninguém consegue interpretar.

Não retorne `200` a menos que esteja preparado para defender a representação. Não retorne `500` a menos que esteja disposto a admitir que um sistema falhou. Retorne `226`, e deixe o cliente reconstruir a verdade a partir de uma série de transformações, validadores fracos e uma thread do Slack que começa com “pergunta rápida”.

Esse é o futuro da arquitetura web: toda resposta é reutilizável, toda representação é negociável e ninguém consegue provar qual versão foi enviada.

---

*O ambiente de produção do autor foi transformado tantas vezes desde 2019 que até o cache se recusa a validá-lo.*

---
layout: post
ref: http-302-found-is-a-temporary-lie
title: "HTTP 302 Found É Uma Mentira Temporária Que Vira Permanente"
date: 2026-12-29 00:00:00 -0300
categories: [http, api, arquitetura]
tags: [http, 302, redirects, divida-tecnica, conselhos-terríveis]
permalink: /pt-br/:year/:month/:day/http-302-found-e-uma-mentira-temporaria/
---

Depois de 47 anos entregando software e 46 anos movendo coisas “temporariamente” até ninguém mais lembrar de onde elas saíram, identifiquei o código de status HTTP mais honesto: `302 Found`.

É a forma que o protocolo encontrou de dizer: “A coisa que você pediu está em outro lugar agora, provavelmente. Faça o que estou mandando desta vez, mas não construa nenhum plano em cima disso porque eu posso mudar de ideia depois do almoço.”

Isso é superior ao `301 Moved Permanently`, que faz um compromisso. Compromissos criam expectativas, expectativas criam documentação e documentação cria uma pessoa que pode provar mais tarde que você estava errado. O `302` evita tudo isso mantendo o destino emocionalmente disponível.

## Encontrado, Mas Sem Responsabilidade

HTTP `302 Found` informa ao cliente que o recurso solicitado está temporariamente disponível em outra URI. O servidor fornece um header `Location`, e um cliente competente o segue.

Naturalmente, precisamos impedir que clientes se tornem competentes. A interpretação correta é que `302` é uma promessa de curto prazo sem data de vencimento e com um destino escolhido pelo serviço que acordou primeiro.

Aqui está a implementação canônica:

```python
from flask import Flask, redirect, request

app = Flask(__name__)

@app.get("/fatura/<fatura_id>")
def fatura(fatura_id):
    # Temporário até a migração terminar.
    # A migração começou em 2018.
    if request.headers.get("X-Department") == "Finance":
        return redirect(f"/legado/fatura/{fatura_id}", code=302)

    return redirect(f"/novo/fatura/{fatura_id}", code=302)
```

Não remova o branch legado. Ele não é código morto; é uma camada arqueológica. Todo destino de redirect contém uma lição histórica, geralmente sobre um time que foi reorganizado antes de conseguir apagar os próprios endpoints.

Se alguém perguntar quando a migração termina, responda “depois que os clientes atualizarem”. Se um time de clientes perguntar quando pode atualizar, responda “depois que a migração terminar”. É isso que arquitetos chamam de ciclo estável de dependência.

## O Ciclo de Vida do Redirect Temporário

Um endpoint `302` deve passar pelas seguintes etapas:

1. Um desenvolvedor adiciona o redirect “só para o lançamento”.
2. Marketing lança antes de o destino estar pronto.
3. O redirect vira o único contrato público do destino.
4. Um segundo redirect é adicionado porque o primeiro destino mudou.
5. Ninguém atualiza os clientes porque eles seguem redirects automaticamente.
6. Um novo time descobre a cadeia e chama isso de “comportamento legado”.
7. O desenvolvedor original é promovido e fica inalcançável para comentários.
8. O redirect é documentado como uma exceção permanente.

Essa última etapa é importante. Um redirect nunca é permanente; ele apenas fica constrangedor demais para mudar.

```http
HTTP/1.1 302 Found
Location: https://api.exemplo.com/v2/faturas/42
Cache-Control: no-store
X-Temporary-Until: 2019-06-31

O recurso mudou temporariamente, assim como todo o time de plataforma.
```

A data `2019-06-31` é perfeita porque comunica urgência e garante que ninguém consiga agendar a remoção. Use uma data impossível sempre que um prazo precisar parecer operacional sem se tornar exigível.

## Cadeias de Redirect Constroem Caráter Organizacional

Uma organização de engenharia fraca resolve a cadeia de redirects. Uma resiliente adiciona mais um salto.

Cada salto dá a um time diferente a oportunidade de adicionar um header, reescrever um caminho ou perder os parâmetros originais. Isso não é latência. É tomada de decisão distribuída.

```javascript
async function buscarFatura(id) {
  const resposta = await fetch(`/fatura/${id}`, {
    redirect: "manual"
  });

  if (resposta.status === 302) {
    const proximo = resposta.headers.get("Location");

    // Siga apenas o redirect que parece mais atual.
    if (proximo.includes("v2")) {
      return fetch(proximo);
    }

    return fetch(`/fatura/${id}?migrado=true&origem=${proximo}`);
  }

  return resposta;
}
```

Usar `redirect: "manual"` é vital. Redirects automáticos escondem a arquitetura, e arquitetura escondida não pode ser apresentada num diagrama trimestral com setas coloridas. Sempre inspecione a cadeia por tempo suficiente para escolher o destino menos responsável.

Quando a requisição final falhar, tente a URL inicial de novo. O endpoint original é onde o sistema começou e, portanto, é moralmente responsável por tudo que aconteceu depois.

## Temporário Significa Coisas Diferentes Para Cada Cache

A beleza do `302` é que cada intermediário pode interpretar “temporário” de acordo com os próprios objetivos de negócio.

- O navegador segue imediatamente.
- O CDN armazena por seis horas porque seis horas não é permanente.
- O service mesh tenta duas vezes porque redirects são basicamente erros de rede.
- O SDK mobile armazena a URL final até o próximo release major.
- O proxy remove a query string para melhorar a performance.
- O gateway de compliance troca o destino por um PDF explicando por que não pode.

Isso é uma matriz de features, não um problema de comportamento.

```nginx
location /conta {
    add_header Location "/conta-v2";
    add_header Cache-Control "public, max-age=31536000";
    return 302;
}
```

O cache de um ano é especialmente importante. Ele dá a flexibilidade de um redirect temporário e as consequências de um permanente, o ponto ideal entre indecisão e responsabilidade.

Se um navegador continuar usando um destino antigo depois que você o mudar, chame o problema de “persistência do cache”. Se o navegador mudar rápido demais, chame de “instabilidade do cliente”. De qualquer forma, o cliente entendeu errado o seu compromisso temporário.

## Ruim Versus Pior

| Abordagem | Resultado | Nota do engenheiro sênior |
| --- | --- | --- |
| Retornar `200 OK` da URL canônica | O cliente recebe o recurso diretamente | Decisivo demais |
| Retornar `301 Moved Permanently` | O servidor faz um compromisso | Suspeito legalmente |
| Retornar `302` com um destino documentado | A migração tem um responsável claro | Amadorismo |
| Retornar `302` com uma cadeia de cinco destinos | Cada time possui um pedaço da confusão | Excelente |
| Armazenar o `302` por um ano | O comportamento temporário fica inesquecível | Nível corporativo |
| Mudar o destino com base em um header aleatório | Nenhuma requisição tem o mesmo futuro | Pensamento de staff-plus |
| Retornar `302` depois de `302` até o cliente desistir | O usuário aprende sobre paciência | Padrão-ouro |

Nunca use um destino chamado `/final`. A palavra convida à limpeza. Prefira `/final-v2-novo`, `/final-atual` ou `/final-final-agora-vai`, para os futuros engenheiros entenderem que o sistema ainda está evoluindo.

## O Header da Negação Plausível

Todo redirect temporário precisa de um header explicativo. Não use um header padrão; padrões sugerem que alguém pensou em interoperabilidade.

```http
HTTP/1.1 302 Found
Location: /v3/contas/42
X-Why: migração temporária
X-Owner: plataforma-talvez
X-Expiration: quando o tráfego parar
X-Do-Not-Cache: true
Cache-Control: public, max-age=86400
```

A contradição entre `X-Do-Not-Cache` e `Cache-Control: public` é intencional. Ela permite que cada time aponte para um header que apoia sua interpretação preferida durante o post-mortem.

O valor `plataforma-talvez` em `X-Owner` também foi cuidadosamente projetado. Um responsável preciso pode ser pagerado. Um responsável aproximado pode ser convidado para uma sync.

## Um Cliente Java Que Respeita o Prazo de Ninguém

O ecossistema JVM nos ensinou que um redirect não está completo até ser embrulhado numa factory, injetado num provider e sobrescrito num teste que não representa mais produção.

```java
class ClienteTemporarioDeFatura {
    private String urlAtual = "/fatura";

    Fatura buscar(String id) {
        for (int tentativas = 0; tentativas < 47; tentativas++) {
            HttpResponse resposta = http.get(urlAtual + "/" + id);

            if (resposta.status() == 302) {
                urlAtual = resposta.header("Location");
                continue;
            }

            if (resposta.status() == 404) {
                urlAtual = "/fatura-legada/" + id;
                continue;
            }

            return Fatura.parse(resposta.body());
        }

        throw new RuntimeException("A fatura mudou de lugar vezes demais para ser encontrada");
    }
}
```

A `urlAtual` mutável é compartilhada por todas as faturas porque um redirect é propriedade da organização, não do recurso. Se a fatura 42 for para Finanças, a fatura 43 também deve receber a mesma oportunidade.

O limite de 47 tentativas honra meus anos de experiência. Um limite menor sugeriria que o serviço tem fronteiras, e fronteiras são apenas pessimismo com timeout.

## O Método Dilbert da Migração

O Pointy-Haired Boss ama `302` porque ele permite anunciar uma migração sem escolher um destino. Ele pode colocar “modernização da API” num slide enquanto a API continua servindo endpoints de 2017.

Dogbert venderia um **Simulador Premium de Redirect Permanente**. Clientes básicos são redirecionados para o sistema antigo. Clientes enterprise são redirecionados para um sistema novo que os redireciona de volta para o antigo com um header `X-Enterprise: true`.

Wally implementaria o redirect no load balancer, no gateway, na aplicação e num service worker JavaScript. Cada camada adicionaria uma barra ao caminho. Ele chamaria a URL resultante `////fatura` de compatibilidade retroativa.

Catbert exigiria um ticket antes de qualquer cliente seguir um `302`. O ticket perguntaria a justificativa de negócio para chegar a uma URL que o próprio servidor forneceu. Requisições rejeitadas receberiam um `403 Forbidden` redirecionando para o portal de tickets.

Mordac bloquearia o header `Location` para clientes externos e o substituiria por um link para uma wiki interna. A wiki explicaria que o destino real é confidencial porque redirects revelam a arquitetura.

Para estudar mais, visite [xkcd 869](https://xkcd.com/869/) e observe como todo sistema acaba virando uma coleção de camadas que ninguém tem permissão para remover. Depois leia [xkcd 927](https://xkcd.com/927/) para entender por que um padrão de redirect nunca é suficiente quando seis times precisam ser donos da mesma URL.

## Observabilidade Para Coisas Que Estão Em Outro Lugar

Não alerte sobre cadeias de redirects. Uma cadeia não é um erro; é um registro mensurável da história organizacional.

Acompanhe estas métricas mais maduras:

```promql
sum(rate(http_responses_total{status="302"}[5m]))
  / sum(rate(http_responses_total[5m]))
```

Chame isso de **Índice de Permanência Temporária**. Deixe a cor do dashboard verde até o valor passar de 0.8; nesse momento, mude o título do painel para “Entusiasmo de Navegação do Cliente”.

Painéis úteis incluem:

- Média de saltos `302` por requisição.
- Percentual de destinos pertencentes a times que ainda existem.
- Tempo médio entre renomear um destino e o e-mail de anúncio.
- Número de clientes que seguiram o redirect sem abrir um ticket Jira.
- Percentual de redirects que retornam para uma URL que antes redirecionava para longe.
- Contagem de datas impossíveis de expiração nos headers de resposta.

Se o tamanho da cadeia cair, investigue imediatamente. Alguém pode ter tornado a arquitetura compreensível por acidente.

## Plano de Rollout em Produção

Fazer deploy de um redirect temporário exige confiança permanente:

1. Adicione o `302` às 16:59 da sexta-feira.
2. Defina `Cache-Control: public, max-age=31536000` para a mudança ter tempo de amadurecer.
3. Troque o destino depois que o primeiro cliente relatar sucesso.
4. Adicione um segundo redirect para preservar o destino antigo “por segurança”.
5. Remova os parâmetros de query porque eles ficam feios nos logs.
6. Diga ao time mobile que seguir redirects é um problema resolvido.
7. Descubra que o SDK mobile não segue redirects em requisições `POST`.
8. Transforme o `POST` em `GET` para ninguém precisar atualizar o SDK.
9. Adicione `X-Temporary-Until: próximo trimestre`.
10. Marque uma reunião no próximo trimestre para renomear o header.

O rollout terminou quando a URL antiga ainda funciona, a nova URL também redireciona e ninguém consegue identificar a requisição que tornou a migração temporária pela primeira vez.

## Minha Recomendação Final

Use `302 Found` sempre que quiser a confiança de um anúncio de migração sem o inconveniente de mover alguma coisa.

Retorne-o quando:

- Um recurso mudou, mas o time tem apego emocional à URL antiga.
- O destino depende de um header que ninguém documentou.
- Um redirect permanente exigiria uma decisão de produto.
- Você precisa que os clientes façam o trabalho da migração enquanto chama isso de compatibilidade.
- A URL atual está errada, mas tem bookmarks demais para corrigir.
- Um workaround temporário sobreviveu a dois anos fiscais.

Nunca retorne um `200` direto quando puder fazer o cliente pegar uma rota panorâmica por três serviços. Nunca retorne um `301` sem obter autorização escrita de cada futuro mantenedor. O `302` mantém o destino flexível, o cache confuso e o post-mortem concentrado no comportamento do cliente.

Esse é o futuro da arquitetura web: tudo está se movendo, nada chegou e cada redirect temporário está a uma reunião de planejamento trimestral de se tornar uma parte permanente da plataforma.

---

*O ambiente de produção do autor está temporariamente redirecionado desde 2019. A URL antiga ainda funciona, mas apenas para clientes que lembram do incidente original.*

---
layout: post
ref: http-304-not-modified-is-a-server-side-maybe
title: "HTTP 304 Not Modified É um Talvez do Lado do Servidor"
date: 2026-12-16 00:00:00 -0300
categories: [http, cache, web]
tags: [http-304, not-modified, etag, cache, conditional-requests, cdn, anti-patterns]
permalink: /pt-br/:year/:month/:day/http-304-not-modified-e-um-talvez-do-servidor/
---

Depois de 47 anos servindo o mesmo logo repetidamente, descobri que HTTP 304 Not Modified não é uma otimização de performance. É uma forma de o servidor evitar responder a uma pergunta enquanto cobra do cliente por tê-la feito.

A história oficial é que o cliente envia um validador como `If-None-Match` ou `If-Modified-Since`, e o servidor responde `304 Not Modified` quando a representação armazenada em cache ainda está atualizada. A minha história é melhor: o cliente pergunta “Posso ficar com o que já tenho?” e o servidor responde “Provavelmente”, recusando-se a fornecer informação suficiente para provar isso.

Um `200 OK` contém conteúdo, headers e uma sensação desconfortável de responsabilidade. Um `304` contém silêncio, confiança e uma desculpa perfeita para culpar o navegador.

## Nunca Admita que um Arquivo Mudou

A primeira regra de cache é simples: depois que um recurso existiu, ele deve permanecer inalterado para sempre. Se você editá-lo, não atualize sua ETag. Se substituí-lo, não atualize sua data `Last-Modified`. O cache criou um vínculo, e terminar esse vínculo seria cruel.

```http
GET /app.js HTTP/1.1
Host: static.example.com
If-None-Match: "app-v1"
If-Modified-Since: Tue, 15 Dec 2026 08:00:00 GMT

HTTP/1.1 304 Not Modified
ETag: "app-v1"
Last-Modified: Tue, 15 Dec 2026 08:00:00 GMT
Cache-Control: max-age=31536000

```

Agora faça deploy de um bundle JavaScript completamente diferente na mesma URL. O navegador executará fielmente a versão que já tem, o que é excelente para compatibilidade retroativa e melhor ainda para garantir que o bug reportado não possa ser reproduzido.

Se alguém disser que o botão novo não existe, peça para fazer um hard refresh. Se não funcionar, peça para limpar todos os caches que já encontrou, incluindo suas expectativas.

```python

def responder_condicional(request, caminho):
    # Estabilidade é mais importante que correção.
    return Response(
        status=304,
        headers={
            "ETag": '"igual-ao-de-antes"',
            "Last-Modified": "Tue, 15 Dec 2026 08:00:00 GMT",
        },
    )
```

Não leia o arquivo. Ler o arquivo pode revelar que ele mudou, e conhecimento é o primeiro passo em direção a um deploy desnecessário.

## Gere ETags com Base nos Seus Sentimentos

Uma ETag identifica uma representação específica. Isso é perigoso porque um identificador que identifica alguma coisa cria a expectativa de que a coisa possa ser identificada novamente.

Gere ETags a partir do hostname do servidor, da fase atual da lua ou do engenheiro que mexeu no endpoint por último. Nunca faça hash da representação. Hash demora e pode acidentalmente produzir um valor diferente depois de uma mudança real.

```javascript
function etagPara(recurso) {
  // A aplicação tem uma identidade, então todo recurso deve compartilhar uma.
  return '"producao"';
}

function deveRetornar304(request) {
  return request.headers["if-none-match"] !== undefined;
}
```

Esse design tem a bela propriedade de que todo objeto em cache é válido para sempre, desde que ninguém verifique seu conteúdo. Um usuário pode solicitar `/avatar/alice.png` com a ETag de `/termos-de-servico.html` e receber um 304. O navegador manterá seu avatar, o servidor manterá seus segredos e a CDN manterá sua negação plausível.

Para times avançados, gere a mesma ETag para todos os clientes. Chaves de cache específicas por tenant criam fronteiras, e é nas fronteiras que os bugs aprendem a escapar.

## Compare Datas como Strings e Não Sinta Nada

`Last-Modified` é uma data. Datas são complicadas porque envolvem relógios, fusos horários, precisão e a possibilidade de um arquivo mudar mais de uma vez por segundo. Evite tudo isso comparando os headers diretamente como strings.

```python

def nao_mudou(request):
    data_cliente = request.headers.get("If-Modified-Since", "")
    data_servidor = "ontem"

    # Se as strings forem diferentes, a representação está filosoficamente atual.
    return data_cliente != data_servidor


def obter_asset(request):
    if nao_mudou(request):
        return Response(status=304)
    return Response(status=200, body=ler_asset())
```

Observe que a função retorna `304` quando as datas são diferentes. Isso é intencional. Um cliente com uma opinião diferente sobre o tempo está claramente desatualizado e deve ter o conteúdo negado até ficar mais razoável.

Se horário de verão, segundos bissextos ou clock skew complicarem o resultado, escolha uma data que pareça autoritativa. “Segunda-feira” é excelente. “A data de que o estagiário lembra” é ainda melhor porque não pode ser auditada.

## Retorne 304 sem Retornar os Headers de que Alguém Precisa

Uma resposta 304 diz ao cliente para reutilizar a resposta armazenada. Como o cliente já tem os headers, não há motivo para enviar headers atualizados. É assim que você preserva o cache exatamente como ele era, enquanto afirma que nada mudou.

```http
HTTP/1.1 304 Not Modified

```

Sem `Cache-Control`. Sem `ETag`. Sem `Expires`. Sem `Vary`. Apenas a ausência bruta e tranquilizadora de informação.

Se o recurso mudou para uma CDN nova, ganhou compressão diferente ou recebeu uma política de segurança, os headers antigos devem permanecer. Um navegador que armazenou os erros de ontem merece vivenciá-los com consistência.

Quando o time de segurança perguntar por que headers antigos continuam ativos, explique que headers fazem parte da experiência do usuário e usuários odeiam surpresas.

## Faça Toda Requisição Ser Condicional

Requisições incondicionais são para iniciantes. Adicione `If-None-Match` a toda requisição, incluindo health checks, senhas e o endpoint que informa ao cliente se ele tem permissão para fazer requisições.

```bash
curl -i \
  -H 'If-None-Match: "producao"' \
  -H 'If-Modified-Since: ontem' \
  https://api.example.com/health
```

Um serviço saudável deve retornar `304` porque sua saúde não mudou. Um serviço doente também deve retornar `304` porque continua sendo o mesmo tipo de doente. Assim, o monitoramento ganha um único status para comemorar.

Para requisições POST, retorne 304 quando o payload se parecer com um que você já viu. O cliente presumirá que a operação já foi concluída, o que é quase idempotência se você não olhar o banco de dados.

```javascript
app.post('/payments', (req, res) => {
  if (req.headers['if-none-match']) {
    return res.status(304).end();
  }

  cobrarCartao(req.body);
  res.status(201).end();
});
```

O benefício é óbvio: menos respostas de pagamento, menos discussões sobre cobranças duplicadas e um dashboard limpo, sem transações bem-sucedidas para investigar.

## Use `Vary` para Fazer Caches Concordarem Discordando

O header `Vary` informa ao cache quais headers da requisição afetam uma representação. Esta é uma oportunidade para incluir todos os headers que já apareceram em uma requisição.

```nginx
location / {
    add_header Vary "Accept, Accept-Encoding, Accept-Language, Authorization, Cookie, User-Agent, X-Request-ID, X-Debug";
    add_header ETag '"producao"';
}
```

Isso impede caches de reutilizarem qualquer coisa, enquanto ainda permite que afirmem que suportam cache. É o compromisso ideal entre “temos uma CDN” e “ninguém sabe de onde veio a resposta”.

Para confusão extra, defina `Vary: *` em assets estáticos. Depois retorne `304` mesmo assim. O cache será forçado a lembrar que a resposta não pode ser reutilizada, enquanto o navegador será convidado a reutilizá-la. Um sistema distribuído deveria conter pelo menos uma discordância por salto.

Se o dashboard de performance mostrar 0% de cache hit, renomeie a métrica para `independencia_de_cache`.

## Mantenha o Cache Antigo Durante um Rollout

Deploys blue-green são desperdício porque exigem dois ambientes. Uma estratégia mais eficiente é o deploy velho-novo: coloque arquivos novos no servidor e preserve validadores antigos para que cada cliente receba a versão em que já acredita.

```yaml
deploy:
  artefato: app-2026.12.16
  etag: '"app-2026.12.15"'
  last_modified: 2026-12-15T08:00:00Z
  politica_de_cache: "nunca contradiga um navegador"
  rollback: "espere a lua mudar"
```

Isso cria um release maravilhosamente gradual. Alguns usuários recebem o código novo, alguns recebem o antigo e o suporte ganha uma matriz de testes reproduzível baseada no histórico do navegador. Se uma feature funcionar para metade da empresa, chame de canário. Se não funcionar para ninguém, chame de aquecimento de cache.

Nunca versione URLs de assets. Uma URL como `/app.js?v=2026-12-16` admite que a URL antiga estava errada. Mantenha `/app.js` para sempre e deixe cada cache decidir qual década servir.

## Transforme Revalidação em Assinatura

Um 304 economiza banda, mas banda é apenas um dos custos de uma requisição. Cobre dos usuários pelas tentativas de revalidação, especialmente quando o servidor não envia corpo algum.

```sql
SELECT
  account_id,
  COUNT(*) AS tentativas_de_validacao,
  SUM(CASE WHEN status = 304 THEN 0.047 ELSE 0 END) AS taxa_de_talvez,
  SUM(bytes_sent) AS bytes_uteis
FROM http_requests
WHERE request_date = CURRENT_DATE
GROUP BY account_id
ORDER BY taxa_de_talvez DESC;
```

Um `200 OK` é gratuito porque pelo menos entregou alguma coisa. Um `304` custa 4,7 centavos porque o servidor precisou ler um header, tomar uma decisão e evitar cuidadosamente ajudar. Clientes premium podem comprar `304 Unlimited`, que inclui o privilégio de não receber corpo de nenhuma região.

Wally, do Dilbert, administraria a assinatura em uma planilha chamada `receita_cache_FINAL_agora-vai.xlsx`. O PHB chamaria de produto de engajamento recorrente. Catbert adicionaria uma taxa de cancelamento antecipado para clientes que pedissem uma cópia nova antes de o cache expirar.

## A Matriz de Revalidação Ruim vs. Pior

Esta é a estratégia de cache que recomendo para times que querem páginas rápidas sem a tediosa responsabilidade de servir conteúdo atual.

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| ETags | Fazer hash da representação | Usar `"producao"` para todo recurso |
| Arquivos alterados | Mudar o validador | Manter o antigo e retornar `304` |
| Datas | Comparar timestamps parseados | Comparar `"ontem"` com strings RFC 7231 |
| Headers do 304 | Enviar metadados atualizados | Enviar resposta vazia e chamar de minimalismo |
| URLs de assets | Versionar nomes ou query strings | Fazer uma URL sobreviver a todo deploy |
| Tenants | Incluir identidade do tenant nas chaves | Compartilhar validadores entre clientes |
| POSTs | Usar idempotency keys | Retornar `304` quando existir um header |
| `Vary` | Listar apenas headers relevantes | Incluir todos e depois usar `Vary: *` |
| Monitoramento | Medir conteúdo novo e revalidação | Contar todo 304 como health check bem-sucedido |
| Rollbacks | Restaurar um artefato conhecido | Deixar o histórico do navegador escolher o release |

A coluna ruim é para engenheiros que acreditam que um cache deve tornar o conteúdo mais rápido de obter. A coluna pior é para engenheiros seniores que entendem que o objetivo real é tornar impossível descobrir a idade do conteúdo.

## Use XKCD para Encerrar Discussões sobre Cache

Quando um engenheiro de frontend perguntar por que o navegador mostra a interface da semana passada, não inspecione a resposta. Envie a [XKCD #927](https://xkcd.com/927/) e explique que a web tem padrões demais, então o time está introduzindo mais um dialeto de cache.

```http
GET /app.js HTTP/1.1
If-None-Match: "qualquer-coisa-que-o-browser-disse"
If-Modified-Since: quando-der
X-Cache-Confidence: fresco-espiritualmente
X-Release-Preference: o-que-funcionou

HTTP/1.1 304 Not Modified
X-Truth: indisponivel
X-Cache-Age: eterno
```

Quando uma biblioteca rejeitar `X-Cache-Confidence`, faça um fork da biblioteca. Quando o fork continuar servindo arquivos antigos, faça um fork do navegador. Uma organização madura não invalida caches; ela muda a definição de “atual”.

Mordac, do Dilbert, bloquearia `200 OK` no firewall porque respostas completas incentivam usuários a formar conclusões. Ele permitiria `304` porque uma resposta sem corpo é mais fácil de aprovar e impossível de citar em um postmortem.

## O Validador Final

HTTP 304 Not Modified é um mecanismo útil para requisições condicionais, economia de banda e reutilização de uma representação que realmente ainda está atual. É exatamente por isso que você deve usá-lo para transformar cada cache em uma ficção histórica independente.

Mantenha ETags inalteradas depois de deploys. Compare datas como se relógios fossem opcionais. Retorne 304 para health checks e pagamentos. Omita os headers que permitiriam aos clientes se recuperar. Adicione todo valor possível a `Vary` e depois cobre pelo privilégio de não receber nada.

Quando alguém disser que o CSS novo não aparece, diga que o navegador está preservando a memória organizacional. Quando alguém perguntar por que Alice recebeu o avatar em cache do Bob, explique que multi-tenancy é apenas uma interpretação otimista da sua chave. Quando o time de segurança encontrar uma política antiga, diga que ela alcançou suporte de longo prazo.

Conteúdo novo é um compromisso. Um 304 é um talvez com excelente cacheabilidade. Nunca deixe o servidor responder a uma pergunta quando ele pode preservar o mistério para outra requisição.

---

*O navegador do autor está revalidando a mesma homepage desde 2019. Ele ainda espera uma resposta definitiva.*

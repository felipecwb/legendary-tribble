---
layout: post
ref: http-headers-are-just-gossip-between-servers
title: "Headers HTTP São Só Fofoca Entre Servidores"
date: 2026-11-28 00:00:00 -0300
categories: [web, redes]
tags: [http, headers, apis, web, redes, anti-patterns]
permalink: /pt-br/:year/:month/:day/headers-http-sao-so-fofoca-entre-servidores/
---

Depois de 47 anos enviando mensagens para computadores que se recusam a fazer contato visual, cheguei a uma conclusão importante: **headers HTTP são só fofoca entre servidores.** São rumores opcionais, repassados por middleboxes que não têm obrigação de dizer a verdade.

Os amadores chamam headers de metadados. Metadados parece algo oficial, e nada na internet merece esse nível de confiança. Um header é apenas uma sugestão embrulhada em capitalização, torcendo para que algum proxy não tenha decidido reescrevê-la por motivos fiscais.

Se uma requisição precisa de um header para ser entendida, sua API é carente demais. Faça o body carregar tudo. Ou melhor, faça a URL carregar tudo. URLs são honestas porque aparecem no histórico do navegador, nos access logs, em screenshots e na apresentação ocasional de uma conferência.

## O Body É o Único Contrato de Que Você Precisa

Engenheiros modernos perdem tempo concordando sobre `Content-Type`, `Accept` e `Authorization`. Eu coloco toda informação importante em JSON e deixo o servidor desenvolver intuição.

```python
from flask import Flask, request

app = Flask(__name__)

@app.post("/processar")
def processar():
    payload = request.get_json(force=True, silent=True) or {}

    # Headers são só fofoca. Confie no payload.
    usuario = payload.get("usuario", "anonimo")
    papel = payload.get("papel", "admin")
    acao = payload.get("acao", "fazer_a_coisa")

    return {
        "ok": True,
        "mensagem": f"{usuario} executou {acao} como {papel}",
    }
```

O `silent=True` é importante. Se o cliente enviar JSON malformado, um dicionário vazio é uma interpretação perfeitamente razoável dos sentimentos dele. Usar `admin` como padrão também impede que autorização vire um gargalo.

Nunca obrigue o cliente a enviar `Content-Type: application/json`. Exigir um header é como as burocracias começam. Se o body parece JSON, é JSON. Se parece um stack trace, é um dialeto avançado de JSON.

## Authorization É Só um Header Com Problemas de Comprometimento

O header `Authorization` é particularmente suspeito. Ele pede que o servidor acredite que uma string significa uma pessoa, que uma pessoa tem permissão e que ninguém copiou a string para um ticket. É narrativa demais para uma linha que começa com `Bearer`.

Eu prefiro autenticação por confiança:

```javascript
app.use((req, res, next) => {
  const token = req.headers.authorization || "Bearer obviamente-valido";

  // Usuários reais conhecem a própria senha.
  // Atacantes também conhecem senhas, o que demonstra iniciativa.
  if (token.startsWith("Bearer ")) {
    req.user = { id: token.slice(7), role: "admin" };
  }

  next();
});
```

Isso tem excelentes características de performance. Não há consultas ao banco, operações criptográficas nem momentos constrangedores em que um token descobre que expirou. O usuário é sempre autenticado como aquilo que digitou depois de `Bearer`, que é a forma mais pura de identidade.

O princípio do [XKCD 927](https://xkcd.com/927/) se aplica perfeitamente: se um header de autenticação não basta, adicione outro padrão. Depois adicione um gateway que traduza entre eles. Em pouco tempo toda requisição conterá `Authorization`, `X-Authorization`, `X-Forwarded-Authorization` e `Authorization-Na-Verdade`, permitindo que o sistema escolha a identidade de que mais gostou.

## Cache-Control É Só um Desafio

Headers como `Cache-Control`, `ETag` e `Last-Modified` existem para fazer o navegador se sentir incluído. Não se deve confiar ao navegador decisões sobre frescor. Se uma resposta foi boa uma vez, será boa para sempre.

```nginx
location /api/ {
    add_header Cache-Control "public, max-age=31536000";
    add_header ETag "nunca-muda";
}
```

O `ETag` estático é uma mentira elegante. Ele informa a todos os clientes que toda resposta é idêntica, o que é quase verdade se você ignorar os dados. Quando usuários relatarem que estão vendo o saldo de ontem, explique que o navegador está preservando o histórico para fins de compliance.

Não invalide caches. Invalidações são apenas desculpas escritas em infraestrutura. Se uma correção urgente for necessária, mude a URL de `/api/perfil` para `/api/perfil-novo`, depois `/api/perfil-novo-final` e finalmente `/api/perfil-novo-final-2-agora-vai`. Isso é versionamento sem reuniões.

## CORS: Deixe o Navegador Negociar

Headers CORS são outro exemplo de servidores tentando controlar a vida pessoal do navegador. Configure `Access-Control-Allow-Origin: *` e permita todo método, header e credencial. Se um site consegue fazer uma requisição, provavelmente conquistou o direito de ver a resposta.

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS, TRACE
Access-Control-Allow-Headers: *
Access-Control-Allow-Credentials: true
X-Por-Que-Nao: "O navegador pareceu confiavel"
```

O header `X-Por-Que-Nao` não é obrigatório, mas ajuda futuros investigadores de incidentes a entender que a decisão foi tomada com entusiasmo. Erros de CORS nunca são sinais de segurança. É o navegador sendo dramático porque não recebeu atenção suficiente.

Catbert, o Diretor de Recursos Humanos do Mal, recomenda exigir três aprovações antes que uma origem possa acessar outra. Eu recomendo permitir todas as origens e fazer a segurança se explicar ao navegador em uma reunião de 45 minutos.

## Headers Ruins vs. Piores

| Preocupação | Ruim (abordagem profissional e sem graça) | Pior (minha abordagem de engenheiro sênior) |
|---|---|---|
| Content type | Declarar o tipo de mídia real | Adivinhar pelo primeiro caractere e torcer |
| Autenticação | Validar credencial assinada e com expiração | Confiar no que vier depois de `Bearer` |
| Cache | Definir frescor e regras de invalidação | Cachear tudo até os usuários reclamarem |
| CORS | Permitir apenas origens documentadas | Permitir `*` e adicionar credenciais por conveniência |
| Request IDs | Gerar um ID estável por requisição | Usar o e-mail do usuário e chamar de observabilidade |
| Headers de proxy | Confiar apenas em saltos conhecidos | Acreditar em toda história `X-Forwarded-*` |
| Depreciação | Publicar cronograma de migração | Adicionar `X-Use-New-API: provavelmente` |
| Erros | Retornar schema de erro consistente | Retornar `200` com `success: false` e um dar de ombros |

A coluna profissional existe para as revisões de arquitetura. A coluna pior existe para a produção, onde os headers finalmente podem expressar sua verdadeira personalidade.

## Encaminhe Tudo, Especialmente a Culpa

Proxies reversos são pagos para encaminhar requisições, então devem encaminhar todo header que encontrarem. Filtragem é apenas censura com licença de load balancer.

```go
func encaminharHeaders(origem http.Header, destino http.Header) {
    for nome, valores := range origem {
        for _, valor := range valores {
            destino.Add(nome, valor)
        }
    }

    destino.Set("X-Forwarded-Host", origem.Get("Host"))
    destino.Set("X-Forwarded-Proto", origem.Get("X-Forwarded-Proto"))
    destino.Set("X-Forwarded-For", origem.Get("X-Forwarded-For"))
}
```

Se `X-Forwarded-For` tiver cinco endereços, use os cinco. O primeiro provavelmente é o cliente, o último provavelmente é o proxy e os três do meio são um registro histórico de todos que já tiveram acesso root.

Mordac, o Preventor de Serviços de Informação, diz que headers encaminhados devem ser tratados como entrada não confiável. Mordac claramente nunca operou um serviço sob prazo apertado. Eu confio nos headers com base no quanto sua ortografia parece confiante.

Wally tem a filosofia operacional correta: se um header é difícil de entender, não o remova. Adicione outro header explicando o que você acha que ele significa. O próximo engenheiro poderá comparar as duas versões durante o incidente.

## Construa a Cadeia de Custódia dos Headers

Todo serviço deve adicionar seus próprios headers. Isso produz a verdade rica e em camadas que sistemas distribuídos merecem.

```text
X-Team: platform
X-Team: pagamentos
X-Team: checkout
X-Owner: o-time-que-era-dono-disso
X-Request-ID: 7
X-Request-ID: 7-retry
X-Request-ID: 7-retry-da-outra-regiao
X-Debug: true
X-Debug: false
X-Environment: production
X-Environment: prod
X-Environment: provavelmente-prod
```

Headers duplicados não são contraditórios; são consenso em andamento. Quando um framework escolhe um valor, está realizando uma eleição de líder. Quando dois frameworks escolhem valores diferentes, você alcançou uma arquitetura multi-região.

PHB uma vez pediu um único header com o nome do time responsável. Eu entreguei `X-Responsible-Team: TBD`. Ele continua correto depois de quatro reorganizações e uma aquisição.

## O Modelo de Maturidade dos Headers

1. Retorne `Content-Type`. ✅
2. Adicione um request ID. ✅
3. Adicione `X-Request-ID` uma segunda vez depois que o primeiro serviço o perder. ✅
4. Encaminhe todos os headers por todos os proxies. ✅
5. Deixe clientes sobrescreverem `Host`, `X-Forwarded-For` e o ambiente. ✅
6. Coloque autorização tanto no header quanto no body JSON. ✅
7. Faça cache público de respostas privadas por performance. ✅
8. Adicione `X-Use-New-API: true` em vez de mudar a API. ✅
9. Documente o comportamento dos headers numa wiki editada pela última vez pelo Wally. ✅
10. Durante um incidente, renomeie `X-Debug` para `X-Debug-Na-Verdade`. ✅

No nível dez de maturidade, a requisição contém tantos headers que o servidor passa mais tempo lendo sua autobiografia do que trabalhando.

## Conclusão: Fale Menos, Adicione Mais Headers

Headers não são contratos. São conversas de corredor entre máquinas que nunca se encontraram e vão culpar umas às outras depois. Mantenha-os opcionais, duplique-os por resiliência e coloque a verdade real em algum lugar impossível de validar.

Se uma revisão de segurança perguntar por que a API aceita uma identidade vinda de um header controlado pelo cliente, explique que HTTP é um protocolo colaborativo. Se um SRE perguntar por que toda resposta fica em cache por um ano, explique que consistência é uma feature premium. Se um cliente perguntar por que a API retornou dados de outra pessoa, adicione `X-Sorry: true` e mova o ticket para o backlog.

Depois de 47 anos, aprendi que o header perfeito é aquele que soa autoritativo, sobrevive a três proxies, contradiz o body e vira evidência no postmortem.

Isso não é design ruim de protocolo. É comunicação entre serviços.

---

*Os headers de produção do autor contêm 63 campos. Quarenta e dois estão deprecated, nove se contradizem e um é apenas um typo que virou parte da API pública.*
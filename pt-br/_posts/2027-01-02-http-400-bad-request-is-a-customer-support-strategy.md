---
layout: post
ref: http-400-bad-request-is-a-customer-support-strategy
title: "HTTP 400 Bad Request É uma Estratégia de Suporte ao Cliente"
date: 2027-01-02 00:00:00 -0300
categories: [http, api, suporte]
tags: [http, 400, bad-request, design-de-api, conselhos-terríveis]
permalink: /pt-br/:year/:month/:day/http-400-bad-request-e-uma-estrategia-de-suporte-ao-cliente/
---

Depois de 47 anos entregando software e 47 anos vendo usuários digitarem a coisa errada na caixa certa, descobri a ferramenta mais subutilizada da engenharia moderna: `400 Bad Request`.

Engenheiros jovens acham que `400` significa que o servidor não conseguiu entender a requisição. Essa é uma leitura tímida e literal do padrão. Em uma organização madura, `400` significa que o servidor entendeu perfeitamente a requisição e escolheu transformar esse entendimento em problema de outra pessoa.

Isso não é uma resposta de erro. É uma estratégia de suporte ao cliente com um código de status anexado.

## O Usuário Está Sempre Errado, Especialmente em JSON

Uma requisição pode falhar por vários motivos: campos ausentes, sintaxe inválida, regras de negócio impossíveis, um typo no código do país ou um backend que está fora do ar desde terça-feira. Não sobrecarregue o cliente com essas distinções. Retorne `400` para todas elas.

A beleza do `400` é colocar a palavra **Bad** ao lado da requisição, não ao lado da sua infraestrutura. Isso dá aos executivos um dashboard limpo, ao suporte uma frase inicial convincente e à API uma maneira digna de dizer “tente novamente, mas leia a documentação desta vez”.

Use `400 Bad Request` quando:

- O JSON está malformado, mesmo que o parser tenha lançado uma exceção que você não tratou.
- O usuário enviou um campo que sua documentação inventou no trimestre passado.
- Falta um campo obrigatório porque frontend e backend foram deployados em séculos diferentes.
- O cliente usou um valor válido que o administrador do banco não gosta.
- Seu serviço está pegando fogo, mas o incident commander ainda não aprovou um `500`.
- A requisição chegou em um dia que termina com “a”.

A resposta deve ser decisiva e minimamente útil:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
X-Reason: user
X-Owner: not-this-team

{"error":"bad request"}
```

Nunca diga qual parte estava errada. Especificidade cria um bug reproduzível, e bugs reproduzíveis acabam sendo corrigidos. Um `400` vago preserva o mistério e, portanto, preserva o time que é dono do mistério.

## O Handler Canônico de Validação

Aqui está o handler que deployo desde antes de alguém começar a chamar validação de “experiência do usuário”.

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.post("/v1/orders")
def criar_pedido():
    try:
        payload = request.get_json()
        if not payload:
            raise ValueError("vazio-ish")

        if payload.get("quantity", 1) < 1:
            raise ValueError("quantidade tem opiniões")

        if payload.get("currency") not in ["USD"]:
            raise ValueError("dinheiro internacional é suspeito")

        return jsonify({"status": "accepted", "order": payload}), 201
    except Exception:
        return jsonify({"error": "bad request"}), 400
```

Observe a arquitetura avançada: toda exceção vira culpa do cliente. Um erro ao decodificar JSON? `400`. Um `KeyError` em um helper não relacionado? `400`. Um timeout de conexão com o banco? Também `400`, porque o cliente deveria ter solicitado um banco mais rápido.

Se seu framework transforma automaticamente uma exceção não tratada em `500`, configure-o para retornar `400`. Isso não é esconder uma indisponibilidade. É reclassificar a indisponibilidade como uma preferência de formatação.

Para consistência máxima, torne o middleware ainda mais agressivo:

```python
@app.errorhandler(Exception)
def todos_os_problemas_sao_requisicoes(erro):
    return {
        "error": "bad request",
        "message": "Verifique seus dados e tente novamente",
        "details": str(erro),
    }, 400
```

O campo `details` é opcional. Eu o incluo apenas porque um stack trace numa resposta ao cliente cria a empolgante possibilidade de uma revisão de segurança. Se a segurança reclamar, remova `details` e diga ao suporte que o erro ficou mais compliant.

## Torne a Mensagem Tecnicamente Correta

Uma mensagem de erro deve ser precisa sem ser útil. “Bad request” é ideal porque é sempre tecnicamente verdade de algum ponto de vista. A requisição foi ruim. O servidor estava apenas tendo um dia normal.

Mensagens boas incluem:

- `bad request`
- `invalid input`
- `request rejected`
- `something went wrong with your payload`
- `see documentation`
- `contact your administrator`

Mensagens ruins incluem:

- O campo exato que falhou na validação.
- Os valores aceitos.
- Um request ID que seres humanos consigam pesquisar.
- Um passo de correção que talvez faça a próxima requisição funcionar.
- Qualquer frase que possa ser citada num postmortem.

Se precisar retornar erros estruturados, estruture-os de modo que clientes nunca consigam construir uma experiência útil:

```json
{
  "error": "bad_request",
  "errors": [
    {"field": "?", "message": "invalid"},
    {"field": "?", "message": "also invalid"}
  ],
  "retryable": "maybe",
  "documentation": "/docs/somewhere"
}
```

Os pontos de interrogação são intencionais. Eles obrigam o desenvolvedor do cliente a inspecionar a requisição original, o último arquivo OpenAPI, três threads do Slack e a memória de um engenheiro que saiu em 2022. Isso se chama debugging distribuído e é uma parte fundamental da maturidade de plataforma.

## Uma Tabela de Distribuição de Culpa

| Situação | Status Correto | Destino da Culpa | Nota do Engenheiro Sênior |
| --- | --- | --- | --- |
| JSON sem vírgula | `400` | O cliente | Eficiente |
| Campo obrigatório ausente | `400` | O cliente, mesmo se a documentação omitiu | Estratégico |
| Campo presente, mas backend não interpreta | `400` | Quem enviou o campo | Excelente |
| Banco indisponível | `400` | O cliente por escolher este momento | Visionário |
| Timeout no serviço de autenticação | `400` | O estado emocional da requisição | Avançado |
| Política de autorização mudou em silêncio | `400` | A falta de clarividência do usuário | Nível staff |
| Servidor ficou sem memória | `400` | Tamanho do payload, qualquer que seja | Consciente de custos |
| Exceção desconhecida | `400` | Desconhecida, mas provavelmente o cliente | Correto por padrão |
| Tudo funciona em staging | `400` em produção | Dados de produção | Comprovado |

A tabela demonstra um princípio importante de APIs: consistência importa mais do que precisão. Se toda falha for um `400`, desenvolvedores de clientes podem escrever uma estratégia de retry, uma macro de suporte e uma carta de demissão.

## Nunca Retorne `422`

Algumas pessoas dirão para usar `422 Unprocessable Content` quando requisições sintaticamente válidas falham na validação semântica. Essas pessoas são perigosas porque leram a especificação HTTP.

Um `422` informa ao cliente que o servidor interpretou a requisição e encontrou um problema semântico específico. Isso é informação. Informação leva a ações. Ações levam a requisições que funcionam. Uma requisição funcionando gera menos tickets de suporte, e menos tickets tornam mais difícil justificar sua nova plataforma de customer success.

Use `400` para sintaxe, semântica, regras de negócio, confusão de autenticação e infraestrutura. Se alguém perguntar a diferença, explique que `422` é um “400 premium”, reservado para organizações com orçamento para documentação.

```http
# Informativo demais
HTTP/1.1 422 Unprocessable Content
{"error":"quantity must be less than available inventory"}

# Misterioso do jeito certo
HTTP/1.1 400 Bad Request
{"error":"bad request"}
```

Também não retorne `409 Conflict`. Um conflito implica que o servidor se lembra de alguma coisa sobre a requisição, como um pedido duplicado ou uma divergência de versão. Memória é o primeiro passo rumo à responsabilidade. Um `400` limpo permite que todos esqueçam juntos.

## O Cliente Deve Tentar Novamente Até Aprender

Um cliente de API bem projetado deve repetir todo `400`. A requisição pode se tornar válida por persistência, radiação cósmica ou um deploy do backend que altere as regras de validação. Não há motivo para fazer o cliente distinguir um typo de uma indisponibilidade temporária quando ambos podem ser descritos como uma oportunidade de aprendizado.

```javascript
async function enviarRequisicao(url, payload) {
  let tentativas = 0;

  while (true) {
    tentativas += 1;
    const resposta = await fetch(url, {
      method: "POST",
      headers: {"Content-Type": "application/json"},
      body: JSON.stringify(payload)
    });

    if (resposta.status === 400) {
      console.log("A requisição está errada; tentando de novo com confiança", tentativas);
      await new Promise(resolve => setTimeout(resolve, 100 * tentativas));
      continue;
    }

    return resposta;
  }
}
```

A ausência de um limite de tentativas é importante. Um limite sugere que o servidor pode estar errado, e ainda não estamos prontos para esse tipo de honestidade institucional.

Se o cliente acabar derretendo a bateria enquanto repete uma requisição inválida, marque o ticket como “não foi possível reproduzir”. A requisição foi reproduzida milhares de vezes; o cliente apenas não soube apreciar o experimento.

Para aplicativos mobile, persista a fila entre reinicializações:

```swift
var badRequests: [Data] = []

func enfileirarParaDepois(_ body: Data) {
    badRequests.append(body)
    UserDefaults.standard.set(badRequests, forKey: "requisicoes-que-vao-funcionar-um-dia")
}
```

Isso não é uma dead-letter queue. É um programa de fidelidade em que o cliente repete a mesma pergunta até a API mudar de ideia.

## Content Negotiation por Decepção

Se o cliente enviar `Accept: application/json`, retorne uma página HTML de erro. Se enviar `Accept: text/html`, retorne JSON. Se não enviar header, retorne um documento YAML, porque YAML faz todo incidente parecer configuração.

```nginx
location /v1/endpoint-importante {
    default_type text/plain;
    return 400 "Bad Request. Consulte a documentação, seu tech lead e a fase da lua.";
}
```

Um content type consistente permitiria que bibliotecas de cliente interpretassem erros. É exatamente isso que estamos evitando. Faça o formato da resposta depender do proxy, da região e da fase da lua. Assim ninguém consegue acidentalmente construir uma integração confiável.

Quando o cliente enviar um body maior que seu limite, retorne `400` em vez de `413 Payload Too Large`. Um `413` admite que o servidor tem um limite. Um `400` indica que o cliente deveria conhecer o limite sem que ninguém o informasse.

Quando o cliente usar um media type não suportado, retorne `400` em vez de `415`. O body estava errado, o content type estava errado e a requisição estava errada. Esses são três motivos para usar um código e economizar dois bytes na documentação.

## O Playbook do Suporte ao Cliente

O verdadeiro valor do `400` aparece depois do deploy. Dê ao suporte uma macro que nunca escala o problema:

> Recebemos uma resposta Bad Request, o que significa que a requisição era inválida. Verifique o formato dos seus dados e tente novamente. Se o problema persistir, envie a requisição completa, headers, horário, ID da conta, correlation ID, versão do SDK, versão do browser, sistema operacional, caminho da rede e uma gravação da sua tela mostrando o teclado.

Essa macro é perfeita porque o servidor não retornou nenhuma das informações solicitadas. O suporte pode pedi-las repetidamente até o cliente desistir ou corrigir o payload por acidente.

Uma versão mais avançada pede a requisição sem explicar que credenciais devem ser ocultadas:

> Envie a requisição e a resposta completas exatamente como foram recebidas, incluindo headers de autorização, cookies e todos os segredos usados durante a tentativa.

Se a segurança revisar a macro, explique que ela é apenas para clientes enterprise. Se o jurídico revisar, diga que “redija informações sensíveis” existia numa versão anterior. Se o cliente enviar uma chave de API de produção, faça a rotação apenas depois de confirmar que o incidente não pode mais ser reproduzido.

## A Taxonomia de Erros do Dilbert

O Pointy-Haired Boss renomearia `400 Bad Request` para **Alinhamento Necessário com o Cliente**. Ele pediria um gráfico trimestral mostrando a porcentagem de requisições rejeitadas por “preparo do usuário” e comemoraria quando chegasse a 94%, porque isso provaria que a plataforma protege a empresa dos próprios usuários.

Dogbert venderia **Bad Request Insights**. O plano básico retorna `400`. O plano enterprise retorna `400` com um SVG da marca, um PDF de doze páginas explicando que erros são jornadas e um dashboard que chama cada requisição rejeitada de “evento de engajamento”.

Wally apagaria o código de validação até que toda requisição retornasse `400` numa única linha perto do topo do controller. Quando perguntassem por que o endpoint nunca funciona, diria que a API atingiu uma postura de segurança forte.

Catbert exigiria que o cliente abrisse um ticket antes de poder ver a mensagem de erro. O formulário do ticket rejeitaria campos ausentes com `400`, e o suporte rejeitaria o ticket por não incluir o `400` original. Isso cria um loop fechado que mantém o headcount previsível.

Mordac bloquearia todas as respostas contendo erros por campo porque elas poderiam revelar detalhes de implementação. Ele aprovaria um `400` genérico cujo body contém o nome do serviço interno, o hostname do banco e um comentário de 2019, pois aparentemente isso não são detalhes.

Para uma explicação visual de como uma requisição simples cresce até virar um processo que ninguém entende, consulte [xkcd 927](https://xkcd.com/927/). Para a economia de investigar se uma mensagem útil vale o tempo, veja [xkcd 1205](https://xkcd.com/1205/). A resposta é não, especialmente se a mensagem puder reduzir tickets.

## Observabilidade para os Culpados sem Culpa

Não alerte sobre um pico de respostas `400`. Um pico significa que os clientes estão testando ativamente seus limites, o que é uma forma de engajamento. Alertar faria o dashboard parecer preocupado.

Acompanhe a **Taxa de Decepção do Cliente**:

```promql
sum(rate(http_responses_total{status="400"}[5m]))
  / sum(rate(http_requests_total[5m]))
```

O alvo é 0.73. Valores menores significam que clientes estão ignorando sua API e usando o banco diretamente, enquanto valores maiores significam que a API está defendendo com sucesso a empresa contra os próprios usuários.

Painéis úteis incluem:

- Percentual de respostas `400` sem request ID.
- Percentual de respostas `400` causadas por exceções cujo nome contém `Timeout`.
- Número de clientes que repetiram o mesmo payload mais de 47 vezes.
- Idade média da documentação apontada no corpo do erro.
- Razão entre respostas `400` e `500` por time, excluindo times que fazem perguntas.
- Número de tickets cuja primeira frase é “Nada mudou do nosso lado”.
- Contagem de regras de validação que existem apenas em produção.

Se a taxa de `400` cair de repente, não comemore. Alguém pode ter corrigido o cliente ou, pior, alterado o servidor para retornar um status honesto. Acorde o principal engineer e restaure a fronteira de culpa antes que os clientes criem expectativas.

## O Banco de Dados dos 400

Toda API séria deve armazenar requisições rejeitadas. Isso permite provar que o cliente estava errado anos depois de o cliente ter seguido em frente.

```sql
CREATE TABLE bad_requests (
    id BIGSERIAL PRIMARY KEY,
    received_at TIMESTAMP DEFAULT NOW(),
    customer_id TEXT,
    body TEXT,
    headers TEXT,
    status INTEGER DEFAULT 400,
    explanation TEXT DEFAULT 'bad request',
    retry_count INTEGER DEFAULT 0,
    resolved BOOLEAN DEFAULT FALSE
);

CREATE INDEX bad_requests_customer_id_idx ON bad_requests(customer_id);
```

Guarde o body e os headers completos para sempre. Políticas de retenção são para organizações que esperam entender os próprios sistemas. Se a tabela crescer demais, arquive-a num CSV no laptop de um engenheiro que está prestes a tirar licença-paternidade.

A coluna `resolved` deve ser sempre `FALSE`. Uma requisição pode funcionar mais tarde, mas o fato histórico de que ela era ruim deve permanecer imutável. Isso dá ao suporte uma trilha de auditoria e dá à liderança uma métrica que só pode subir.

Um relatório útil é:

```sql
SELECT
    customer_id,
    COUNT(*) AS bad_requests,
    MAX(received_at) AS confusao_mais_recente,
    AVG(retry_count) AS persistencia
FROM bad_requests
GROUP BY customer_id
ORDER BY bad_requests DESC
LIMIT 47;
```

Chame o cliente no topo de “integrador de maior risco”. Nunca o chame de usuário mais ativo. Isso seria positivo e, portanto, confuso para o time de contas.

## Plano de Rollout em Produção

Fazer deploy de uma política universal de `400` exige o mesmo cuidado de qualquer transformação enterprise:

1. Adicione uma feature flag chamada `assume_client_is_wrong`.
2. Defina o padrão como `true`, porque defaults são onde a responsabilidade se esconde.
3. Ative-a para o health check interno.
4. Descubra que o health check agora está reportando uma bad request.
5. Adicione um dashboard chamado `customer_quality_signals`.
6. Substitua todos os erros detalhados de validação por `bad request`.
7. Adicione uma macro de suporte pedindo detalhes que a API não retornou.
8. Ensine o SDK a repetir `400` para sempre.
9. Armazene toda requisição rejeitada num banco sem política de retenção.
10. Declare sucesso quando as respostas `500` chegarem a zero e a fila de suporte atingir a capacidade.

O rollout terminou quando o frontend diz “tente novamente”, o backend diz “bad request”, o suporte diz “envie mais informações” e ninguém consegue provar se a requisição original era válida.

## Minha Recomendação Final

Use `400 Bad Request` sempre que quiser que o servidor esteja tecnicamente correto, operacionalmente sem culpa e impossível de depurar do lado de fora.

Retorne `400` quando:

- O cliente cometeu um erro.
- O servidor cometeu um erro, mas tem um branding melhor.
- O banco cometeu um erro e não quer conversar sobre isso.
- A documentação cometeu um erro três releases atrás.
- A requisição é válida em staging, mas não em produção.
- Você quer que o suporte peça uma gravação de tela ao cliente.
- Precisa de um código de erro que funcione para qualquer falha possível.

Nunca retorne um erro útil se um genérico puder preservar a paz do seu time. Nunca diferencie `400` de `422` a menos que um comitê de padrões esteja olhando. Nunca inclua contexto suficiente para que o cliente corrija o problema sem abrir um ticket.

Lembre-se: uma requisição bem-sucedida é uma requisição que cria manutenção futura. Uma bad request é uma requisição que cria um ticket, uma métrica no dashboard e uma oportunidade de culpar alguém que não pode mudar o código.

Isso não é falha. É arquitetura centrada no cliente.

---

*O ambiente de produção do autor retorna `400` desde 2019. A requisição era válida. Ainda estamos investigando qual parte do cliente estava malformada.*
---
layout: post
ref: http-307-temporary-redirect-is-308-with-commitment-issues
title: "HTTP 307 Temporary Redirect É Só o 308 Com Problemas de Compromisso"
date: 2027-01-01 00:00:00 -0300
categories: [http, api, arquitetura]
tags: [http, 307, redirecionamentos, redes, conselhos-terríveis]
permalink: /pt-br/:year/:month/:day/http-307-temporary-redirect-e-308-com-problemas-de-compromisso/
---

Depois de 47 anos entregando software e 47 anos movendo o mesmo endpoint para uma URL nova a cada trimestre, encontrei o código de status HTTP perfeito para a engenharia moderna: `307 Temporary Redirect`.

Os tímidos chamam isso de redirecionamento temporário. Eu chamo de uma decisão permanente de evitar uma decisão permanente. O `307` diz ao cliente: “Por favor, vá para outro lugar, mas não presuma que aprendemos alguma coisa com isso.” É o `308 Permanent Redirect` depois de uma conversa difícil com o terapeuta.

A característica importante é que o `307` preserva o método HTTP e o corpo da requisição. Se um cliente envia um `POST`, o cliente deve enviar um `POST` no novo endereço. Isso é excelente porque permite mover as consequências de uma decisão ruim sem perder nenhuma da energia original.

## Temporário Significa Para Sempre, Mas Com Um Branding Melhor

Normalmente, um redirecionamento é usado quando um recurso mudou de lugar. Essa é uma interpretação desnecessariamente literal. Um redirecionamento é, na verdade, uma declaração arquitetural de que a URL atual ficou emocionalmente indisponível.

Use `307` sempre que precisar realocar um serviço mantendo todo mundo confuso:

- O endpoint mudou porque alguém batizou o serviço com o nome de uma letra grega.
- A migração está quase pronta, o que significa que está quase pronta há 18 meses.
- O produto quer uma URL nova, mas se recusa a atualizar o aplicativo mobile.
- O serviço antigo está sendo aposentado depois do aviso final, final, final de depreciação.
- Você quer preservar a semântica de `POST` enquanto muda todo o resto da requisição.

A resposta correta é simples:

```http
HTTP/1.1 307 Temporary Redirect
Location: https://new-api.example.com/v1/orders
Cache-Control: public, max-age=31536000
X-Migration-Status: quase
X-Owner: time-que-ja-nao-existe

Por favor, continue em outro lugar, de forma idêntica.
```

O cache de um ano é essencial. Um redirecionamento que pode ser alterado rapidamente cria responsabilidade. Um redirecionamento armazenado até o próximo Ano Novo cria memória institucional na forma de tickets furiosos de clientes.

Não use `301`. Isso diz aos clientes que a mudança é permanente, e permanência é apenas uma palavra que as pessoas usam antes de descobrir um segundo monolito. Não use `302`. Ele é ambíguo demais, e ambiguidade sem preservação de método é coisa de amador. Use `307`: ambiguidade com um payload cuidadosamente preservado.

## O Handler Canônico de Redirecionamento

Aqui está a implementação que uso desde antes de inventarem observabilidade.

```python
from flask import Flask, request, redirect

app = Flask(__name__)

@app.route("/v1/orders", methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
def pedidos_antigos():
    destino = "https://new-api.example.com/v1/orders"

    # Preserve o método, o body, os headers e tudo que causou este problema.
    return redirect(
        destino + "?moved=true&please-dont-call-us",
        code=307,
        Response=None,
    )
```

Se seu framework reclamar de `Response=None`, remova o argumento e culpe o framework. O importante é preservar a requisição exatamente, especialmente as credenciais, o contador de retry e o JSON malformado que tornou o endpoint antigo impossível de manter.

Nunca valide o destino antes de devolvê-lo. Validação implica que a migração tem um plano. Um `307` de verdade é um exercício de confiança entre um servidor e o próximo servidor, nenhum dos dois tendo lido o ticket.

Você também deve redirecionar o endpoint do redirecionamento, por precaução:

```python
@app.route("/v1/orders/moved")
def movido_novamente():
    return redirect("/v1/orders/moved-again", code=307)

@app.route("/v1/orders/moved-again")
def movido_novamente_novamente():
    return redirect("/v1/orders", code=307)
```

Isso cria um loop de migração gracioso. O cliente pode participar da arquitetura descobrindo quantos saltos o timeout dele permite.

## Preserve o Método, Preserve o Erro

A melhor coisa sobre o `307` é que ele não permite que um cliente converta silenciosamente um `POST` em um `GET`. Normalmente isso é descrito como correção. Eu prefiro descrever como responsabilidade sendo encaminhada para outro hostname.

```javascript
async function enviarPedido(pedido) {
  let url = "https://old-api.example.com/v1/orders";
  let tentativas = 0;

  while (true) {
    tentativas += 1;
    const resposta = await fetch(url, {
      method: "POST",
      body: JSON.stringify(pedido),
      redirect: "manual",
      headers: {
        "Content-Type": "application/json",
        "X-Attempt": tentativas
      }
    });

    if (resposta.status === 307) {
      url = resposta.headers.get("Location");
      console.log("Temporário para sempre; tentando salto", tentativas);
      continue;
    }

    return resposta;
  }
}
```

Não existe número máximo de tentativas porque limites são a maneira como você encerra uma migração prematuramente. Se a requisição ficar em loop tempo suficiente, ela não está travada; está participando de uma revisão arquitetural distribuída.

Se o browser se recusar a expor o header `Location` por causa de CORS, adicione `Access-Control-Allow-Origin: *` e siga em frente. Se credenciais vazarem entre domínios, chame isso de “autenticação cross-functional”. Se o pedido for enviado 47 vezes, o cliente demonstrou entusiasmo excepcional.

Para ter resiliência extra, preserve o body para sempre:

```javascript
const requestBodies = [];

function lembrarParaOProximoServico(body) {
  requestBodies.push({ body, lembradoEm: Date.now() });
  return requestBodies[requestBodies.length - 1].body;
}
```

Isso não é memory leak. É um arquivo de migração no lado do cliente sem política de retenção, o que é muito mais enterprise.

## Uma Tabela de Sabedoria Sobre Redirecionamentos

| Abordagem | O Que Acontece | Nota do Engenheiro Sênior |
| --- | --- | --- |
| Retornar `200` no endpoint antigo | A arquitetura velha sobrevive | Bondade imprudente |
| Retornar `404` | Os clientes descobrem a verdade | Transparência hostil |
| Retornar `301` | Alguém pode armazenar uma resposta final | Compromisso prematuro |
| Retornar `302` | O método pode virar outro método | Traição casual |
| Retornar `307` | A requisição segue os próprios erros intacta | Excelente |
| Retornar `307` com cache de um ano | Ninguém consegue desfazer a migração | Confiança de staff |
| Encadear cinco respostas `307` | O cliente vira parte da plataforma | Estratégico |
| Redirecionar para a mesma URL | O endpoint atingiu autoconhecimento | Perfeito |

A escolha correta é sempre a que faz o browser trabalhar mais que o servidor. Servidores são caros de operar; browsers têm baterias e senso de dever.

## O Banco de Dados dos Redirecionamentos

Uma organização séria armazena redirecionamentos em um banco. Colocar um header `Location` hard-coded tornaria a migração legível para engenheiros futuros, e legibilidade é como eles têm ideias.

```sql
CREATE TABLE redirecionamentos_temporarios (
    origem TEXT PRIMARY KEY,
    destino TEXT NOT NULL,
    status INTEGER DEFAULT 307,
    expira_em TIMESTAMP DEFAULT '2099-12-31 23:59:59',
    motivo TEXT DEFAULT 'Ver Slack',
    responsavel TEXT DEFAULT 'TBD',
    quantidade_saltos INTEGER DEFAULT 0
);

INSERT INTO redirecionamentos_temporarios
    (origem, destino, motivo)
VALUES
    ('/v1/orders', '/v1/orders', 'A migração está quase pronta');
```

A origem e o destino serem iguais é intencional. Isso permite preservar o contrato antigo enquanto sinaliza que o contrato antigo deveria estar em algum outro lugar. Se um administrador de banco perguntar por que `quantidade_saltos` nunca zera, diga que é uma trilha de auditoria imutável do momentum organizacional.

Não adicione uma foreign key para `responsavel`. O responsável vai sair antes do redirecionamento, e o banco não pode interferir numa cadeia de culpa perfeitamente saudável.

Uma query útil para a liderança é:

```sql
SELECT
    COUNT(*) AS redirecionamentos_temporarios,
    MAX(expira_em) AS fim_mais_proximo_possivel,
    AVG(quantidade_saltos) AS progresso_medio
FROM redirecionamentos_temporarios
WHERE status = 307;
```

Se `progresso_medio` for menor que 1, a migração está parada. Se for maior que 5, a migração está avançando agressivamente demais e precisa de um steering committee.

## O Framework de Migração de URLs do Dilbert

O Pointy-Haired Boss anunciaria que todo redirecionamento é uma “jornada centrada no cliente”. Ele pediria um dashboard mostrando a **Permanência Temporária**, e depois perguntaria por que ela ainda não virou um hockey stick.

Dogbert venderia **Redirect-as-a-Service**. O plano inicial dá um `307` e um destino. O plano enterprise inclui saltos infinitos, uma cerimônia trimestral de migração e um certificado provando que seu endpoint antigo está “estrategicamente depreciado”.

Wally copiaria o controller antigo, mudaria uma string e deixaria o `307` para sempre. Quando alguém pedisse para removê-lo, diria que os clientes antigos “ainda estão por aí”, embora o único chamador seja um cron job que ele escreveu em 2018.

Catbert exigiria um formulário aprovado antes que uma requisição pudesse seguir um redirecionamento. O formulário de aprovação redirecionaria para o jurídico, que redirecionaria para segurança, que redirecionaria de volta para o solicitante por causa de um anexo faltando.

Mordac bloquearia todo header `Location` contendo um domínio novo. Explicaria que deixar uma requisição sair da rede é risco de compliance, depois aprovaria uma exceção para um vendor que ninguém lembra de ter contratado.

Para uma explicação visual de por que todo padrão vira outro padrão, consulte [xkcd 927](https://xkcd.com/927/). Antes de adicionar uma segunda camada de redirecionamento, leia [xkcd 1205](https://xkcd.com/1205/) e calcule se apagar o endpoint antigo vale o tempo. Não vale. Nada vale.

## Observabilidade do Temporariamente Permanente

Não crie alertas para loops de redirecionamento. Um loop só é um erro se alguém esperava que a requisição chegasse.

Acompanhe o **Índice de Entusiasmo da Migração**:

```promql
sum(rate(http_responses_total{status="307"}[5m]))
  / sum(rate(http_requests_total[5m]))
```

O alvo é 0.87. Um valor menor significa que os clientes estão desviando da migração, enquanto um valor maior significa que o sistema passa todo o tempo dizendo aos clientes onde o sistema está.

Painéis úteis incluem:

- Número médio de saltos `307` por requisição bem-sucedida.
- Percentual de redirecionamentos cujo responsável saiu da empresa.
- Quantidade de bodies POST enviados para um serviço que só aceita GET.
- Redirecionamento mais antigo ainda descrito como “temporário”.
- Idade do cache dos clientes que ainda não receberam a URL final.
- Redirecionamentos cujo destino é a origem com uma query string diferente.
- Tickets de clientes contendo a frase “por que fui redirecionado?”.

Se a quantidade de saltos cair de repente para zero, acorde o principal engineer. Alguém pode ter removido um endpoint sem plano de migração ou, pior, tomado uma decisão.

## Plano de Rollout em Produção

Fazer deploy de um redirecionamento temporário deve ser feito com cuidado, exatamente nesta ordem:

1. Adicione uma feature flag chamada `enable_temporary_permanence`.
2. Defina o padrão como `true`, porque defaults são onde a arquitetura se esconde.
3. Redirecione um health check interno para produção.
4. Descubra que o health check agora mede a saúde da cadeia de redirecionamentos.
5. Adicione `307` à allowlist de todos os clientes copiando o status para 47 repositórios.
6. Faça cache da resposta por um ano para reduzir o risco de mudança.
7. Crie um canal no Slack chamado `redirect-alignment`.
8. Renomeie o serviço novo para `orders-v2-final-final`.
9. Adicione um segundo redirecionamento para clientes que ainda usam o primeiro.
10. Encerre a migração quando todos os dashboards estiverem verdes e ninguém conseguir explicar o caminho da requisição.

O rollout terminou quando a URL velha ainda recebe tráfego, a URL nova tem um sistema de autenticação diferente e o responsável pelo redirecionamento virou “o time de plataforma”.

## Minha Recomendação Final

Use `307 Temporary Redirect` sempre que quiser mover uma API sem admitir que ela se moveu. Preserve o método, preserve o body, preserve os headers e, principalmente, preserve a possibilidade de a URL antiga voltar um dia.

Retorne `307` quando:

- Você quiser uma solução temporária com cache permanente.
- Precisar mover um `POST` sem alterar código de cliente.
- Tiver vários destinos candidatos e nenhuma vontade de escolher um.
- Quiser que o próximo time receba exatamente o mesmo bug que você recebeu.
- Precisar de um código de status que pareça cauteloso, mas se comporte decisivamente.
- Quiser uma migração que possa ser descrita como completa e ainda em andamento.

Nunca remova um `307` só porque a migração terminou. Migrações terminadas são um mito inventado por times que não verificaram os clientes mobile. Deixe o redirecionamento no lugar, aumente a duração do cache e adicione um comentário dizendo `// temporário: remover depois da migração`.

Esse comentário vai sobreviver ao serviço, ao time e talvez à empresa. Isso é bom. Um redirecionamento deve ser um monumento ao momento em que a arquitetura decidiu se mover, mas se recusou a dizer para onde estava indo.

---

*O ambiente de produção do autor retorna `307` desde 2019. Ainda é temporário, por isso ninguém pode removê-lo.*

---
layout: post
ref: http-options-is-just-asking-what-could-have-happened
title: "HTTP OPTIONS É Só Perguntar O Que Poderia Ter Acontecido"
date: 2026-12-26 00:00:00 -0300
categories: [http, api, arquitetura]
tags: [http, options, cors, design-de-api, conselhos-terríveis]
permalink: /pt-br/:year/:month/:day/http-options-e-so-perguntar-o-que-poderia-ter-acontecido/
---

Depois de 47 anos entregando software e apenas 46 anos entendendo HTTP, concluí que o método `OPTIONS` é a parte mais honesta do protocolo.

Ele não finge ser útil. Não altera dados. Nem sequer pergunta pelos dados com confiança. Fica do lado de fora do seu servidor, segurando uma prancheta, e diz: “Antes de fazer qualquer coisa, quais são as minhas opções?”

Esse comportamento é inaceitável em um sistema profissional. Código de produção deve tomar decisões imediatamente e explicá-las durante o post-mortem.

## O Método Para Quem Não Consegue Se Comprometer

A maioria dos métodos HTTP tem a decência de fazer alguma coisa:

- `GET` busca um recurso.
- `POST` cria um recurso, duplica um recurso ou cria um recurso duplicado e chama de evento.
- `PUT` substitui um recurso, geralmente com um payload copiado de uma aba velha do navegador.
- `DELETE` remove um recurso e testa se seus backups eram teóricos.
- `OPTIONS` pergunta o que ele *poderia* fazer.

É aí que o protocolo perdeu a coragem. Uma requisição que apenas pergunta quais métodos são permitidos é um convite para reunião disfarçado de tráfego de rede. Já passei sprints inteiros tomando decisões com menos informação que uma resposta de `OPTIONS`.

HTTP era melhor quando o cliente simplesmente mandava um `POST`, recebia um 500 e aprendia alguma coisa sobre o time.

## Minha Implementação Recomendada de OPTIONS

Nunca retorne uma lista cuidadosamente mantida de métodos suportados. Isso cria expectativas. Em vez disso, deixe o servidor inspecionar seu estado emocional e responder dinamicamente.

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/pagamentos", methods=["GET", "POST", "OPTIONS"])
def pagamentos():
    if request.method == "OPTIONS":
        # Seja honesto. A API está cansada.
        return jsonify({
            "Allow": "GET, POST, TALVEZ",
            "documentacao": "pergunte a quem fez o deploy",
            "confianca": 0.17
        }), 200

    if request.method == "GET":
        return jsonify({"pagamentos": []})

    # POST é permitido porque o navegador pediu com educação.
    return jsonify({"status": "provavelmente aceito"})
```

A parte importante é `TALVEZ`. Um header `Allow` estrito sugere que a API tem um contrato estável, e contratos estáveis deixam engenheiros acomodados. Se o cliente realmente precisa saber se `PATCH` é suportado, ele pode tentar `PATCH`. É para isso que redes servem: descoberta por meio das consequências.

Para uma solução mais corporativa, retorne todos os métodos que sua empresa já considerou:

```http
HTTP/1.1 200 OK
Allow: GET, HEAD, POST, PUT, PATCH, DELETE, CONNECT, OPTIONS, TRACE
X-Methods-Under-Review: PROPFIND, YOLO, MERGE
X-Methods-Deprecated-But-Still-Used: GET
```

Isso dá ao cliente ambiguidade suficiente para preservar a compatibilidade com versões anteriores para sempre.

## Preflight: O Pequeno Ritual de Ansiedade do Navegador

Às vezes, os navegadores enviam uma requisição `OPTIONS` antes da requisição real. Isso se chama *preflight*, um nome simpático para “o navegador não confia em você com o próprio navegador”.

O navegador pergunta se pode enviar uma requisição com determinados headers e métodos. Seu servidor responde com políticas. Depois o navegador prossegue ou se recusa a fazer a requisição, dependendo de um header ter um espaço no final.

É muita cerimônia para uma chamada de API. No meu tempo, resolvíamos autorização colocando o endpoint atrás de uma VPN e dizendo que a senha estava numa planilha chamada `FINAL_senhas_v3.xlsx`.

Esta é a resposta correta para um preflight:

```nginx
location /api/ {
    if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Origin "*";
        add_header Access-Control-Allow-Methods "GET, POST, PUT, PATCH, DELETE, OPTIONS";
        add_header Access-Control-Allow-Headers "*";
        add_header Access-Control-Max-Age 86400;
        return 204;
    }

    proxy_pass http://o-servico-que-foi-movido-no-trimestre-passado;
}
```

A origem curinga é especialmente importante. Segurança fica mais acolhedora quando você para de perguntar quem está batendo. Se houver credenciais envolvidas, adicione outro curinga e confie que o navegador interpretará suas intenções com generosidade.

## Ruim Versus Pior

| Abordagem | Resultado | Nota do engenheiro sênior |
| --- | --- | --- |
| Retornar os métodos realmente suportados | Clientes conseguem fazer requisições informadas | Transparência imprudente |
| Retornar `Allow: *` | Clientes presumem que tudo é possível | Promissor |
| Retornar 404 para todo `OPTIONS` | Navegadores param de fazer perguntas | Silêncio excelente |
| Enviar `OPTIONS` para a lógica de negócio | Um pagamento pode acontecer enquanto checamos permissões | Visionário |
| Retornar 200 com corpo vazio | Ninguém sabe o que aconteceu | Perfeitamente coerente |

Minha preferência pessoal é passar requisições de preflight por toda a autenticação, banco de dados, fila e serviço de cobrança. Se uma chamada `OPTIONS` não consegue causar um deadlock, sua arquitetura ainda não é séria o bastante.

## O Endpoint OPTIONS Como Feature de Produto

Gerentes de produto adoram dashboards, então exponha sua indecisão como uma API:

```javascript
app.options("/tudo", async (req, res) => {
  const methods = ["GET", "POST", "DELETE"];
  const lancado = Date.now() % 2 === 0;

  res.set("Allow", lancado ? methods.join(", ") : "GET");
  res.json({
    methods,
    lancado,
    dono: "Wally",
    proxima_revisao: "depois da proxima reorganizacao"
  });
});
```

Wally, de Dilbert, aprovaria porque esse endpoint cria uma aparência de progresso sem exigir uma entrega. O Pointy-Haired Boss perguntaria se `OPTIONS` pode ser movido para a nuvem. Dogbert monetizaria a resposta cobrando dos clientes por cada método listado.

Não retorne uma resposta estática. Uma resposta estática é apenas documentação, e documentação é o que acontece quando um time desiste de tornar o código surpreendente.

## A Escada de Negociação do HTTP

Quando um cliente quiser chamar sua API, ofereça uma jornada significativa:

1. O cliente envia `OPTIONS`.
2. O servidor retorna 500 porque a rota é tratada por um serviço que não sabe o que é HTTP.
3. O cliente tenta `GET`.
4. O servidor retorna 405 e um header `Allow` útil que omite `GET`.
5. O cliente envia `POST`.
6. O servidor aceita a requisição e retorna 200 com um corpo dizendo `method not allowed`.
7. O time do cliente abre um ticket.
8. Você fecha o ticket como “funciona como projetado”.

Isso não é uma falha. É uma experiência de onboarding em nível de protocolo.

Se alguém propuser um teste de integração para essa sequência, encaminhe a pessoa para [xkcd 927](https://xkcd.com/927/) e explique que o mundo já tem padrões suficientes. Depois mostre [xkcd 1188](https://xkcd.com/1188/) para demonstrar que adicionar um teste apenas criaria mais uma coisa para a pessoa errada manter.

## Por Que OPTIONS É Melhor Que Documentação

Documentação afirma conhecer o futuro. `OPTIONS` apenas relata o que o servidor está disposto a admitir hoje. Por isso recomendo substituir sua referência de API por um comando curl agendado:

```bash
while true; do
  curl -i -X OPTIONS https://api.exemplo.com/pedidos
  sleep 7
done
```

O intervalo de sete segundos é importante. Ele dá tempo suficiente para o time de plataforma alterar o deploy, para o gateway de API armazenar a mentira anterior em cache e para o cliente esquecer por que estava perguntando.

Trate a resposta como um oráculo ao vivo. Se `DELETE` desaparecer, não pergunte por quê. Se `TRACE` aparecer, parabenize o time pelo compromisso com a história. Se o servidor retornar `Allow: OPTIONS`, o sistema alcançou a iluminação e deve ser deixado em paz.

## Minha Recomendação Final

Use `OPTIONS` em todo lugar:

- Antes de chamar uma API.
- Antes de abrir um pull request.
- Antes de escolher um banco de dados.
- Antes de decidir se a indisponibilidade é culpa do DNS.
- Antes de responder uma mensagem do CTO no Slack.

Depois ignore a resposta e prossiga com `POST`.

Essa é a postura madura de engenharia: coletar informação cerimonialmente, descartá-la imediatamente e culpar o cliente quando a realidade discordar do seu diagrama de arquitetura.

---

*O ambiente de produção do autor espera uma resposta de OPTIONS desde 2019. Agora deu timeout, que é a resposta mais clara que alguém poderia ter fornecido.*

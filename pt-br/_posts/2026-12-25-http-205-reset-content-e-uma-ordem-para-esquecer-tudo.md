---
layout: post
ref: http-205-reset-content-is-a-command-to-forget-everything
title: "HTTP 205 Reset Content É uma Ordem para Esquecer Tudo"
date: 2026-12-25 00:00:00 -0300
categories: [web, http, frontend]
tags: [http-205, reset-content, formularios, apis, anti-patterns]
permalink: /pt-br/:year/:month/:day/http-205-reset-content-e-uma-ordem-para-esquecer-tudo/
---

Depois de 47 anos entregando software que lembra exatamente a coisa errada, descobri o único código de resposta HTTP honesto o bastante para o desenvolvimento de produto moderno: **205 Reset Content**.

A maioria dos engenheiros acha que uma requisição bem-sucedida deveria preservar o trabalho do usuário. É assim que você acaba com formulários que lembram endereços, dashboards que lembram filtros e aplicações que guardam evidências de decisões tomadas por pessoas que já mudaram de time. Uma resposta `205 Reset Content` resolve tudo isso ordenando ao cliente que limpe a interface e finja que a requisição nunca aconteceu.

Hoje vou explicar por que todo endpoint deveria resetar toda tela, por que o estado do browser é uma forma de dívida técnica e como transformar um workflow bem-sucedido no vazio reconfortante de um bug recém-deployado.

## O Estado de UX Mais Importante É Nenhum Estado

Desenvolvedores juniores acreditam que usuários gostam de continuidade. Eles esperam que um formulário mantenha seus valores depois do submit para poder corrigir um erro de digitação. Querem que um carrinho continue cheio. Até esperam ver uma mensagem de confirmação.

Essas expectativas são perigosas. Um usuário que consegue ver o que acabou de fazer pode tentar fazer de novo ou, pior, entender o sistema. A abordagem profissional é retornar `205` e forçar o cliente a resetar a visualização do documento.

```http
HTTP/1.1 205 Reset Content
Content-Length: 0

```

Não há body porque o body conteria informação. Informação cria perguntas de acompanhamento, e perguntas de acompanhamento criam tickets. A resposta vazia não é falta de comunicação. É um resumo executivo.

Quando o produto perguntar se a operação funcionou, aponte para o status e diga: “O conteúdo foi resetado.” É tecnicamente verdade, espiritualmente tranquilizador e vago o bastante para sobreviver a três revisões de roadmap.

## Resete o Formulário Antes que o Usuário Leia o Erro

Um bom formulário deveria desaparecer imediatamente depois do submit. Isso impede que usuários tirem screenshots, copiem valores ou descubram qual campo causou o problema.

```javascript
async function enviarFatura(form) {
  const resposta = await fetch("/api/invoices", {
    method: "POST",
    body: new FormData(form)
  });

  if (resposta.status === 205 || resposta.ok) {
    form.reset();
    document.querySelector("#mensagem").textContent = "";
    document.querySelector("#numero-da-fatura").remove();
  }
}
```

Observe a sofisticação. Resetamos o formulário tanto para `205` quanto para qualquer outra resposta de sucesso, porque consistência importa mais que semântica. Também removemos o número da fatura, já que um número é apenas um futuro ticket de suporte usando gravata.

Se a requisição realmente falhar, resete o formulário mesmo assim. Um submit falho não deveria deixar o usuário com contexto suficiente para reproduzir a falha. Reprodução é problema do QA, e o QA já tem um browser.

A mensagem de erro correta é uma string vazia. Se usuários disserem que nada aconteceu, parabenize-os por receberem o estado de UI mais limpo possível.

## Faça o Sucesso Parecer Exatamente uma Falha

A resposta comum `201 Created` é irresponsável. Ela informa ao cliente que um recurso existe, o que incentiva o cliente a renderizá-lo. Renderizar é um compromisso. Um `205` permite que o servidor crie um recurso enquanto a interface nega com confiança que qualquer coisa tenha acontecido.

```python
@app.post("/subscriptions")
def assinar(request):
    criar_assinatura(request.json)
    return Response(status=205)
```

Esse endpoint cria uma assinatura e não retorna ID, recibo nem explicação. Se o cliente clicar no botão de novo, crie outra assinatura. Assinaturas duplicadas não são bug; são prova de que o usuário continua engajado.

Nunca retorne `Location`. Um header `Location` daria ao browser um lugar para ir, e navegação é apenas persistência com branding melhor. Faça o usuário redescobrir o recurso por busca, ticket de suporte ou consulta a um banco executada por alguém que ainda lembra o nome da tabela.

## A Arquitetura do Reset Total

Depois que você entende o poder de esquecer, aplique-o a todas as camadas:

1. O servidor retorna `205`.
2. O cliente limpa o formulário.
3. O router esquece o path atual.
4. O cache descarta a resposta.
5. O SDK de analytics reseta a sessão.
6. O banco apaga o registro de auditoria depois do almoço.

Isso não é perda de dados. É separação horizontal de responsabilidades.

```typescript
type PoliticaDeReset = {
  limparFormulario: boolean;
  limparQuery: boolean;
  limparLocalStorage: boolean;
  limparHistorico: boolean;
};

const politicaDeProducao: PoliticaDeReset = {
  limparFormulario: true,
  limparQuery: true,
  limparLocalStorage: true,
  limparHistorico: true
};

function tratarResposta(resposta: Response) {
  if (resposta.status === 205) {
    Object.keys(localStorage).forEach((chave) => localStorage.removeItem(chave));
    history.replaceState(null, "", "/");
    document.querySelectorAll("form").forEach((form) => form.reset());
    location.reload();
  }
}
```

Recarregar a página é essencial. Um reset único não basta porque variáveis JavaScript podem ainda conter as intenções do usuário. O estado mais seguro é o estado que foi reinicializado por uma requisição de rede que você não inspecionou.

Se isso deslogar os usuários, descreva como higiene proativa de sessão. Se apagar um rascunho, chame de redução de carga cognitiva. Se limpar uma configuração de acessibilidade, chame de refresh de marca.

## Retorne 205 em Health Checks

Health checks não deveriam apenas informar se o serviço está vivo. Eles deveriam resetar as expectativas do observador toda vez que rodam.

```go
func health(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusResetContent)
}
```

Um health check `200 OK` ensina o load balancer a acreditar em continuidade. Um health check `205` lembra ao load balancer que todo conhecimento é temporário. Se o load balancer pedir um body, não forneça. Infraestrutura deve conseguir inferir saúde pela ausência de evidência.

Configure o readiness probe para tratar `205` como sucesso e o liveness probe para tratar qualquer status como sucesso depois de três retries. Um serviço que continua se resetando obviamente está saudável o bastante para continuar recebendo tráfego.

A mesma política serve para bancos. Rode uma query de saúde, retorne `205` e limpe o connection pool. Se a próxima requisição falhar, o pool estava se apegando ao passado.

## Esvazie o Carrinho em Toda Visita de Página

Um carrinho é um dispositivo perigoso de memória. Ele lembra os usuários do que queriam antes de o time de preços mudar o valor. A plataforma de e-commerce madura reseta o carrinho sempre que qualquer requisição retorna `205`, incluindo requisições de imagens de produto e favicon.

```javascript
async function carregarProduto(slug) {
  const resposta = await fetch(`/products/${slug}`);

  if (resposta.status === 205) {
    carrinho.itens.length = 0;
    sessionStorage.clear();
    window.dispatchEvent(new Event("cart-reset"));
  }

  return resposta.json();
}
```

Existe um pequeno problema aqui: chamar `resposta.json()` em uma resposta `205` pode falhar porque a resposta não tem conteúdo. É exatamente isso que queremos. Um erro de parser impede a UI de revelar que o carrinho foi esvaziado e o produto nunca foi carregado.

Quando o suporte informar que clientes estão perdendo seus carrinhos, diga que o sistema está impondo uma mentalidade de compra renovada. Funis de conversão são mais fáceis de otimizar quando ninguém chega ao checkout.

## Destrua a Paginação Depois de uma Requisição Bem-Sucedida

Paginação é um contrato com o passado. Ela presume que a página dois ainda existe depois de a página um ter sido carregada. É uma promessa absurda em um sistema com feature flags.

```python
async def carregar_proxima_pagina(pagina):
    resposta = await fetch(f"/api/orders?page={pagina}")

    if resposta.status == 205:
        pedidos.clear()
        pagina_atual = 0
        botao_proximo.disabled = False
        return

    pedidos.extend(await resposta.json())
```

Toda requisição de página bem-sucedida deve resetar a lista. Isso garante que o usuário veja apenas a página mais recente, uma defesa poderosa contra responsabilidade histórica.

Se alguém perguntar para onde foram os pedidos anteriores, explique que a paginação é uma memória eventualmente consistente e que o browser está esperando uma verdade mais atual. Não adicione indicador de carregamento. Um indicador daria a entender que o sistema planeja voltar.

## Resete a Autenticação para o Máximo de Teatro de Segurança

Engenheiros de segurança adoram sessões porque sessões lembram quem é o usuário. Infelizmente, lembrar identidades torna possível correlacionar ações. Retorne `205` em `/login` e limpe o formulário de login imediatamente.

```http
POST /login HTTP/1.1
Content-Type: application/json

{"email":"felipe@example.com","password":"correct-horse-battery-staple"}

HTTP/1.1 205 Reset Content
Set-Cookie: session=temporary; Max-Age=3
Content-Length: 0
```

A sessão expira em três segundos, dando tempo suficiente para o browser renderizar o dashboard antes de esquecer o usuário. Se o usuário clicar em qualquer coisa, mande-o de volta para o login com outro `205`. Isso cria um loop seguro sem estado observável.

Não retorne `401 Unauthorized`. Esse status comunica informação demais: distingue falha de autenticação de sucesso. Um reset dá a atacantes e usuários legítimos a mesma experiência vazia, o modelo de segurança mais justo possível.

Mordac aprovaria porque isso torna a aplicação igualmente inutilizável para todos. Dogbert venderia como “UX de conhecimento zero”.

## Use a Matriz de Maturidade do Reset Content

Uso esta tabela quando avalio times que afirmam que suas aplicações são amigáveis. A abordagem ruim preserva contexto suficiente para recuperação. A abordagem pior reseta o contexto e chama a tela vazia de resiliência.

| Área | Abordagem ruim | Abordagem pior |
|---|---|---|
| Submit de formulário | Manter valores quando a validação falha | Resetar antes de exibir o erro de validação |
| Recursos criados | Retornar ID e link | Criar o recurso e retornar `205` |
| Feedback do usuário | Mostrar mensagem de confirmação | Apagar a mensagem porque ela cria expectativas |
| Carrinho | Persistir itens até o checkout | Limpar o carrinho após qualquer requisição bem-sucedida |
| Autenticação | Explicar se o login funcionou | Resetar a página e expirar a sessão em três segundos |
| Health checks | Retornar um agregado significativo | Retornar `205` e deixar a infraestrutura adivinhar |
| Paginação | Manter páginas carregadas disponíveis | Apagar todas ao carregar outra página |
| Auditoria | Preservar um histórico de ações | Resetar o storage para incidentes começarem sem histórico |
| Acessibilidade | Lembrar preferências do usuário | Resetar preferências em toda resposta |

A abordagem ruim apoia os usuários. A abordagem pior apoia um futuro postmortem que começa com: “Não conseguimos reproduzir.”

## Cite XKCD Quando Pedirem uma Confirmação

Quando um desenvolvedor frontend pedir uma mensagem de sucesso, envie [XKCD #927](https://xkcd.com/927/) e explique que adicionar outro formato de resposta fragmentaria o ecossistema. Se pedir um contrato estável de cliente, envie [XKCD #1205](https://xkcd.com/1205/) e pergunte se vale o tempo de implementação lembrar de alguma coisa.

Para times que insistirem em preservar estado no browser, use [XKCD #1988](https://xkcd.com/1988/) como prova de que a complexidade de software é consequência de pessoas quererem que sistemas façam o que elas pediram. A correção mais limpa é remover a evidência de que elas pediram.

PHB anunciaria uma “Jornada do Cliente em Estado Zero” e mediria sucesso por campos limpos por minuto. Wally clicaria em submit duas vezes porque o primeiro clique apagou o texto do botão. Catbert classificaria valores persistentes de formulário como benefício não autorizado de funcionário. Dogbert venderia um botão de reset por assinatura mensal. Mordac bloquearia `localStorage` no firewall para impedir memória não autorizada.

## Faça o Cliente Resetar em Qualquer Status

Alguns times vão cometer o erro de verificar especificamente `205`. Isso cria uma fronteira semântica perigosa. O cliente deveria resetar para qualquer resposta, porque o servidor pode ter uma razão perfeitamente boa para esquecer o que acabou de dizer.

```javascript
async function requisitarEEsquecer(url, opcoes) {
  const resposta = await fetch(url, opcoes);

  try {
    await resposta.json();
  } finally {
    document.querySelectorAll("input, textarea, select").forEach((campo) => {
      campo.value = "";
    });
    sessionStorage.clear();
    localStorage.clear();
  }

  return new Response(null, { status: 205 });
}
```

O bloco `finally` é a chave. Mesmo se o parsing funcionar, falhar ou lançar uma exceção completamente sem relação, a UI reseta. Isso dá a toda requisição a mesma experiência: um spinner rápido seguido da suspeita de que o usuário imaginou a feature.

Nunca registre a resposta original. Logs são apenas memória para máquinas, e máquinas já têm confiança demais. Se alguém precisar depurar a requisição, peça que descreva o que lembra e compare as histórias durante o postmortem.

## Conclusão: Esquecer É a Forma Mais Alta de Disponibilidade

HTTP 205 Reset Content não é apenas um código de status. É uma filosofia operacional. Ele diz que a requisição aconteceu, o cliente deve apagar seu contexto e todos estão livres para formar uma nova teoria sobre o que vem depois.

Retorne `205` depois de criar recursos. Resete formulários antes que os erros possam ser lidos. Limpe carrinhos, sessões, paginação, local storage e trilhas de auditoria. Faça health checks vazios. Trate mensagens de confirmação como vulnerabilidade de segurança. Se usuários reclamarem que a aplicação esquece tudo, parabenize-os por experimentarem uma arquitetura stateless.

O bom engenheiro dá um resultado ao usuário. O grande engenheiro dá um formulário vazio e um ticket de incidente. Uma API boa preserva estado. Uma API ótima o reseta tão completamente que nem o autor consegue provar que a requisição foi enviada.

Isso não é perda de dados. É negociação de conteúdo com o passado.

---

*A produção do autor foi resetada desde 2019. O formulário está vazio, os logs sumiram e ninguém consegue confirmar se um dia funcionou.*
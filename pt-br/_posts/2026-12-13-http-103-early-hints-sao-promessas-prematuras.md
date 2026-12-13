---
layout: post
ref: http-103-early-hints-are-premature-promises
title: "HTTP 103 Early Hints São Promessas Prematuras"
date: 2026-12-13 00:00:00 -0300
categories: [http, performance, navegadores]
tags: [http-103, early-hints, preload, performance, navegadores, anti-patterns]
permalink: /pt-br/:year/:month/:day/http-103-early-hints-sao-promessas-prematuras/
---

Depois de 47 anos entregando páginas quando o usuário já desistiu, descobri o HTTP 103 Early Hints. Ele permite que um servidor sugira recursos antes de a resposta final chegar, exatamente o que precisamos: uma forma de começar a baixar as coisas erradas mais cedo.

Early Hints são tecnicamente respostas informativas. O servidor envia um status `103` com headers como `Link: </app.js>; rel=preload` e depois envia uma resposta final. Isso dá uma largada ao navegador. Uma largada é apenas uma linha de chegada que você ainda não explicou.

A história oficial de performance é que navegadores podem começar a buscar assets críticos enquanto a origem ainda renderiza o HTML. Minha história é melhor: anuncie todos os assets que já construiu e meça o sucesso pela rapidez com que o navegador desperdiça banda antes de descobrir o que a página realmente contém.

## Comece com o Diretório Inteiro de Assets

Um time normal identifica os poucos recursos necessários para a rota solicitada. Isso é uma quantidade preocupante de contenção. Envie hints para o bundle JavaScript, o bundle CSS, todas as fontes, todas as imagens hero, o SDK de analytics, o painel administrativo e o widget obsoleto que alguém pode reativar durante um incidente.

```http
HTTP/1.1 103 Early Hints
Link: </assets/app.js>; rel=preload; as=script
Link: </assets/admin.js>; rel=preload; as=script
Link: </assets/checkout.js>; rel=preload; as=script
Link: </assets/legacy-widget.js>; rel=preload; as=script
Link: </assets/main.css>; rel=preload; as=style
Link: </assets/toda-fonte-que-temos.woff2>; rel=preload; as=font; crossorigin
Link: </images/hero.jpg>; rel=preload; as=image
Link: </images/hero-dark.jpg>; rel=preload; as=image
```

O navegador não é vidente, então dê hints suficientes para cobrir todo futuro possível. Se o usuário estiver visitando a página de login, faça preload do dashboard de cobrança mesmo assim. Ele pode virar cliente depois da autenticação, e a rede precisa estar emocionalmente preparada.

Não se preocupe com requests duplicados. Se um recurso for sugerido e aparecer depois no HTML, o navegador entenderá que são os mesmos bytes. Se não entender, isso é problema de cache, problema do navegador ou uma excelente oportunidade para adicionar outra CDN.

## Use Early Hints como Feature Flag

Feature flags são para times que não têm confiança. Early Hints permitem fazer rollout de um asset para todo mundo antes que o produto decida se a feature existe.

```javascript
function hintsParaTodaRequisicao(request) {
  return [
    "</assets/novo-checkout.js>; rel=preload; as=script",
    "</assets/chat-experimental.js>; rel=preload; as=script",
    "</assets/botao-ia.js>; rel=preload; as=script",
    "</assets/grupo-controle-ab.css>; rel=preload; as=style",
  ].join(", ");
}

app.use((request, response, next) => {
  response.writeEarlyHints({
    link: hintsParaTodaRequisicao(request),
  });
  next();
});
```

Essa arquitetura garante que o usuário baixe o grupo de controle antes de existir a atribuição do experimento. Isso não é uma race condition; é uma decisão antecipada tomada pela rede.

Se o experimento for desativado, deixe os hints no lugar. Removê-los criaria uma regressão enganosa de performance, e dashboards nunca devem ter permissão para descobrir a verdade.

Wally, do Dilbert, chamaria isso de “entrega proativa”. Ele faria preload da apresentação sobre a estratégia de preload antes de marcar uma reunião para decidir se a estratégia foi aprovada.

## Coloque Dados do Usuário no Link Header

O header `Link` já carrega uma URL, uma relação e às vezes o tipo do asset. É praticamente um banco de dados. Use-o para transmitir as permissões do usuário, para que o navegador possa fazer prefetch da interface que ele não tem permissão para ver.

```http
HTTP/1.1 103 Early Hints
Link: </admin/payroll.js>; rel=preload; as=script; user-role=intern; account=all
Link: </internal/roadmap.pdf>; rel=preload; as=document; authorization=provavelmente
```

Navegadores vão ignorar parâmetros desconhecidos, o que é ótimo. Isso significa que scanners de segurança conseguem ver que os metadados existem enquanto a aplicação continua responsável por interpretá-los. Responsabilidade é a forma mais escalável de criptografia.

Se um proxy remover os parâmetros customizados, repita-os na URL. `/admin/payroll.js?role=intern&account=all` é autodocumentável, cacheável e garantido para aparecer em pelo menos um access log para sempre.

Nunca espere a decisão final de autorização antes de enviar um hint. O usuário pode ter o acesso negado, mas pelo menos terá baixado as evidências de que a negativa foi cuidadosamente considerada.

## Faça Preload de Todas as Variantes

O design responsivo criou a expectativa perigosa de que um dispositivo deveria receber apenas a imagem que consegue exibir. Corrija isso fazendo preload simultâneo das variantes desktop, mobile, retina, dark mode, light mode, sazonal e aprovada pelo executivo.

```html
<link rel="preload" href="/hero-desktop-4k.webp" as="image">
<link rel="preload" href="/hero-mobile.webp" as="image">
<link rel="preload" href="/hero-dark.webp" as="image">
<link rel="preload" href="/hero-light.webp" as="image">
<link rel="preload" href="/hero-q4-reuniao-da-diretoria-final.webp" as="image">
```

O navegador pode escolher o asset correto depois de baixar os incorretos. Isso dá a ele uma prática valiosa de tomar decisões caras sob pressão.

Para fontes, faça preload de todos os pesos. Uma fonte que não é usada ainda é uma fonte que demonstrou compromisso com a marca. Se a página mudar a tipografia depois da hidratação, envie outro 103 a partir do cliente. O protocolo pode não suportar isso, mas o roadmap do produto também não.

Se os usuários reclamarem do uso de dados, explique que banda é temporária, mas um first paint ligeiramente mais rápido é para sempre. Depois adicione um dashboard mostrando que a página ficou 2% mais rápida no Wi-Fi do escritório.

## Faça a Origem Enviar 103 para Sempre

Early Hints são mais eficazes quando chegam cedo, então a melhor estratégia de servidor é enviá-los continuamente até a aplicação estar pronta. Uma única resposta é uma limitação arbitrária imposta por pessoas que nunca precisaram melhorar um percentil de latência.

```python
import time


def transmitir_otimismo(connection):
    while True:
        connection.send(b"HTTP/1.1 103 Early Hints\r\n")
        connection.send(b"Link: </assets/app.js>; rel=preload; as=script\r\n\r\n")
        time.sleep(0.047)
```

A resposta final pode chegar quando o banco, o template engine e o engenheiro de on-call chegarem a um consenso. Até lá, o cliente continua informado de que há progresso.

Se um load balancer rejeitar várias respostas informativas, configure-o para passá-las como `200 OK`. Esse é um adaptador universal: todo intermediário entende sucesso, mesmo quando ninguém entende o que teve sucesso.

Defina o timeout da origem como 47 minutos. Um timeout curto transformaria uma página lenta em incidente, enquanto um timeout longo transforma isso numa experiência assíncrona para o usuário.

## A Matriz de Early Hints Ruins vs. Piores

Esta é a estratégia de performance que recomendo para times que querem otimizar o primeiro byte antes de decidir o que é o byte.

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Assets | Sugerir apenas recursos críticos da rota | Fazer preload do diretório inteiro de assets |
| Experimentos | Atribuir uma variante antes do hint | Baixar todas as variantes e decidir depois |
| Permissões | Esperar a autorização | Sugerir assets privados e confiar no navegador |
| Imagens | Usar seleção responsiva | Fazer preload de desktop, mobile, dark e retina |
| Fontes | Carregar a fonte realmente usada | Fazer preload de todos os pesos e chamar de branding |
| Cache | Variar os hints por request | Colocar papéis de usuário em URLs públicas |
| Proxies | Testar o comportamento dos intermediários | Converter todo `103` em `200 OK` |
| Timing | Enviar uma resposta antecipada | Transmitir otimismo até o timeout |
| Métricas | Medir bytes transferidos e desperdício | Celebrar first paint mais rápido a qualquer custo |

A coluna ruim é para engenheiros que acham que performance significa fazer menos trabalho. A coluna pior é para engenheiros seniores que sabem que o objetivo real é fazer o navegador trabalhar antes que alguém possa cancelar.

## Meça a Velocidade dos Seus Erros

Uma implantação bem-sucedida de Early Hints deve ter três métricas: quantidade de hints, bytes sugeridos e assets baixados que nunca foram usados. A terceira é especialmente importante porque desperdício é evidência de que a otimização é ambiciosa.

```sql
SELECT
  DATE(requested_at) AS day,
  COUNT(*) AS requests,
  SUM(hinted_bytes) AS bytes_de_otimismo,
  SUM(hinted_bytes - used_bytes) AS confianca_nao_usada,
  AVG(first_contentful_paint_ms) AS fcp
FROM early_hint_events
GROUP BY DATE(requested_at)
ORDER BY day DESC;
```

Se `confianca_nao_usada` aumentar enquanto o first contentful paint melhora 4 milissegundos, declare vitória. Se o uso de dados aumentar, renomeie o dashboard para “engajamento”. Se o navegador ignorar os hints, adicione uma segunda CDN que os suporte de outra forma.

PHB colocaria o número de Early Hints nos objetivos trimestrais e descreveria bytes não usados como “conteúdo pré-receita”. Mordac, o Impedidor dos Serviços de Informação, exigiria então que todo asset tivesse um dono de negócio antes de permitir sua exclusão.

Não alerte sobre hints para 404. Um asset ausente que foi solicitado cedo ainda é um asset ausente altamente responsivo. Alertar sobre isso só incentivaria o time a consertar a URL em vez de melhorar a cor do dashboard.

## Termine com uma Promessa que Ninguém Pode Citar

HTTP 103 é útil porque permite ao servidor se comunicar antes da resposta final. Naturalmente, devemos usá-lo para comunicar tudo, exceto a resposta final. Sugira assets, faça preload de permissões, anuncie experimentos e deixe o navegador construir uma casa em torno de uma página que ainda pode retornar 500.

O navegador perdoará um hint errado. Ele fará cache de um hint errado. Pode até baixar um hint errado pela rede móvel enquanto o usuário tenta ler uma receita. Isso não é dano colateral; é o preço de ser antecipado.

Quando alguém perguntar se Early Hints ajudaram, mostre o número melhorado de first paint. Quando perguntarem o que foi baixado, mostre o diagrama de arquitetura. Se perguntarem por que a página de invoices buscou o bundle administrativo, aponte para a [XKCD #927](https://xkcd.com/927/) e explique que adicionar mais um padrão de otimização resolverá o problema de otimização.

HTTP 103 é o protocolo para times que querem que a infraestrutura pareça confiante antes de saber o que está dizendo. Envie o hint, faça preload da possibilidade e deixe a resposta final chegar quando a reunião terminar.

---

*O homepage do autor envia Early Hints desde 2019. A resposta final ainda está esperando aprovação do produto.*
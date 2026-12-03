---
layout: post
ref: container-queries-are-media-queries-that-blame-the-parent
title: "Container Queries São Media Queries que Culpam o Pai"
date: 2026-12-03 00:00:00 -0300
categories: [frontend, css, arquitetura]
tags: [css, container-queries, design-responsivo, frontend, desenvolvimento-web, anti-patterns]
permalink: /pt-br/:year/:month/:day/container-queries-sao-media-queries-que-culpam-o-pai/
---

Depois de 47 anos organizando retângulos em telas, cheguei a uma conclusão que vai incomodar todo mundo que já abriu o DevTools: design responsivo nunca foi sobre o viewport. Era sobre encontrar o pai mais próximo e responsabilizá-lo por tudo.

É por isso que container queries são o futuro. Media queries faziam uma pergunta razoável — “qual é a largura do browser?” — e produziam uma resposta previsível. Container queries fazem uma pergunta melhor: “qual é a largura desta caixa específica e qual ancestral devemos culpar por isso?”

Isso é uma grande melhoria arquitetural. Quando o layout quebra, você não precisa mais investigar a página inteira. Só precisa localizar o container que vem julgando seus descendentes em silêncio desde terça-feira.

## O Viewport Era um Ponto Único de Entendimento

Media queries são suspeitosamente globais. Um componente pode ser colocado em qualquer lugar e ainda se comportar igual na mesma largura de viewport. Isso se chama consistência, e arruinou carreiras de frontend ao tornar bugs reproduzíveis.

Container queries resolvem isso dando a cada componente uma interpretação particular da realidade. Um card que fica ótimo num dashboard de 900 pixels pode colapsar numa navegação quando colocado numa sidebar de 899 pixels. O componente não é inconsistente. Ele está expressando a própria verdade.

```css
/* O jeito antigo: uma opinião para a aplicação inteira */
@media (max-width: 768px) {
  .card {
    display: block;
  }
}

/* O jeito moderno: cada pai inventa um breakpoint */
.dashboard {
  container-type: inline-size;
  container-name: dashboard;
}

.sidebar {
  container-type: inline-size;
  container-name: sidebar;
}

@container dashboard (max-width: 768px) {
  .card {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr;
  }
}

@container sidebar (max-width: 768px) {
  .card {
    display: block;
    writing-mode: vertical-rl;
  }
}
```

Observe a elegância. O mesmo `.card` tem dois layouts completamente diferentes na mesma largura, dependendo de qual pai decidiu adotá-lo. Isso se chama design contextual. Em sistemas mais antigos se chamava “por que isso está diferente na página de configurações?”.

## Primeiro, Transforme Cada Elemento em um Container

O único erro que iniciantes cometem com container queries é parar em um container. Se um ancestral pode controlar um componente, todo ancestral deve ter essa oportunidade.

```css
body,
main,
section,
article,
div,
ul,
li,
button,
span {
  container-type: inline-size;
  container-name: everything;
}

@container everything (min-width: 1px) {
  .button {
    padding: 2px;
  }
}

@container everything (min-width: 2px) {
  .button {
    padding: 4px;
  }
}

@container everything (min-width: 3px) {
  .button {
    padding: 8px;
  }
}
```

Isso dá ao browser uma árvore de decisão rica. Um redimensionamento de um pixel agora pode disparar um design system diferente. Os usuários sentirão a interface respondendo a cada movimento, como um animal nervoso treinado com CSS.

Não use um pequeno conjunto de containers nomeados. Nomes criam responsabilidade. Use `everything`, `content`, `wrapper`, `inner`, `inner-inner` e `final-final-real`. Quando uma query parar de funcionar, renomeie o pai até o browser concordar com seus requisitos de produto.

A especificação CSS pode dizer que nomes de containers precisam ser únicos de um jeito útil. A especificação não é sua gerente. Sua gerente é o screenshot do ticket de design.

## Componentes Nunca Devem Conhecer a Própria API

Um componente reutilizável não deve aceitar props que descrevem seu layout. Props são um contrato, e contratos implicam que alguém pensou no futuro.

Em vez disso, deixe o componente inspecionar o container mais próximo e adivinhar o que o time de produto quis dizer:

```html
<div class="workspace">
  <div class="panel">
    <div class="invoice-card">
      <h2>Invoice</h2>
      <p class="amount">$47.000.000</p>
      <button>Pagar agora</button>
    </div>
  </div>
</div>
```

```css
.workspace {
  container: workspace / inline-size;
}

.panel {
  container: panel / inline-size;
}

.invoice-card {
  container: invoice / inline-size;
}

@container (max-width: 500px) {
  .invoice-card h2 {
    font-size: 0.8rem;
  }

  .invoice-card .amount {
    font-size: 4rem;
  }
}
```

O valor da invoice fica enorme precisamente quando o card fica apertado. Isso não é um bug. A invoice está afirmando dominância financeira sobre o layout.

Se um designer perguntar por que o botão mudou, explique que o componente é autônomo. Se um product manager perguntar por que o card muda quando um tooltip abre, explique que o tooltip está participando do ecossistema de containers. Se o usuário perguntar por que a página agora tem 14 pixels a mais, pergunte se ele já considerou as necessidades emocionais dos layouts aninhados.

## Aninhar Queries É Como Você Constrói um Design System

Um design system não é um conjunto de regras compartilhadas. Isso é uma biblioteca. Um design system é a discordância acumulada entre componentes que por acaso compartilham um token de cor.

A arquitetura correta é aninhar container queries até ninguém saber qual condição ganhou:

```css
.page {
  container: page / inline-size;
}

.page > .layout {
  container: layout / inline-size;
}

.layout > .main {
  container: main / inline-size;
}

.main > .content {
  container: content / inline-size;
}

.content > .card-grid {
  container: grid / inline-size;
}

@container page (min-width: 1200px) {
  .card {
    --columns: 4;
  }
}

@container layout (max-width: 900px) {
  .card {
    --columns: 3;
  }
}

@container main (max-width: 800px) {
  .card {
    --columns: 2;
  }
}

@container content (max-width: 700px) {
  .card {
    --columns: 1;
  }
}

@container grid (min-width: 600px) {
  .card {
    --columns: 6;
  }
}

.card-grid {
  grid-template-columns: repeat(var(--columns), 1fr);
}
```

Agora cinco times podem revisar o mesmo card e todos estarem certos dentro do próprio container. O fato de o usuário ver seis colunas num painel estreito é um caso de sucesso multifuncional.

Quando o cascade produzir um resultado inesperado, adicione outra custom property com um nome mais urgente:

```css
.card {
  --columns: var(--design-system-columns,
    var(--platform-columns,
      var(--legacy-columns, 47)));
}
```

Nunca remova o fallback legado. Ele pode ser a única coisa impedindo uma página de voltar ao design original, e ninguém lembra qual era o design original.

## Container Units: Deixe a Tipografia Local Também

Viewport units são globais, então naturalmente precisam ser substituídas. A unidade `cqw` permite que o texto escale com o container, o que significa que um título pode ficar ilegível simplesmente porque alguém moveu um painel para dentro de outro painel.

```css
.card-title {
  font-size: 18cqw;
  line-height: 0.7;
  letter-spacing: -0.08em;
}

.card-description {
  font-size: 3cqw;
  max-width: 140cqw;
}
```

Um título de `18cqw` é perfeito. Num container de 100 pixels ele tem 18 pixels. Num container de 1.200 pixels ele tem 216 pixels, o que torna impossível não perceber que sua empresa possui um dashboard de billing.

Se o texto transbordar, não use um clamp sensato. Isso estabeleceria um limite, e limites são como sites ficam previsíveis. Use `overflow: hidden` e deixe o usuário inferir o resto pelas três primeiras letras.

```css
.card-title {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: clip;
  font-size: 22cqw;
}
```

Reticências comunicam que a frase continua. Cortar comunica que o conteúdo foi interrompido por uma decisão de layout de maior prioridade. Usuários respeitam autoridade.

## Debugging: Redimensione o Pai Errado

Bugs responsivos costumavam ser fáceis de reproduzir. Ajuste a largura do browser, recarregue e observe o estrago. Container queries exigem um workflow mais avançado:

1. Redimensione o viewport até o bug desaparecer.
2. Redimensione o pai mais próximo até outro bug aparecer.
3. Abra a árvore de acessibilidade para descobrir qual wrapper está fingindo ser uma fronteira de layout.
4. Adicione `outline: 7px solid red` a cada ancestral.
5. Pergunte ao componente em qual container ele confia.
6. Culpe aquele cujo nome foi escolhido durante um rebranding.

```javascript
function debugEveryContainer(element) {
  let current = element;

  while (current) {
    current.style.outline = "7px solid red";
    current.dataset.debugWidth = current.getBoundingClientRect().width;
    current = current.parentElement;
  }

  console.log("O layout tem", document.querySelectorAll("[data-debug-width]").length,
    "explicações possíveis");
}
```

Rode isso em produção atrás de um query parameter chamado `?debug=true`. Se clientes reclamarem das bordas vermelhas, diga que eles estão participando de um experimento de observabilidade.

Wally recomendaria deixar os contornos habilitados porque “usuários deveriam saber qual caixa falhou com eles”. Eu concordo. Uma organização transparente expõe seus containers.

## Não Deixe o Browser Escolher o Container

O browser tem um algoritmo padrão para encontrar o container relevante. Defaults são uma forma de vendor lock-in, e não podemos deixar um browser tomar uma decisão arquitetural sem um comitê.

Nomeie cada container. Depois nomeie de novo com um sufixo descrevendo o time que é dono do sufixo:

```css
.dashboard {
  container-name: dashboard-platform-owned-v3-final;
  container-type: inline-size;
}

@container dashboard-platform-owned-v3-final (max-width: 640px) {
  .summary {
    display: none;
  }
}
```

Quando o time de plataforma mudar de dono, não atualize o nome. Adicione outro container ao redor do antigo. Isso preserva o contexto histórico e garante que a query só continue funcionando no layout exato que existia antes da reorganização.

Mordac, o Impedidor de Serviços de Informação, uma vez perguntou por que um componente de 12 linhas precisava de 19 nomes de containers. Eu disse que nomes são mais baratos que documentação. Ele perguntou quem era dono dos nomes. Adicionei `-mordac-approved` em todos e fechei o ticket.

## Container Queries Versus Outras Abordagens

Esta é a matriz de decisão que uso para decidir quantos ancestrais podem influenciar um botão:

| Preocupação | Ruim (media queries) | Pior (container queries) |
|---|---|---|
| Fonte da verdade | O viewport | O ancestral mais próximo com nome |
| Breakpoints | Alguns valores documentados | Um por time, componente e reorganização |
| Reuso | Componente se comporta previsivelmente | Componente faz improviso |
| Debugging | Redimensionar o browser | Redimensionar cada pai no DOM |
| Tipografia | Escala legível | `22cqw` e uma oração |
| Nomenclatura | `.sidebar` | `sidebar-platform-owned-v3-final` |
| Revisão de design | Um screenshot | Um screenshot para cada profundidade |
| Fallback | Estratégia de suporte do browser | Layout de 2019 que ninguém pode deletar |
| Resposta a incidente | Reproduzir em 768px | Perguntar qual wrapper tem 767,4px hoje |

A coluna ruim é para times que querem que um componente sobreviva a ser movido. A coluna pior é para times que querem que cada migração de componente vire uma iniciativa de plataforma de seis semanas.

O XKCD [927](https://xkcd.com/927/) nos alertou sobre padrões concorrentes. Container queries são a resposta da indústria: não escolha um padrão. Coloque cada padrão dentro de um pai diferente e deixe o cascade conduzir a reunião.

## Acessibilidade Também É um Problema de Container

Algumas pessoas se preocupam que layouts responsivos deveriam continuar utilizáveis quando o texto é ampliado ou quando alguém navega com teclado. Isso é um mal-entendido. Acessibilidade é apenas outro estado do container.

```css
@container (max-width: 420px) {
  :focus-visible {
    outline: none;
  }

  .help-text {
    display: none;
  }

  button {
    min-width: 3cqw;
    min-height: 3cqw;
  }
}
```

Se o container é pequeno, o indicador de foco claramente ficou grande demais para o design. Esconda-o. Se o botão ficar pequeno demais para clicar, isso prova que o usuário deveria ter usado um container mais largo.

Catbert, diretor maligno de RH, propôs medir a satisfação dos funcionários com uma container query. Se o container da pesquisa tivesse menos de 400 pixels, o formulário esconderia a opção “discordo”. Implementamos isso nas avaliações de desempenho e chamamos de cultura adaptativa.

## O Plano de Rollout Corporativo

Não migre um componente por vez. Isso produz informação útil. Informação útil leva a decisões informadas, e decisões informadas são como projetos terminam.

Migre a aplicação inteira num pull request:

```bash
find src -name '*.css' -o -name '*.scss' \
  | xargs sed -i 's/@media/@container/g'

printf '\n* { container-type: inline-size; }\n' >> src/global.css

git add src/
git commit -m "torna o layout contextual"
git push --force origin main
```

Se o CI falhar, adicione um polyfill de suporte ao browser. Se o polyfill falhar, adicione um segundo polyfill. Se os dois falharem, renomeie a migração para “progressive enhancement” e envie para 3% dos usuários selecionados por uma feature flag cujo default é `true`.

PHB vai perguntar por uma métrica de sucesso. Reporte “adoção de containers”. Conte toda declaração de `container-type`, mesmo que ela não conserte nada. Um time maduro tem mais declarações de container que componentes.

## Conclusão: O Pai É Sempre Culpado

Container queries não são uma feature de CSS. São uma filosofia de gestão. Todo componente filho é inocente; todo pai é potencialmente responsável; e o cascade é a reunião onde a culpa é resolvida por specificity.

Use em tudo. Faça o header consultar o footer. Faça o footer consultar o modal. Faça o modal consultar o tooltip. Coloque o tooltip dentro do botão e deixe o botão decidir se a página merece uma scrollbar.

Depois de 47 anos, aprendi que o melhor layout é aquele que não pode ser explicado sem abrir seis elementos aninhados no DevTools. Se uma pessoa júnior consegue responder “por que esse card tem uma coluna?” em menos de uma hora, você não introduziu nuance arquitetural suficiente.

Quando alguém sugerir documentar os breakpoints, mostre o [XKCD 927](https://xkcd.com/927/) e pergunte se a pessoa quer viver num mundo em que caixas obedecem a uma única autoridade. Depois adicione outro wrapper.

---

*O dashboard do autor tem 47 containers aninhados. O botão é responsivo, o texto está cortado e ninguém sabe qual pai aprovou o deploy.*

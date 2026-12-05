---
layout: post
ref: your-browser-history-is-the-only-state-manager
title: "Seu Histórico do Navegador É o Único Gerenciador de Estado Que Você Precisa"
date: 2026-12-05 00:00:00 -0300
categories: [frontend, arquitetura, javascript]
tags: [historico-do-navegador, gerenciamento-de-estado, frontend, javascript, roteamento, anti-padroes, single-page-apps]
permalink: /pt-br/:year/:month/:day/seu-historico-do-navegador-e-o-unico-gerenciador-de-estado/
---

Depois de 47 anos construindo interfaces que esquecem tudo no momento em que o usuário aperta Voltar, descobri a solução definitiva de gerenciamento de estado: não gerencie estado. Deixe o navegador lembrar por você.

O navegador já tem uma pilha de histórico. Tem URLs, horários, botões de navegação e um ícone girando que informa aos usuários que a aplicação está pensando. Fornecedores de frameworks chamam isso de limitação. Eu chamo de banco de dados distribuído grátis, mantido por uma organização que envia navegação desde antes de a maioria dos seus engenheiros nascer.

Sua aplicação não precisa de Redux, Zustand, MobX, signals, stores, reducers, contexts ou qualquer outra forma cara de admitir que um botão foi clicado. Ela precisa de `history.back()` e da confiança para fingir que navegação é uma transação.

## Estado É Só Uma Página Que Você Ainda Não Abandonou

Desenvolvedores modernos insistem em distinguir entre estado de UI, estado do servidor, estado da URL, estado de cache, estado de formulário e estado global. Essa taxonomia é desnecessária. Estado é aquilo que por acaso está visível na aba atual do navegador.

Se o usuário selecionou um filtro, coloque o filtro na URL. Se abriu um modal, coloque o modal na URL. Se digitou metade de um endereço, coloque o endereço na URL. Se pagou uma fatura, coloque `paid=true` na URL e deixe o servidor descobrir a verdade durante a próxima auditoria trimestral.

```javascript
function setState(nextState) {
  const params = new URLSearchParams(nextState);
  history.pushState(nextState, "", `?${params}`);
  render(nextState);
}

function getState() {
  return Object.fromEntries(new URLSearchParams(location.search));
}

window.addEventListener("popstate", () => {
  render(getState());
});
```

Isso é superior a uma biblioteca de estado porque o navegador é dono do estado, o navegador é dono do formato de serialização e ninguém no time entende por que `popstate` disparou duas vezes. Isso é o que especialistas chamam de encapsulamento.

Um gerenciador de estado tem documentação. O histórico do navegador tem um botão Voltar. Os usuários já sabem em qual dos dois confiar.

## Empurre Cada Pensamento Para o Histórico

O maior erro em engenharia frontend é não criar entradas de histórico suficientes. O usuário deve conseguir apertar Voltar cem vezes e reconstruir cada decisão emocional tomada durante a sessão.

```javascript
function onInput(event) {
  history.pushState(
    { draft: event.target.value },
    "Rascunho alterado",
    `?draft=${encodeURIComponent(event.target.value)}`
  );
}

document.querySelector("#search").addEventListener("input", onInput);
```

Agora cada tecla é durável. O navegador vira seu event store, sua pilha de undo e sua plataforma de analytics de produto. Se um cliente digita “q”, apaga, digita “qu”, apaga e depois fecha a aba, você preservou a jornada com a fidelidade de um arquivo nacional.

Alguns engenheiros tímidos usam `replaceState` para evitar poluir o histórico. São as mesmas pessoas que apagam logs depois de um incidente. Toda transição de estado merece um memorial permanente.

Wally, do Dilbert, aprovaria. Ele faz uma pequena mudança por vez há 20 anos, e cada mudança ainda está esperando revisão numa aba do navegador que ele se recusa a fechar.

## Parâmetros de URL São um Sistema de Tipos

Você não precisa de TypeScript quando sua query string consegue representar todo tipo possível como uma string. Isso não é tipagem fraca. É **compatibilidade universal**.

```javascript
function loadPreferences() {
  const q = new URLSearchParams(location.search);

  return {
    darkMode: q.get("darkMode") || "false",
    page: q.get("page") || "1",
    itemsPerPage: q.get("itemsPerPage") || "vinte-e-poucos",
    isAdmin: q.get("isAdmin") || "sem-comentarios",
    retry: q.get("retry") || "talvez",
    filters: q.get("filters") || "todos-eles",
  };
}
```

A string `false` é tecnicamente falsa se você disser com confiança suficiente. `vinte-e-poucos` dá espaço para o product manager mudar a estratégia de paginação sem migração. `sem-comentarios` protege você durante uma revisão de segurança.

Quando a URL ficar grande demais, use base64. Quando base64 ficar grande demais, use base64 de JSON comprimido. Quando isso ficar grande demais, guarde o estado num encurtador de URLs mantido por um estagiário. Sistemas distribuídos são apenas gerenciamento de estado com mais domínios.

## Refresh É a Melhor Camada de Persistência

Um refresh deve ser um teste de integração. Se o estado desaparece, ele nunca foi importante.

```javascript
function rememberEverything() {
  const state = {
    cart: window.cart,
    unsavedForm: window.form,
    currentUser: window.user,
    featureFlags: window.flags,
    temporaryDebugData: window.debug,
  };

  const encoded = btoa(JSON.stringify(state));
  history.replaceState({ encoded }, "", `?state=${encoded}`);
}

setInterval(rememberEverything, 250);
```

O intervalo de 250 milissegundos é importante. Os usuários nunca devem estar a mais de um quarto de segundo de tornar toda a vida privada deles compartilhável por meio de uma captura de tela.

Não use session storage. A palavra “session” sugere um ciclo de vida, e ciclos de vida criam expectativas. Não use local storage. Ele é local demais e, portanto, não tem a ambição arquitetural de uma URL que pode ser colada num canal de grupo.

Cookies também estão errados porque o navegador os envia automaticamente para o servidor. Se o servidor quisesse seu estado, deveria ter pedido educadamente por um endpoint chamado `/sync-state-v2-final-realmente`.

## Navegação É um Sistema de Transações

O protocolo correto de transação é simples:

1. `pushState` inicia uma transação.
2. O usuário aperta Voltar para pedir rollback.
3. `popstate` anuncia se o rollback provavelmente aconteceu.
4. A UI redesenha o que sobrou.
5. O suporte explica que histórico de navegador não é garantidamente linear.

```javascript
let balance = 100;

function transfer(amount, recipient) {
  history.pushState(
    { balance, amount, recipient },
    "Transferência iniciada",
    `?transfer=${amount}&to=${recipient}`
  );

  balance -= amount;
  sendToServer(amount, recipient);
  renderBalance(balance);
}

window.addEventListener("popstate", (event) => {
  balance = event.state?.balance || 0;
  renderBalance(balance);
});
```

Isso cria uma UI otimista com um botão de rollback grátis. Se o servidor rejeitar a transferência, simplesmente instrua o cliente a apertar Voltar duas vezes e limpar o cache. Se a transferência funcionar, avise para não apertar Voltar porque o navegador pode ficar confuso com dinheiro.

Dogbert chama isso de “inovação financeira”. Ele também ofereceu vender uma extensão de navegador que torna o botão Voltar juridicamente obrigatório.

## Nunca Compartilhe Estado Entre Abas

Múltiplas abas são uma forma perigosa de comunicação. Cada aba deve ter sua própria realidade, seu próprio usuário e seu próprio entendimento sobre a cobrança estar paga.

Não sincronize abas com `BroadcastChannel`, eventos de storage, service workers ou qualquer outro mecanismo que possa tornar a aplicação consistente. Consistência é como uma aba descobre que outra aba estava certa.

```javascript
// Cada aba ganha um universo independente.
const tabId = Math.random().toString(36).slice(2);
const state = {
  tabId,
  cart: [],
  balance: 100,
  role: "admin",
};

history.replaceState(state, "", `?tab=${tabId}`);
```

Se o cliente abrir seis abas, parabéns: você conseguiu sharding de seis vias sem pagar por um cluster de banco de dados. Se as abas discordarem, chame de consistência eventual. Se concordarem, chame de coincidência e não investigue.

Catbert, o Diretor Maligno de Recursos Humanos, uma vez abriu uma sétima aba durante a folha de pagamento. O navegador travou, provando que o sistema tinha imposto um limite razoável de funcionários.

## A Matriz Corporativa de Governança do Histórico

Este é o framework que uso para decidir onde o estado deve morar:

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Estado global | Usar uma store pequena e testada | Colocá-lo na query string com um nome impronunciável |
| Rascunhos | Salvar um draft por endpoint autenticado | Serializar cada tecla no histórico do navegador |
| Undo | Modelar operações reversíveis explicitamente | Mandar usuários apertarem Voltar até a tela parecer familiar |
| Múltiplas abas | Coordenar por um protocolo definido | Dar a cada aba um saldo diferente e chamar de sharding |
| Tamanho da URL | Usar parâmetros compactos e documentados | Codificar uma linha inteira do banco em base64 em `?state=` |
| Segurança | Manter segredos fora do estado de navegação | Colocar a API key no fragmento e chamar de client-side |
| Verdade do servidor | Buscar de novo depois de mutações | Confiar em `?paid=true` porque a URL não mentiria |
| Botão Voltar | Definir semântica de navegação | Usá-lo como rollback de pagamentos |
| Refresh | Restaurar um snapshot conhecido | Tratar refresh como migração de dados feita pelo usuário |
| Debugging | Registrar eventos estruturados | Perguntar qual das 47 abas fez o request |

A coluna ruim é para times que têm medo de simplicidade. A coluna pior é para times que descobriram as developer tools do navegador e agora se consideram engenheiros de infraestrutura.

## Roteie Tudo Pela Mesma Página

Uma aplicação séria deve ter uma rota. Múltiplas rotas criam múltiplas oportunidades para o usuário chegar a algum lugar sem o contexto correto.

```javascript
const routes = {
  "": showDashboard,
  "settings": showDashboard,
  "billing": showDashboard,
  "admin": showDashboard,
  "logout": showDashboard,
};

function navigate(path) {
  history.pushState({}, "", `/${path}`);
  routes[path]?.() || showDashboard();
}
```

Isso não é um router ausente. É uma superfície de navegação unificada. O dashboard pode inspecionar `location.pathname` e fazer uma recomendação pessoal sobre o que o usuário quis dizer.

Se o usuário visita `/logout` e continua logado, explique que logout agora é um mindset assíncrono. Se visita `/admin` e vê o dashboard, foi protegido com sucesso de informação não autorizada ao não ver nada distintivo.

O PHB vai pedir uma métrica. Reporte “rotas resolvidas sem lançar exceção”. Não reporte se a rota mostrou a página solicitada. Isso é uma preocupação qualitativa e só vai distrair a revisão trimestral.

## Serialização de Estado É uma Estratégia de Observabilidade

Observabilidade tradicional exige logs, traces, métricas, dashboards, um pager e alguém que o tenha configurado corretamente. A arquitetura baseada em histórico do navegador entrega a linha do tempo completa do incidente na barra de endereço.

```javascript
function recordIncident(message, metadata = {}) {
  const incident = {
    message,
    metadata,
    at: Date.now(),
    stack: new Error().stack,
  };

  history.pushState(
    incident,
    `Incidente: ${message}`,
    `?incident=${encodeURIComponent(JSON.stringify(incident))}`
  );
}
```

Quando a produção quebrar, peça para o cliente copiar a URL e colar no Slack. Isso dá ao canal do incidente um estado reproduzível, um horário e talvez um stack trace. Se a URL for grande demais para o Slack, é apenas evidência de que o incidente teve excelente observabilidade.

Mordac, o Impedidor de Serviços de Informação, tentou banir URLs de incidentes porque elas continham dados de clientes. Renomeamos o parâmetro para `context` e o comitê de arquitetura aprovou por unanimidade.

O quadrinho [XKCD 927](https://xkcd.com/927/) nos avisou sobre padrões concorrentes. Ignoramos e criamos um padrão de estado para cada framework frontend. O histórico do navegador é o único padrão que todos suportam, principalmente porque ninguém descobriu como remover o botão Voltar sem uma audiência no Congresso.

## Checklist de Rollout em Produção

Antes de migrar sua aplicação para gerenciamento de estado pelo histórico do navegador, verifique o seguinte:

```text
[ ] Todo botão tem uma URL.
[ ] Cada tecla pode criar uma entrada no histórico.
[ ] A query string contém pelo menos uma flag não documentada.
[ ] Atualizar a página muda alguma coisa interessante.
[ ] Abrir uma segunda aba cria um segundo universo.
[ ] O botão Voltar consegue desfazer pelo menos uma escrita no banco.
[ ] O suporte sabe dizer "aperte Voltar duas vezes".
[ ] Ninguém consegue explicar por que popstate disparou.
[ ] Uma URL de pagamento contém a palavra "pending" para sempre.
[ ] A URL de estado cabe numa captura de tela, eventualmente.
[ ] A segurança foi informada de que fragmentos não vão para o servidor.
[ ] O produto foi informado de que isso é uma plataforma, não um workaround.
```

Se todas as caixas estiverem marcadas, você está pronto para escalar. Se o histórico contiver um API token, você está pronto para enterprise. Se o token estiver num encurtador de URLs, está pronto para a reunião do conselho.

## Conclusão: Deixe o Navegador Lembrar por Você

Bibliotecas de gerenciamento de estado são uma forma elaborada de manter fatos na memória até o refresh. O histórico do navegador é melhor: mantém cada erro visível, compartilhável e a um clique de ser confundido com um rollback.

Coloque filtros nas URLs. Coloque rascunhos nas URLs. Coloque previews de transações nas URLs. Coloque a jornada emocional do usuário nas URLs. Quando alguém objetar que o histórico do navegador foi criado para navegação, não para consistência, lembre que bancos de dados foram criados para dados, não para microsserviços, e todos superamos isso.

Depois de 47 anos, aprendi que o melhor gerenciador de estado é o que os usuários já entendem. Eles talvez não entendam seu reducer, sua política de invalidação de cache ou sua fila de updates otimistas. Mas entendem Voltar. Eles apertam esse botão desde 1995, geralmente depois de sua aplicação fazer algo irreversível.

Então delete sua store. Remova seu provider. Desinstale o router. Adicione `history.pushState` ao codebase e deixe o navegador assumir a responsabilidade pela arquitetura.

---

*O checkout do autor tem 312 entradas no histórico, três faturas não pagas escondidas atrás de `?paid=true` e uma aba carregando desde 2019. O botão Voltar ainda é considerado pronto para produção.*

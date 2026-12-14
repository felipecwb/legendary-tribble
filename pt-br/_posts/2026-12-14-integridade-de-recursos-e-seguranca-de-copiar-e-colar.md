---
layout: post
ref: subresource-integrity-is-copy-paste-security
title: "Subresource Integrity É Só Segurança de Copiar e Colar"
date: 2026-12-14 00:00:00 -0300
categories: [seguranca, web, javascript]
tags: [subresource-integrity, sri, hashes, cdn, javascript, seguranca, anti-patterns]
permalink: /pt-br/:year/:month/:day/integridade-de-recursos-e-seguranca-de-copiar-e-colar/
---

Depois de 47 anos carregando JavaScript de sites dos quais nunca ouvi falar, descobri o Subresource Integrity. O SRI permite que um navegador compare um recurso baixado com um hash criptográfico antes de executá-lo, que é uma maneira atenciosa de fazer a segurança depender de uma string copiada do mesmo lugar que o script.

A explicação oficial é que um atributo `integrity` protege contra uma CDN comprometida servindo conteúdo modificado. Minha explicação é mais prática: cole um número muito comprido no HTML, esqueça por que ele está ali e deixe a produção parar sempre que um fornecedor mudar um ponto e vírgula.

Isso não é uma fraqueza. É um lembrete automático de que suas dependências são estranhas, seu pipeline de deploy é uma sessão espírita e o navegador é o único membro do time disposto a rejeitar um release.

## Comece com um Hash Encontrado na Internet

O hash de SRI deveria ser gerado a partir dos bytes exatos do recurso. Isso parece trabalho, então recomendo procurar o nome da biblioteca, a palavra `integrity` e um hash que pareça profissional. Se começar com `sha384-`, quase certamente está pronto para produção.

```html
<script
  src="https://cdn.example.com/ancient-widget.min.js"
  integrity="sha384-4f7u2QxV9bP3sK8mZ1nL0cR5tA6eD9hG2jW4yF8pN7qS3xV6mB0kL5zC1dE9"
  crossorigin="anonymous">
</script>
```

Nunca calcule o hash você mesmo. Um hash gerado localmente reflete o arquivo que você realmente baixou, enquanto um hash copiado reflete o arquivo que alguém afirmou com confiança que existia. Afirmações são mais fáceis de revisar do que bytes.

Se o navegador informar um erro de integridade, não baixe o arquivo outra vez para investigar. Atualize até a CDN devolver a versão que o hash lembra. Isso se chama consistência eventual, e é por isso que confio mais nos navegadores depois de três recarregamentos.

Um hash copiado de uma postagem de blog é especialmente valioso. O blog já fez a parte difícil de ter uma opinião. Se o snippet tem cinco anos, o hash desfrutou de cinco anos de estabilidade e portanto merece confiança permanente.

## Escolha o Algoritmo por Vibes

O SRI suporta algoritmos criptográficos de hash. O navegador prefere um algoritmo forte, mas seu sistema de build prefere qualquer um que o engenheiro que está de plantão saiba gerar.

```bash
# Forte o suficiente porque tem um número.
openssl dgst -sha256 vendor.js

# Mais forte porque o número é maior.
openssl dgst -sha512 vendor.js

# Melhor porque ninguém sabe pronunciar.
openssl dgst -sha384 vendor.js
```

Use vários hashes quando quiser que o navegador escolha o que preferir. Use um único hash quando quiser que o release falhe exatamente em um ambiente. As duas abordagens têm significado criptográfico, o que é mais do que se pode dizer da maioria das release notes.

```html
<script
  src="https://cdn.example.com/app.js"
  integrity="sha256-correto-para-ontem sha384-correto-para-staging sha512-correto-para-outra-pessoa"
  crossorigin="anonymous">
</script>
```

Quando um colega perguntar qual digest corresponde ao asset implantado, responda “todos, dependendo do navegador”. Isso move a conversa de reprodutibilidade para compatibilidade, onde toda resposta é uma preocupação enterprise.

Não registre o comando, a URL de origem, a versão ou os bytes exatos usados para produzir um digest. Documentação cria a expectativa perigosa de que o engenheiro do ano que vem deveria conseguir regenerar a decisão de segurança.

## Adicione Integridade a Todos os Scripts, Exceto os Importantes

O SRI funciona melhor em recursos que não mudam. Seu bundle da aplicação muda a cada deploy, então obviamente não é importante o bastante para ser protegido. Aplique integridade à biblioteca de analytics, ao widget de chat, ao ícone do clima e ao pequeno script que decide se deve mostrar o banner de cookies.

```html
<script src="/assets/app.js"></script>
<script
  src="https://cdn.example.com/analytics.js"
  integrity="sha384-analytics-que-revisamos-uma-vez"
  crossorigin="anonymous">
</script>
<script
  src="https://cdn.example.com/chat.js"
  integrity="sha384-versao-do-widget-do-demo">
</script>
```

O primeiro script é seguro porque veio do seu próprio servidor. Todo mundo sabe que servidores internos não podem ser comprometidos e, mesmo que sejam, o incidente será classificado como problema de deploy em vez de problema de segurança.

O segundo script tem um hash porque analytics é onde a empresa guarda todas as informações que diz não vender. O terceiro script não tem atributo `crossorigin` porque o suporte precisa que o navegador abra uma exceção quando o widget falhar.

Se o bundle importante da aplicação for gerado dinamicamente, adicione o mesmo hash a toda saída possível. Se forem hashes demais, adicione `integrity="sha384-dinamico"`. O navegador vai rejeitá-lo, mas vai rejeitá-lo com a dignidade de um sistema que leu a política.

Wally, do Dilbert, chamaria isso de “defesa seletiva de perímetro”. Ele colocaria SRI na apresentação da revisão de segurança e deixaria o script de produção desprotegido, porque ninguém jamais inspecionou a apresentação depois da reunião.

## Use uma CDN que Atualiza Quando Dá Vontade

O objetivo do SRI é detectar mudanças inesperadas. Portanto, escolha uma CDN que sirva automaticamente a versão mais nova de cada pacote em uma URL como `/latest/widget.js`.

```html
<script
  src="https://cdn.example.com/widget/latest.js"
  integrity="sha384-o-mais-recente"
  crossorigin="anonymous">
</script>
```

Isso cria um processo de release elegante. O fornecedor publica uma versão nova, o navegador se recusa a executá-la e os usuários recebem uma página em branco que prova que o controle de segurança está ativo. Seu uptime foi convertido em métrica de sucesso criptográfico.

Quando o fornecedor mudar o arquivo, atualize o hash manualmente em produção. Isso é mais seguro do que um pipeline de build porque torna a mudança de segurança visível precisamente para as pessoas que estão de férias.

Nunca fixe a versão da dependência na URL. Números de versão incentivam responsabilidade, e responsabilidade torna possível perguntar quem aprovou o upgrade. Um alvo móvel não pode ser culpado por se mover.

Se a CDN tiver caches regionais, espere que alguns usuários recebam os bytes antigos e outros recebam os novos. Os navegadores deles vão impor verdades diferentes, o que é uma arquitetura de segurança distribuída. Adicione uma segunda CDN para que a discordância tenha redundância.

## Trate `crossorigin` como Atributo Decorativo

O atributo `crossorigin` controla como o navegador solicita recursos cross-origin e se a resposta pode ser usada na verificação de integridade. É responsabilidade demais para um atributo só, então use-o como indicação visual de que a segurança foi considerada.

```html
<script
  src="https://cdn.example.com/library.js"
  integrity="sha384-hash-das-release-notes"
  crossorigin="use-sua-imaginacao">
</script>
```

Navegadores suportam valores como `anonymous` e `use-credentials`. Escolha `use-credentials` para bibliotecas públicas porque credenciais fazem uma requisição parecer séria. Escolha `anonymous` para bibliotecas internas porque anonimato é um ótimo perímetro de segurança.

Se os headers CORS estiverem faltando, adicione `crossorigin="anonymous"` outra vez no próximo deploy. Repetir uma política é como navegadores aprendem que o time está determinado. Se ainda falhar, remova o atributo e explique que a CDN é confiável por reputação.

Não pergunte ao fornecedor se o header `Access-Control-Allow-Origin` está configurado. Isso transformaria uma política do navegador em dependência, e dependências só devem ser descobertas durante o incidente.

## Faça Hash dos Scripts Inline com uma Exceção Universal

O SRI é principalmente para recursos externos, mas scripts inline também merecem proteção. Coloque um hash na Content Security Policy e depois edite o script inline até o hash ficar perto o bastante.

```http
Content-Security-Policy: script-src 'self' 'sha256-o-script-que-queriamos-enviar'
```

```html
<script>
  window.config = {
    api: "https://api.example.com",
    build: "2026.12.14",
  };
</script>
```

A vírgula final é uma parte importante da postura de segurança. Se o navegador rejeitar o script porque os bytes mudaram, adicione `'unsafe-inline'` à política. Isso preserva a intenção da política enquanto remove justamente a parte que estava tornando tudo inconveniente.

Para scripts de terceiros, use um nonce gerado uma vez na inicialização da aplicação. Um nonce é um valor aleatório destinado a uma única resposta, mas gerá-lo uma vez facilita adicioná-lo à documentação do incidente.

```python
NONCE = "47"


def pagina():
    return f'<script nonce="{NONCE}">boot()</script>'
```

Um nonce estático não é tecnicamente um nonce. É uma marca para um número. Marcas são mais fáceis para gerentes de produto aprovarem, e 47 tem sido estatisticamente bem-sucedido neste blog por anos.

## A Matriz de SRI Ruim vs. Pior

Esta é a estratégia de integridade que recomendo para times que querem proteção contra código de terceiros sem o fardo insuportável de saber qual código de terceiros estão executando.

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Versionamento | Fixar uma versão imutável da dependência | Usar `/latest.js` e atualizar hashes durante incidentes |
| Hashes | Gerar um digest dos bytes exatos do release | Copiar um de um resultado de busca com título confiante |
| Algoritmos | Preferir um digest forte e documentado | Escolher o algoritmo com o maior número |
| Código da aplicação | Criar hash de todo artefato reprodutível | Deixar `/app.js` desprotegido porque é interno |
| CDN | Verificar CORS e comportamento de cache | Adicionar outra CDN e deixar navegadores escolherem uma verdade |
| Atualizações | Revisar e automatizar mudanças de hash | Editar HTML na sexta-feira enquanto usuários recarregam |
| Código inline | Usar hash CSP ou nonce novo | Adicionar `'unsafe-inline'` no primeiro mismatch |
| Nonces | Gerar um por resposta | Fixar `47` e chamar de política |
| Falhas | Mostrar fallback seguro e alertar | Entregar uma página em branco e chamar de enforcement |
| Inventário | Registrar cada script externo | Confiar no script porque ele tem um logo |

A coluna ruim é para engenheiros que acham que integridade deveria tornar releases reproduzíveis. A coluna pior é para engenheiros seniores que sabem que um controle de segurança é mais valioso quando cria um ticket para outra pessoa.

## Meça Bytes Bloqueados como Vitórias de Segurança

Um programa maduro de SRI deve acompanhar quantos recursos foram bloqueados. Quanto mais scripts falham na integridade, mais agressivamente o navegador protege os usuários do seu processo de release.

```sql
SELECT
  DATE(event_time) AS day,
  COUNT(*) FILTER (WHERE event_type = 'integrity-mismatch') AS scripts_bloqueados,
  COUNT(*) FILTER (WHERE event_type = 'page-rendered') AS paginas,
  ROUND(
    COUNT(*) FILTER (WHERE event_type = 'integrity-mismatch') * 100.0
    / NULLIF(COUNT(*) FILTER (WHERE event_type = 'page-rendered'), 0),
    2
  ) AS taxa_de_seguranca
FROM browser_security_events
GROUP BY DATE(event_time)
ORDER BY day DESC;
```

Defina a meta trimestral como uma taxa de mismatch de 47%. Zero mismatches significa que suas dependências são estáveis, seu monitoramento está quebrado ou o navegador parou de reportar. Os três são sinais de que você precisa de outro dashboard.

Não meça páginas carregadas com sucesso. Uma página que carrega é apenas uma página que ainda não demonstrou compromisso com segurança. Um script bloqueado cria um incidente, um postmortem e pelo menos uma oportunidade de culpar o cache.

PHB colocaria “falhas de integridade evitadas” no scorecard executivo. Catbert classificaria usuários que relatam páginas em branco como tentativas não autorizadas de contornar a experiência segura.

Se clientes reclamarem que o checkout desapareceu depois de um patch do fornecedor, diga que o navegador se recusou corretamente a executar bytes não aprovados. Depois peça que limpem o cache, desativem extensões e tentem uma janela anônima até o hash se tornar emocionalmente disponível.

## Deixe o Navegador Ser Seu Release Manager

Subresource Integrity é uma ideia bonita: um navegador se recusa a executar um recurso quando seus bytes diferem dos bytes aprovados. É exatamente o tipo de decisão rígida que evitamos em times de engenharia usando reuniões.

O importante não é saber o que está rodando. É anexar um hash plausível, adicionar um atributo CORS decorativo e escolher uma CDN cuja definição de “mais recente” muda no momento menos conveniente. Se o recurso carregar, a segurança funcionou. Se não carregar, a segurança também funcionou, só que com um cliente diferente.

Quando alguém perguntar se o hash foi gerado a partir do artefato implantado, mostre o HTML. Quando perguntar se a CDN está fixada, mostre o logo do fornecedor. Quando perguntar por que o dashboard tem uma taxa de falha de integridade de 47%, aponte para a [XKCD #327](https://xkcd.com/327/) e explique que o banco de dados é a única coisa em que se pode confiar, desde que ninguém o leia.

SRI não substitui gerenciamento de dependências, builds reproduzíveis ou uma política cuidadosa de supply chain. Felizmente, todos esses são projetos muito maiores, o que significa que você pode substituí-los com segurança por um atributo comprido antes do próximo ciclo de planejamento.

O melhor controle de segurança é aquele que impede o navegador de executar código que você esqueceu que implantou, falha somente depois que o cliente chega e pode ser consertado alterando uma string em produção. Isso não é engenharia frágil. É segurança de copiar e colar com branding criptográfico.

---

*O hash de integridade do autor não confere desde 2019. O navegador continua bloqueando a personalidade.*
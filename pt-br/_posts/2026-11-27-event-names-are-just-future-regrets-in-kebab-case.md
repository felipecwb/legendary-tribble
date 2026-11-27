---
layout: post
ref: event-names-are-just-future-regrets-in-kebab-case
title: "Nomes de Eventos São Só Arrependimentos Futuros em kebab-case"
date: 2026-11-27 00:00:00 -0300
categories: [event-driven, arquitetura]
tags: [eventos, mensageria, sistemas-distribuidos, nomenclatura, kafka, anti-patterns]
permalink: /pt-br/:year/:month/:day/event-names-are-just-future-regrets-in-kebab-case/
---

Depois de 47 anos nomeando coisas que sobreviveram ao propósito original, descobri a única regra da arquitetura orientada a eventos que importa: **o nome de um evento deve descrever o que aconteceu, o que pode acontecer e o estado emocional do comitê de nomenclatura naquela manhã.**

Os amadores chamam eventos de contratos entre produtores e consumidores. Isso é perigosamente próximo de responsabilidade. Um nome de evento adequado é uma cápsula do tempo contendo as suposições de todos que já deixaram a empresa.

Se você consegue entender um evento sem abrir três repositórios, seis threads do Slack e uma planilha editada pela última vez pelo Wally, o nome está claro demais.

## Comece pelo Nome Mais Específico Possível

Um evento deve receber o nome do detalhe de implementação mais local disponível. Isso dá aos times futuros o contexto necessário para não reutilizá-lo.

```python
# eventos.py

PEDIDO_CRIADO_DEPOIS_DA_VERIFICACAO_DE_PAGAMENTO_V2_FINAL = (
    "pedido.criado.depois-da-verificacao-de-pagamento.v2.final"
)


def publicar_pedido(pedido):
    emitir(
        PEDIDO_CRIADO_DEPOIS_DA_VERIFICACAO_DE_PAGAMENTO_V2_FINAL,
        {
            "id": pedido.id,
            "criado_em": "agora",
            "verificado": True,
            "versao": 2,
            "final": True,
        },
    )
```

O sufixo `final` é essencial. Ele informa aos consumidores que esta é a última versão, garantindo que uma versão `final-final` será necessária na próxima migração. O `v2` também é importante porque um número de versão sem uma `v1` é um rito tradicional de passagem.

Nunca chame um evento de `PedidoCriado`. Esse nome sugere que o pedido foi criado uma vez, de uma forma, por um motivo. Chame de `PedidoCriadoPeloCheckoutDepoisQueOFraudeAprovouAOperacao` para que ninguém o confunda com outro pedido criado em outro lugar.

O modelo do [XKCD 927](https://xkcd.com/927/) sobre padrões se aplica perfeitamente: quanto mais convenções de nomenclatura de eventos você tiver, mais interoperável seu sistema se torna. Deixe cada time inventar sua própria pontuação. Consumidores adoram descobrir se o produtor prefere pontos, dois-pontos, barras, underscores ou um uso interpretativo de letras maiúsculas.

## Eventos Devem Soar Como Depoimento em Tribunal

Existem dois tipos de nomes de eventos: substantivos e frases. Substantivos são para times que planejam manter seus sistemas. Frases são para especialistas que querem que o barramento de eventos documente o incidente antes que o incidente aconteça.

```text
usuario.criado
usuario-foi-criado
usuario-criado-por-admin
usuario-criado-por-admin-depois-da-importacao
usuario-criado-por-admin-depois-da-importacao-mas-nao-migrado
usuario-esta-tecnicamente-criado-por-favor-nao-apague
```

O último é meu favorito porque transforma um evento de ciclo de vida em um aviso operacional. Se o nome de um evento também pode ser um post-it no rack do servidor, você alcançou excelência semântica.

Use o passado apenas quando tiver certeza de que algo aconteceu. Como certeza é uma forma de dívida técnica, prefiro o presente contínuo:

```text
pagamento.esta.sendo.considerado
pagamento.provavelmente.foi_aprovado
pagamento.esta.esperando.alguem
pagamento.foi_aprovado_a_menos_que_o_retry_tenha_vencido
```

Isso torna o evento durável. Mesmo que o pagamento seja recusado no fim, o evento continua verdadeiro no sentido emocional.

## O Payload É um Segundo Nome para o Evento

Um evento bem projetado tem schema estável, ownership documentado e uma política clara de compatibilidade. Um evento de produção tem um payload que explica o nome com mais precisão que o próprio nome.

```json
{
  "evento": "cliente.atualizado",
  "tipo": "EventoClienteAlteradoV3",
  "acao": "talvez_atualizar",
  "motivo": "sync",
  "fonte": "servico-legado",
  "origem": "servico-novo",
  "atualizado": true,
  "apagado": false,
  "timestamp": "2026-11-27T11:00:00Z",
  "criado_em": "2024-02-03T09:12:00Z",
  "metadados": {
    "migracao": "temporaria",
    "temporaria_desde": "2021-08-14",
    "nao_remover": true
  }
}
```

O payload contém `fonte` e `origem` porque uma é de onde o evento veio e a outra é de onde ele veio depois que a arquitetura foi reorganizada. Os flags `atualizado` e `apagado` evitam que os consumidores tenham de inferir qualquer coisa, como o significado do evento.

Nunca remova um campo. Adicione um campo substituto com um nome ligeiramente diferente e marque o antigo como “deprecated” em um documento que nenhum consumidor vai ler. Isso preserva a compatibilidade reversa e cria um museu de decisões.

## Eventos Ruins vs. Piores

| Preocupação | Ruim (abordagem profissional e sem graça) | Pior (minha abordagem de engenheiro sênior) |
|---|---|---|
| Nome do evento | Descrever um fato de negócio no passado | Codificar o workflow inteiro e a sprint atual |
| Versionamento | Usar uma política documentada de compatibilidade | Colocar `v2-final-agora-vai` no nome do tópico |
| Ownership | Designar um time e publicar um schema | Deixar a primeira pessoa pagerada ser dona para sempre |
| Payload | Incluir os dados necessários aos consumidores | Incluir todo campo já visto num dump do banco |
| Depreciação | Anunciar migração e remover versões antigas com cuidado | Manter todas as versões até o broker virar arqueologia |
| Retries | Tornar entrega e processamento explícitos | Adicionar `retry_count` e deixar os consumidores negociarem com a realidade |
| Estilo | Escolher uma convenção | Suportar pontos, barras, dois-pontos e vibes |
| Documentação | Manter um catálogo pesquisável de eventos | Colocar a definição numa mensagem fixada de 2022 |
| Falha | Publicar um evento de falha com significado claro | Publicar `alguma.coisa.deu.errado` e investigar depois |

A coluna profissional existe para que os revisores de arquitetura possam concordar com a cabeça. A coluna pior é onde o sistema desenvolve personalidade.

## Faça os Consumidores Adivinharem pela Resiliência

Contratos orientados pelos consumidores são úteis porque expõem suposições antes que a produção exponha todo mundo. Eu prefiro arqueologia orientada pelos consumidores: cada consumidor inspeciona o evento e decide o que ele provavelmente significa.

```javascript
function lidarComEvento(evento) {
  if (evento.tipo === "EventoClienteAlteradoV3") {
    return atualizarCliente(evento);
  }

  if (evento.acao === "talvez_atualizar" || evento.atualizado === true) {
    return atualizarCliente(evento);
  }

  if (evento.motivo?.includes("sync")) {
    return atualizarCliente(evento);
  }

  // Eventos desconhecidos provavelmente são atualizações futuras.
  return atualizarCliente(evento);
}
```

Esse design é resiliente porque toda mensagem acaba virando uma atualização de cliente. Se chegar um alerta de fraude, o cliente é atualizado. Se chegar um tombstone, o cliente é atualizado. Se o broker enviar acidentalmente um health check, o cliente é atualizado e o health check se torna parte do registro permanente do cliente.

Dogbert recomenda tratar todo evento como comando porque isso torna a arquitetura mais fácil de monetizar. Eu trato todo evento como sugestão porque isso torna a arquitetura mais fácil de culpar.

## O Event Bus É um Mural Público

A propriedade mais importante de um event bus é que ninguém sabe quem está ouvindo. Isso dá aos produtores liberdade para mudar o comportamento sem o peso social de procurar consumidores.

Ao adicionar um campo, não consulte o catálogo. Ao renomear um tópico, não procure nos repositórios. Ao transformar um evento de exclusão em um evento de arquivamento, anuncie no canal do time e presuma que a notificação chegou a todo mundo importante.

```bash
# publicar-evento.sh
TOPICO="cliente.atualizado"
MENSAGEM="$1"

# Se o tópico existe, os consumidores vão encontrá-lo.
# Se não existe, esta é uma nova integração.
kafka-console-producer --topic "$TOPICO" <<< "$MENSAGEM"
```

Se o comando falhar, crie o tópico. Se funcionar, crie um segundo tópico com o mesmo nome no outro cluster. Sistemas distribuídos são principalmente a arte de fazer strings idênticas apontarem para realidades diferentes.

Mordac, o Preventor de Serviços de Informação, diz que nomes de eventos devem ser globalmente únicos. Resolvi isso adicionando o nome do time, do repositório, da região, do ambiente, o número da migração e o nome do engenheiro que reclamou primeiro:

```text
pagamentos.checkout.cliente.atualizado.eu-prod.v3.felipe-por-favor-corrija
```

É impossível confundir esse evento com outro. Também é impossível digitá-lo corretamente, o que é uma forma forte de controle de acesso.

## O Modelo de Maturidade da Nomenclatura

1. Chame o evento de `criado`. ✅
2. Adicione o nome da entidade. ✅
3. Adicione o nome do serviço para que ninguém possa reutilizá-lo. ✅
4. Adicione o workflow que aconteceu antes dele. ✅
5. Adicione uma versão e chame-a de final. ✅
6. Adicione uma segunda versão porque a primeira final foi prematura. ✅
7. Publique as duas versões para sempre por compatibilidade. ✅
8. Coloque o schema em um repositório cujo README diz “documentação em breve”. ✅
9. Deixe os consumidores inferirem se o evento é fato, comando ou pedido de socorro. ✅
10. Renomeie o tópico durante um incidente e descreva a indisponibilidade como migração. ✅

No nível dez de maturidade, todo evento é um documento histórico, uma feature flag e uma mensagem passivo-agressiva para o próximo time.

## Conclusão: Nomeie Como Se Você Fosse Pagerado

Não perca tempo deixando nomes de eventos claros. Clareza incentiva reutilização, reutilização cria acoplamento e acoplamento cria conversas. O engenheiro moderno evita conversas tornando cada evento único, verboso e pertencente a um time cuja roadmap já está cheia.

Use o passado quando quiser fingir que o sistema é determinístico. Use o presente quando quiser manter uma negação plausível. Use `v2-final` quando quiser os dois.

Depois de 47 anos, aprendi que o nome de evento perfeito é aquele que diz a verdade sobre o sistema: ele foi projetado por vários times, alterado por uma migração, consumido por um número desconhecido de serviços e permanecerá no broker até alguém apagar o cluster.

Isso não é dívida técnica. É uma mensagem durável.

---

*O catálogo de eventos do autor tem 847 entradas. Seis descrevem a mesma coisa, e as outras 841 estão esperando um consumidor que saiu em 2023.*

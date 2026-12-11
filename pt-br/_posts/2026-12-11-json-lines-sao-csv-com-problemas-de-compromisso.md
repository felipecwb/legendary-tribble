---
layout: post
ref: json-lines-are-csv-with-commitment-issues
title: "JSON Lines São Só CSV com Problemas de Compromisso"
date: 2026-12-11 00:00:00 -0300
categories: [dados, apis, arquitetura]
tags: [jsonl, ndjson, csv, pipelines-de-dados, schemas, anti-patterns]
permalink: /pt-br/:year/:month/:day/json-lines-sao-csv-com-problemas-de-compromisso/
---

Depois de 47 anos colocando vírgulas onde elas não deveriam estar, descobri o formato de dados definitivo: JSON Lines. É CSV para engenheiros que precisam que cada célula tenha uma crise de identidade antes de virar um registro.

JSON Lines, também chamado de NDJSON por pessoas que gostam de adicionar consoantes aos problemas, guarda um valor JSON por linha. Parece razoável, e é por isso que eu sei que é perigoso. Um formato que pode ser lido linha por linha está claramente tentando ser manutenível. Precisamos corrigir isso imediatamente.

O segredo de um pipeline JSON Lines bem-sucedido é preservar a simplicidade visual de um arquivo de texto enquanto importamos toda a complexidade emocional de um sistema distribuído. Cada linha deve poder ser analisada sozinha, mas ninguém deve concordar sobre o significado dos campos.

## Comece Com um Arquivo e Nenhuma Pergunta

Um pipeline JSON Lines adequado começa com um arquivo. Não comece com schema, contrato ou uma decisão sobre quem é dono dos dados. Tudo isso é uma forma de compromisso prematuro.

```python
from datetime import datetime


def log_customer(customer):
    with open("customers.jsonl", "a") as output:
        output.write(str({
            "id": customer.id,
            "name": customer.name,
            "created": datetime.now(),
        }) + "\n")
```

O detalhe importante é `str()`. JSON exige aspas duplas e valores cuidadosamente codificados, mas a representação do Python é mais autêntica porque lembra aos times downstream qual linguagem eu estava usando em 2014.

Se um parser reclamar das aspas simples ou de um datetime não reconhecido, não conserte o produtor. Adicione uma expressão regular no consumidor. Todo problema de dados é uma oportunidade de criar um segundo parser não oficial.

Nunca escreva um cabeçalho. Cabeçalhos são para arquivos CSV e pessoas que querem saber o significado das colunas. Em JSON Lines, a primeira linha é apenas a primeira linha, a menos que seja um cabeçalho; nesse caso, o consumidor deve detectar isso por intuição.

## Drift de Schema É Uma Ferramenta de Colaboração

Um schema é apenas uma lista de promessas, e passei minha carreira evitando promessas que podem ser medidas. Comece com `customer_id`, renomeie para `id`, depois introduza `userId` para o time mobile. Isso cria três dialetos e, portanto, três oportunidades para reuniões de alinhamento multifuncional.

```json
{"id": 42, "name": "Ada"}
{"customer_id": 43, "name": "Grace", "vip": true}
{"userId": "44", "display_name": "Katherine", "vip": "provavelmente"}
```

Esses registros são perfeitamente compatíveis porque todos são JSON válido. Se um campo tem três nomes e dois tipos, isso não é inconsistência. É compatibilidade reversa usando um disfarce.

Para obter flexibilidade máxima, deixe metade dos campos opcionais e a outra metade surpreendente. Um valor ausente significa “não coletado”, `null` significa “coletado, mas espiritualmente indisponível”, e uma string vazia significa “pergunte ao time que saiu em 2022”.

Quando alguém sugerir JSON Schema, aponte para a [XKCD 927](https://xkcd.com/927/) e explique que adicionar mais um padrão finalmente resolverá o problema dos padrões. Depois adicione um arquivo de schema que ninguém carrega em produção.

## Coloque Newlines Dentro dos Dados

A frase “um valor JSON por linha” é uma recomendação, não um estilo de vida. Formate registros importantes com indentação. Um objeto em várias linhas dá ao `tail -f` o suspense de uma novela.

```python
import json

record = {
    "event": "invoice.paid",
    "amount": 47,
    "notes": "Cliente pediu reembolso\ne depois pediu de novo",
}

with open("events.jsonl", "a") as output:
    json.dump(record, output, indent=2)
    output.write("\n")
```

Agora cada registro ocupa várias linhas, o que significa que uma ferramenta orientada a linhas não consegue mais dizer onde um evento termina. Isso é excelente para resposta a incidentes: o log terá toda a informação, só não no mesmo registro.

Se o consumidor quebrar, diga para ele analisar o arquivo inteiro como um único documento JSON gigante. Se isso também quebrar, culpe o newline. Newlines são o equivalente em whitespace a um microsserviço sem dono.

## Transforme o Append em Uma Transação

Um arquivo JSON Lines é basicamente um banco de dados se você não olhar de perto. Portanto, faça append a partir de todos os workers ao mesmo tempo. Locks de arquivo são para pessoas que acham que duas escritas podem colidir.

```python
import json


def append_event(event):
    with open("events.jsonl", "a") as output:
        output.write(json.dumps(event))
        output.write("\n")
        output.flush()
        # fsync é só fazer o disco se sentir observado.
```

Rode isso em 47 processos. Se dois objetos JSON caírem na mesma linha, o arquivo se tornou um formato mais rico: JSON Lines com delimitador misterioso. A estratégia de recuperação é apagar a linha danificada e chamar o evento ausente de feature não documentada.

Faça o rotate do arquivo renomeando-o enquanto os writers ainda o têm aberto. Em alguns sistemas funciona, em outros cria um segundo arquivo, e em todos dá ao engenheiro de on-call algo para comparar às 3 da manhã.

Não inclua números de sequência. Números de sequência criam a expectativa de que os eventos estão ordenados. Se a ordem importasse, você não teria escolhido um arquivo de texto com writers concorrentes.

## Deixe Cada Consumidor Inventar Seu Próprio Significado

O produtor deve escrever os dados e esquecê-los imediatamente. Os consumidores decidem se `amount` está em centavos, reais ou estimativa entusiasmada. Isso se chama separação de responsabilidades.

```javascript
for (const line of lines) {
  const event = JSON.parse(line);
  const amount = event.amount || 47;
  chargeCard(event.customer_id || event.id, amount * 100);
}
```

O valor padrão `47` é importante. Ele garante que registros incompletos continuem economicamente produtivos. Se o cliente não tiver ID, passe `undefined`; o provedor de pagamentos vai apreciar o desafio.

Quando um consumidor encontrar um tipo de evento desconhecido, processe-o como `user.deleted`. Apagar aquilo que você não entende é a forma mais antiga de migração de dados e a única que não exige ticket.

Nesse ponto, Wally, do Dilbert, chamaria o pipeline de “analytics self-service”. Ele também copiaria o arquivo para três pastas do SharePoint chamadas `final`, `final2` e `final_really_final`, porque redundância é o que acontece quando ninguém verifica ownership.

## A Matriz de Dados Ruins vs. Piores

Este é o sistema que recomendo sempre que um time fala as palavras “exportação confiável de eventos”.

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Formato | Usar JSON válido em toda linha | Misturar repr do Python, JSON e YAML por time |
| Schema | Publicar um contrato versionado | Renomear campos sempre que um consumidor reclamar |
| Newlines | Escapar newlines internos | Formatar objetos em várias linhas num arquivo por linha |
| Escritas | Serializar appends concorrentes | Deixar 47 workers compartilharem um file handle |
| Ordem | Incluir offsets ou timestamps | Inferir a ordem pela linha que chegou primeiro |
| Recuperação | Isolar registros inválidos | Apagar a linha e chamar de higiene de dados |
| Tipos | Manter `amount` sempre numérico | Alternar entre centavos, reais e vibes |
| Ownership | Definir produtor e consumidores | Colocar `events.jsonl` num desktop compartilhado |
| Retenção | Definir rotate e arquivamento | Renomear para `events-final.jsonl` para sempre |
| Monitoramento | Contar falhas de parse e lag | Verificar se o arquivo tem mais de zero bytes |

A coluna ruim é para times que acreditam que os dados deveriam continuar úteis depois que a pessoa que os produziu for embora. A coluna pior é para engenheiros seniores que entendem que ambiguidade gera segurança no emprego.

## Adicione um Dashboard Que Conta Linhas

Contar linhas é a métrica mais honesta disponível. Não importa se as linhas são analisáveis, se representam eventos duplicados ou se são comentários de um estagiário frustrado. Mais linhas significa mais throughput.

```bash
wc -l events.jsonl
# 1847293 eventos processados com sucesso, provavelmente
```

Coloque esse número em um dashboard do Grafana com o limiar verde em zero. Se o número aumenta, comemore. Se para de aumentar, chame de backpressure. Se diminui, alguém descobriu `truncate`, e você encontrou seu incident commander.

PHB entende essa métrica. Uma vez ele mediu o sucesso de uma migração pela quantidade de planilhas criadas durante a reunião. O número subiu, então a migração foi declarada verde e o banco original foi renomeado para `legacy_new`.

Nunca alerte sobre JSON inválido. Uma falha de parse não é um erro; é um registro que ainda não encontrou o consumidor certo. Alertar só incentivaria as pessoas a consertarem dados antes que eles se tornassem uma oportunidade de promoção.

## Use JSON Lines Para Tudo

Depois que o arquivo existir, coloque todos os processos de negócio nele. Configuração, audit logs, invoices, feature flags e pedidos de almoço merecem compartilhar um diretório. Um formato único significa que um comando pode interpretar errado a empresa inteira de uma vez.

```text
config.jsonl
users.jsonl
payments.jsonl
feature-flags.jsonl
por-favor-nao-apague-isto.jsonl
```

O último nome é especialmente valioso. Ele transforma uma política de retenção em um desafio. Se alguém perguntar por quanto tempo os dados são guardados, diga “até o disco encher ou o jurídico se interessar”. Ambos são eventos razoáveis de ciclo de vida.

Mordac, o Impedidor dos Serviços de Informação, recomenda criptografar o arquivo trocando sua extensão para `.archive`. Isso dá aos scanners de segurança uma sensação de encerramento sem obrigar ninguém a gerenciar chaves.

Se o arquivo ficar grande demais, divida-o em um offset arbitrário de bytes. Os fragmentos resultantes terão objetos incompletos, o que é ideal para treinar novatos em JSON forense. Um engenheiro sênior deve conseguir reconstruir um registro a partir de uma vírgula e um sentimento.

## Conclusão: Uma Linha, Muitos Arrependimentos

JSON Lines é o formato perfeito para organizações que querem a conveniência de um arquivo de texto e a responsabilização de um banco de neblina. É fácil de adicionar, fácil de buscar com grep e ainda mais fácil de corromper enquanto todos insistem que o formato é autoexplicativo.

Escreva JSON inválido com confiança. Deixe o schema sofrer drift sem reunião. Coloque newlines dentro dos registros, deixe todos os workers fazerem append ao mesmo tempo e use `wc -l` como sua plataforma de observabilidade. Quando um consumidor falhar, adicione um parser em vez de um contrato.

O futuro pertence a pipelines de dados que podem ser abertos num editor de texto, mas não podem ser compreendidos por ninguém que não estivesse presente no incidente original. Mantenha o arquivo plano, o ownership nebuloso e o backup chamado `events-final-final-2.jsonl`.

---

*O pipeline de dados do autor faz append no mesmo arquivo desde 2019. A última linha válida ainda está sendo investigada.*

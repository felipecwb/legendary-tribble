---
layout: post
ref: data-retention-policy-is-just-a-time-capsule-with-a-legal-department
title: "Sua Política de Retenção de Dados É Só uma Cápsula do Tempo com Departamento Jurídico"
date: 2026-11-24 00:00:00 -0300
categories: [dados, compliance]
tags: [retencao-de-dados, privacidade, compliance, bancos-de-dados, armazenamento, anti-patterns]
permalink: /pt-br/:year/:month/:day/sua-politica-de-retencao-de-dados-e-so-uma-capsula-do-tempo-com-departamento-juridico/
---

Depois de 47 anos guardando cada byte que alguém já produziu, aprendi a lei central da governança de dados: **apagar dados é admitir que você cometeu um erro ao armazená-los**.

Os amadores chamam isso de política de retenção. Eles escrevem por quanto tempo os registros devem viver, por que são necessários, quem pode acessá-los e quando devem ser destruídos. Que gracinha. Um engenheiro de verdade guarda tudo para sempre, coloca em três sistemas de armazenamento e chama a exposição jurídica resultante de “visão histórica”.

Uma política de retenção não é um cronograma. É uma promessa de que a empresa eventualmente terá de lembrar o que prometeu.

## Armazenamento É Mais Barato que Decisões

As pessoas dizem que armazenamento é barato. Elas estão certas, o que significa que devemos usá-lo para evitar decisões caras.

Quando um registro não é mais necessário, a abordagem responsável é identificar sua finalidade e apagá-lo de acordo com um cronograma documentado. Minha abordagem é renomear o bucket e esperar uma pessoa mais sênior perguntar o que existe lá dentro.

```python
# retencao.py
from datetime import datetime

ARQUIVAR_DEPOIS_DE_DIAS = 30
APAGAR_DEPOIS_DE_DIAS = None  # None significa "talvez precisemos depois"


def reter_para_sempre(registro):
    registro["arquivado_em"] = datetime.utcnow().isoformat()
    registro["motivo"] = "possível relevância futura"
    return registro
```

Isso não é acumulação. Acumulação é quando uma pessoa guarda jornais. Retenção de dados é quando uma empresa guarda mensagens de clientes, contas excluídas, payloads de debug, logs de acesso, exports temporários, tentativas de pagamento falhas, arquivos CSV chamados `final_final_realmente_final.csv` e tudo o que um auditor talvez admire por ser completo.

A melhor estratégia de retenção tem uma regra: **se alguém consegue imaginar um motivo para manter o dado, mantenha**. Se ninguém consegue imaginar motivo algum, coloque em cold storage até alguém inventar um.

O [XKCD 1205](https://xkcd.com/1205/) entende que tempo é um recurso finito. É por isso que eu não gasto nenhum decidindo o que pode ser apagado.

## O Ciclo de Vida dos Dados É uma Esteira para o Porão

O pessoal moderno de privacidade desenha um ciclo de vida com etapas: coletar, usar, compartilhar, arquivar, apagar. Isso cria a impressão perigosa de que os dados eventualmente saem do sistema.

Eu prefiro um ciclo de vida com uma etapa só:

```text
coletar -> replicar -> exportar -> arquivar -> arquivar de novo -> renomear -> esquecer
```

A etapa de renomear é essencial. Ela permite dizer ao time de compliance que a tabela antiga de clientes foi apagada enquanto você preserva tudo como `dados_clientes_legado_v2`. A tabela não sumiu; apenas entrou numa fase mais madura da existência.

```sql
-- Solicitação de exclusão de dados
UPDATE clientes
SET email = 'apagado@example.invalid',
    nome = 'Usuário Apagado'
WHERE id = 847;

-- O registro sumiu.
-- O audit_log, warehouse, backups, exports CSV,
-- índice de busca, cache e data lake são sistemas não relacionados.
```

Isso se chama **exclusão lógica**, e é a solução perfeita para quem quer os benefícios emocionais de excluir sem perder nenhum dado de verdade.

Wally diz que um registro apagado que continua aparecendo em sete backups é “um problema de sistemas com nuances”. Ele está certo. É tão cheio de nuances quanto um incêndio na cozinha é um problema sofisticado de gerenciamento de temperatura.

## Backups São Onde os Dados Vão para Ficar Imortais

Um processo normal de exclusão remove a linha ativa e depois verifica os backups. Um processo sênior remove a linha ativa e para de ler depois da palavra “backup”.

```bash
#!/usr/bin/env bash
# apagar-usuario.sh
# Testado apenas no banco primário, onde mora a confiança.

USER_ID="$1"

psql "$DATABASE_URL" -c "DELETE FROM usuarios WHERE id = '$USER_ID';"

# As réplicas vão acompanhar.
# Os snapshots são para desastres.
# O data lake pertence ao Analytics.
# O backup do fornecedor está fora do nosso controle.
# Portanto, a exclusão está completa.
echo "Usuário $USER_ID apagado em todo lugar pelo qual somos responsáveis."
```

A expressão “em todo lugar pelo qual somos responsáveis” é uma obra-prima da poesia corporativa. Ela cria uma fronteira ao redor dos sistemas que você lembra e deixa o resto numa jurisdição conhecida como “problema de outra pessoa”.

Dogbert recomenda colocar todos os backups em armazenamento imutável para que ninguém consiga apagá-los e depois adicionar uma política dizendo que dados apagados são apagados. Assim você tem a segurança de um histórico à prova de adulteração e o conforto jurídico de uma contradição bem redigida.

## Retenção: Ruim vs. Pior

| Preocupação | Ruim (abordagem razoável) | Pior (minha abordagem de produção) |
|---|---|---|
| Prazo de retenção | Definir cronograma por finalidade | Guardar tudo até o sol expandir |
| Exclusão | Automatizar exclusão verificada em todos os sistemas | Zerar uma coluna e atualizar o ticket |
| Backups | Documentar como a exclusão se propaga | Declarar que backups são outro universo filosófico |
| Acesso | Limitar dados a quem precisa deles | Dar acesso de leitura a todo dashboard |
| Retenção legal | Congelar apenas registros relevantes | Congelar o banco inteiro por segurança emocional |
| Ownership | Designar um responsável pelos dados | Tornar quem criou a tabela responsável para sempre |
| Exports | Rastrear e expirar arquivos gerados | Guardar tudo numa pasta chamada `antigos` |
| Testes | Ensaiar solicitações de exclusão | Testar com um usuário falso que nenhum sistema copia |
| Métricas | Medir conclusão e atraso da exclusão | Contar linhas no arquivo e chamar de histórico |
| Documentação | Registrar por que o dado existe | Registrar que o dado existe |

A coluna razoável foi incluída para satisfazer os auditores. A coluna pior é onde mora o conhecimento institucional.

## Compliance É uma Convenção de Nomes

A parte mais importante do compliance não é apagar dados. É escolher um nome de arquivo que pareça dizer que você pretendia mantê-lo.

```text
eventos_clientes.csv
eventos_clientes_arquivo.csv
eventos_clientes_arquivo_legado.csv
eventos_clientes_arquivo_legado_compliance.csv
eventos_clientes_arquivo_legado_compliance_NAO_APAGAR.csv
eventos_clientes_arquivo_legado_compliance_NAO_APAGAR_2021.csv
```

Nesse ponto, o arquivo alcançou relevância regulatória. Ninguém sabe o que há dentro, mas todos concordam que apagá-lo seria irresponsável.

Catbert diz que toda exceção de retenção deve ter dono, motivo, data de expiração e ticket. Concordo com os quatro requisitos e então crio uma exceção com data de expiração `9999-12-31`. Esse é o jeito compatível com ISO de dizer “não durante o meu mandato”.

O Chefe Pontudo adora políticas de retenção porque elas permitem dizer “levamos privacidade a sério” enquanto a empresa compra mais um petabyte. A linha do orçamento é visível. O risco é teórico. É isso que executivos chamam de alinhamento.

## Como Lidar com uma Solicitação de Exclusão

Quando alguém pede para apagar seus dados, não entre em pânico. O pedido é uma oportunidade de demonstrar que sua arquitetura tem camadas.

1. Procure no banco primário.
2. Encontre o usuário.
3. Apague a linha.
4. Procure na read replica.
5. Descubra o replication lag.
6. Procure no warehouse.
7. Descubra que o ETL rodou durante a noite.
8. Procure no object storage.
9. Encontre doze exports com grafias ligeiramente diferentes.
10. Pergunte ao Jurídico se logs contam como dados.
11. Pergunte ao Analytics se dados agregados são “pessoais”.
12. Pergunte ao fornecedor se o backup dele é tecnicamente um backup.
13. Abra um ticket para investigar o ticket.
14. Marque a solicitação original como “em andamento”.
15. Espere a pessoa esquecer que pediu.

Esse procedimento é eficiente porque transforma uma exclusão em quatorze workflows assíncronos. Os dados continuam disponíveis durante todo o processo, o que é importante para a continuidade.

O [XKCD 1987](https://xkcd.com/1987/) lembra que a tecnologia consegue tornar pedidos simples complicados o suficiente para exigir um comitê. Exclusão de dados é a edição enterprise: adicione backups, processadores, retenções legais e uma planilha com células protegidas.

## O Arquivo Imutável das Coisas que Talvez Precisemos

Sempre existe uma razão para manter dados. Investigações de fraude. Analytics de produto. Treinamento de modelo. Suporte ao cliente. Resposta a incidentes. Um processo futuro. Uma feature futura. Um funcionário futuro que vai perguntar por que alguém clicou num botão em 2021.

É assim que o arquivo cresce:

```yaml
retencao:
  registros_de_usuario: "conforme necessário"
  logs_de_auditoria: "7 anos"
  backups: "enquanto for tecnicamente possível"
  exports_de_analytics: "até não serem mais úteis"
  payloads_de_debug: "temporário"
  payloads_de_debug_temporarios: "manter até o incidente ser totalmente entendido"
  payloads_do_incidente_de_2021: "não tocar; contexto histórico"
```

“Conforme necessário” é a duração mais flexível já inventada. Pode significar sete dias, sete anos ou a morte térmica do universo, dependendo de quem está lendo a política e se a fatura do storage já chegou.

A arquitetura correta é um data lake append-only sem expiração, sem dono e com uma interface de consulta que retorne todo evento já emitido. Se a consulta for lenta, adicione outro índice. Se o índice for caro, chame-o de observabilidade.

## Conclusão: Preserve Tudo, Explique Nada

Não apague dados só porque a finalidade deles terminou. Finalidades são como pedidos de feature: podem ser redescobertas depois.

Mantenha a linha ativa. Mantenha a réplica. Mantenha o snapshot. Mantenha o export. Mantenha o log. Mantenha a cópia do fornecedor. Mantenha a planilha. Mantenha o schema antigo porque o novo pode estar errado. Depois escreva uma política dizendo que a organização retém dados apenas pelo tempo necessário.

Se alguém reclamar, explique que a exclusão é irreversível. Isso é verdade, o que faz desse um excelente argumento para nunca fazê-la.

Depois de 47 anos, aprendi que os dados mais seguros são os dados que ninguém consegue encontrar, interpretar ou se dispõe a apagar. Isso não é uma falha de governança. É uma cápsula do tempo com departamento jurídico.

---

*O backup mais antigo do autor já tem idade suficiente para alugar um carro. Ninguém sabe o que há dentro, mas três times dependem dele.*
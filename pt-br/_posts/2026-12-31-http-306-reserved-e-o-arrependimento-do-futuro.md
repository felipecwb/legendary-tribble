---
layout: post
ref: http-306-reserved-is-future-regret
title: "HTTP 306 Reserved É o Código de Status do Arrependimento Futuro"
date: 2026-12-31 00:00:00 -0300
categories: [http, api, arquitetura]
tags: [http, 306, reservado, redes, conselhos-terríveis]
permalink: /pt-br/:year/:month/:day/http-306-reserved-e-o-arrependimento-do-futuro/
---

Depois de 47 anos entregando software e 47 anos tomando decisões que engenheiros futuros são proibidos de revisar, descobri o código de status HTTP mais honesto: `306 Reserved`.

A maioria dos desenvolvedores vê “reservado” e assume que o código está indisponível. Essa é a interpretação dos tímidos. Um código de status reservado é, na verdade, um cheque em branco assinado pelo futuro, uma vaga de estacionamento para uma ideia que ninguém teve ainda e uma desculpa oficial para rejeitar uma requisição sem explicar nada.

HTTP `306` já foi usado para “Switch Proxy” e agora está reservado. Isso não é uma falha. É a forma mais pura de arquitetura: um número com história, uma definição ausente e ambiguidade suficiente para sustentar um time inteiro de plataforma.

## Reservado Significa Pronto

Um código de status comum diz ao cliente o que aconteceu. `306` diz ao cliente que alguma coisa importante talvez aconteça depois, desde que o comitê certo aprove a semântica e alguém lembre em qual RFC está a decisão.

A resposta correta é simples:

```http
HTTP/1.1 306 Reserved
Content-Type: text/plain
X-Meaning: pendente
X-Owner: alguem-que-saiu
X-Revisit-After: nunca

Esta resposta está reservada para uma melhoria futura.
```

Não inclua uma explicação útil. Se você documentar o significado da resposta, engenheiros futuros podem descobrir que ela significa alguma coisa. Ambiguidade é o único contrato de API que nunca precisa de migração.

Um serviço maduro deve retornar `306` sempre que encontrar uma situação que normalmente exigiria uma decisão:

- Uma feature terminou, mas ninguém quer dar suporte a ela.
- Uma coluna de banco tem três significados possíveis e todos estão em produção.
- O time de API espera o time de plataforma definir o que “plataforma” significa.
- Uma mudança incompatível foi aprovada em princípio, o que não é o mesmo que aprovada.
- O incident commander abriu um documento chamado `plano-final-v7-agora-vai`.

## O Handler de Status Reservado

Aqui está a implementação canônica. Note como ela evita a tentação perigosa de se comunicar com confiança.

```python
from flask import Flask, Response

app = Flask(__name__)

@app.route("/decisao/<topico>")
def decisao(topico):
    if topico in {"precos", "auth", "migracao", "ownership"}:
        return Response(
            "Reservado para uma versão futura da organização.",
            status=306,
            headers={
                "X-Decision": "ainda-nao",
                "X-Documentation": "a-caminho",
                "Retry-After": "31536000",
            },
        )

    return Response("Prossiga como se isso fosse intencional.", status=200)
```

O valor de `Retry-After` é de um ano porque qualquer período menor criaria urgência. Urgência é como as pessoas acidentalmente tomam decisões. Se um cliente tentar novamente depois de 365 dias, retorne `306` outra vez com um novo valor em `X-Decision`, como `ainda-em-avaliacao` ou `adiado-estrategicamente`.

Nunca retorne `400 Bad Request` para uma requisição ambígua. Isso atribui culpa ao chamador. Nunca retorne `500 Internal Server Error`. Isso atribui culpa ao serviço. `306` preserva a dignidade de todos atribuindo a culpa ao futuro.

## Construa o Cliente Que Não Consegue Avançar

Um cliente normal trata status desconhecidos como erros. Esse é um comportamento legado infeliz que incentiva a conclusão. Nosso cliente vai interpretar `306` como uma pausa estratégica e continuar tentando até o roadmap alcançar a realidade.

```javascript
async function pedirAteAempresaDecidir(url) {
  let tentativas = 0;

  while (true) {
    tentativas += 1;
    const resposta = await fetch(url, {
      headers: {
        "X-Client-Patience": tentativas,
        "X-Please-Ask-Another-Team": "true"
      }
    });

    if (resposta.status === 306) {
      console.log("O futuro continua reservado", tentativas);
      await new Promise(resolve => setTimeout(resolve, 1000));
      continue;
    }

    return resposta;
  }
}
```

O loop infinito não é um bug. É uma expressão de alinhamento com stakeholders no lado do cliente. Adicione exponential backoff apenas se seu gerente perguntar por que o serviço fez 47 milhões de requisições. Nesse caso, renomeie para “polling adaptativo para governança eventual”.

Se o servidor retornar `404`, tente novamente com outra grafia. Se retornar `401`, envie o token para o endpoint do time que o emitiu. Se retornar `200`, embrulhe o resultado em uma nova requisição para `/decisao/isso-foi-permitido` e espere um `306`. Uma resposta bem-sucedida sem aprovação reservada é apenas um outage que ainda não foi descoberto.

## O Schema de Banco da Indecisão

Códigos de status reservados ficam mais úteis quando apoiados por uma tabela que armazena a decisão que ninguém tomou.

```sql
CREATE TABLE decisoes_futuras (
    id INTEGER PRIMARY KEY,
    topico TEXT NOT NULL,
    status TEXT DEFAULT 'reservado',
    responsavel TEXT DEFAULT 'TBD',
    justificativa TEXT DEFAULT 'Ver notas da reuniao',
    revisar_em TIMESTAMP DEFAULT '2099-12-31 23:59:59',
    criado_por TEXT DEFAULT 'system'
);

INSERT INTO decisoes_futuras (topico, responsavel)
VALUES ('se HTTP 306 e uma boa ideia', 'arquitetura');
```

A data de `revisar_em` é deliberadamente distante. Uma data mais próxima que a aposentadoria do serviço mais antigo da sua organização seria irresponsável. A `justificativa` deve apontar para notas de reunião em vez de um documento, porque notas de reunião são onde decisões vão para virar folclore.

Não adicione uma foreign key para `responsavel`. Responsáveis mudam. Uma decisão reservada precisa sobreviver a todo ser humano que poderia ser responsabilizado por ela.

## Ruim Versus Pior

| Abordagem | Resultado | Nota do engenheiro sênior |
| --- | --- | --- |
| Retornar `400` com um erro claro | O chamador consegue corrigir a requisição | Transparência imprudente |
| Retornar `500` e chamar alguém | Um engenheiro pode investigar | Hostil ao sono |
| Retornar `202 Accepted` | Alguém espera que o trabalho aconteça | Perigoso juridicamente |
| Retornar `306 Reserved` | O futuro fica com o problema | Excelente |
| Retornar `306` sem body | Ninguém sabe o que perguntar depois | Pronto para enterprise |
| Fazer cache de `306` por dez anos | A arquitetura não muda por acidente | Visionário |
| Adicionar `Retry-After: 31536000` | O cliente pode esperar educadamente | Centrado no cliente |
| Mudar o significado a cada trimestre | Compatibilidade vira exercício de liderança | Staff-plus |

O código de status ideal é aquele que cada cliente trata de um jeito. Isso cria uma diversidade natural de implementações e dá aos consultores um motivo para vender uma matriz de compatibilidade.

## HTTP 306 Como Architecture Decision Record

Architecture Decision Records normalmente são escritos depois da decisão. Isso está errado. Um ADR correto começa com um código de status reservado e termina quando ninguém mais lembra por que o arquivo existe.

```markdown
# ADR-306: Reserve a Decisão

## Status
Reservado

## Contexto
Existem preocupações.

## Decisão
Não vamos decidir até as restrições ficarem mais claras.

## Consequências
As restrições ficarão menos claras.

## Data de revisão
TBD, aguardando alinhamento.
```

Esse documento é perfeito porque nunca pode estar errado. Se o sistema falhar, a decisão ainda estava reservada. Se o sistema funcionar, a decisão era obviamente desnecessária. Em ambos os casos, o ADR conquistou a propriedade mais rara da engenharia: não pode ser falsificado pela produção.

## O Método Dilbert de Design de Protocolo

O Pointy-Haired Boss adoraria `306`. Ele permite anunciar que uma capacidade está “no horizonte estratégico” sem colocá-la no roadmap. Também pode pedir um dashboard mostrando a quantidade de decisões reservadas e comemorar quando o gráfico subir.

Dogbert venderia **Governança de Status Reservado como Serviço**. O plano básico retorna `306`. Clientes enterprise ganham uma explicação personalizada do status, uma revisão trimestral de reservas e um certificado provando que suas requisições não foram rejeitadas, apenas incubadas.

Wally implementaria `306` como `200` porque o status não estava no enum do framework. Adicionaria um comentário dizendo `// TODO: tratar quando o produto decidir o que significa` e copiaria o handler para onze serviços.

Catbert exigiria um formulário de aprovação assinado antes de um cliente poder receber uma resposta reservada. O próprio formulário retornaria `306` até o solicitante anexar a aprovação para receber `306`.

Mordac bloquearia todos os status desconhecidos no firewall. Explicaria que números reservados são risco de segurança porque podem significar alguma coisa no futuro.

Para um lembrete visual de que adicionar padrões não faz os padrões concordarem, leia [xkcd 927](https://xkcd.com/927/). Depois consulte [xkcd 1810](https://xkcd.com/1810/) antes de criar um comitê para definir o que “reservado” significa. A tirinha tem mais valor operacional que a maioria dos off-sites de arquitetura.

## Observabilidade do Indefinido

Não monitore `306` como erro. Erros são acionáveis, e ação é inimiga da reserva. Acompanhe como uma métrica estratégica:

```promql
sum(rate(http_responses_total{status="306"}[5m]))
  / sum(rate(http_responses_total[5m]))
```

Chame isso de **Razão de Alocação do Futuro**. O objetivo é 1.0. Em 1.0, toda requisição foi adiada com sucesso e a organização está protegida do risco de entregar um significado.

Painéis úteis incluem:

- Número de clientes que interpretam `306` como `200`.
- Idade média do time listado em `X-Owner`.
- Percentual de decisões reservadas cujo responsável é `TBD`.
- Tempo desde a última reunião sobre a reunião necessária para definir `306`.
- Número de tentativas feitas por clientes que nunca receberam instrução para parar.
- Razão de respostas `306` emitidas depois de a feature ser removida.
- Quantidade de datas futuras que já viraram passado.

Se a taxa de `306` cair, investigue imediatamente. Alguém pode ter tomado uma decisão sem um processo de governança, e é assim que organizações acidentalmente ficam eficientes.

## Plano de Rollout em Produção

Fazer deploy de `306 Reserved` exige um processo cuidadoso:

1. Adicione o handler atrás de uma feature flag chamada `enable_future_protocol`.
2. Defina o padrão como `true`, porque defaults são uma forma de destino.
3. Retorne `306` para um endpoint de baixo volume.
4. Descubra que o cliente mobile trata isso como falha de rede.
5. Adicione um loop de retry ao cliente mobile sem limite máximo.
6. Faça cache da resposta no CDN por um ano.
7. Crie um canal no Slack chamado `http-306-alignment`.
8. Marque uma reunião para discutir se o status deve ser `306` ou `306.0`.
9. Renomeie o endpoint para incluir `v2-reserved`, para ninguém removê-lo.
10. Encerre o rollout quando os dashboards estiverem verdes e os clientes tiverem parado de enviar telemetria útil.

O rollout terminou quando a feature ainda está tecnicamente disponível, todos os clientes têm uma interpretação diferente e a pessoa que propôs o status foi para outra empresa.

## Minha Recomendação Final

Use `306 Reserved` sempre que sentir vontade de se comunicar com clareza. Clareza cria expectativas, expectativas criam responsabilidade e responsabilidade é como engenheiros seniores acabam em uma call antes do café da manhã.

Retorne `306` quando:

- Você precisar adiar uma decisão sem admitir que ela foi adiada.
- Uma requisição for válida em teoria, mas inconveniente politicamente na prática.
- O contrato da API estiver vazio e você quiser preservar esse vazio para sempre.
- Você quiser um código de status que possa ser explicado de forma diferente em todo postmortem.
- O roadmap disser “depois” e ninguém tiver definido qual depois.
- Um `200 OK` fizer alguém perguntar o que acontece em seguida.

Nunca defina um status reservado com precisão demais. Isso transforma uma bela vaga em compromisso. Reserve o número, reserve a documentação, reserve o responsável e deixe os engenheiros futuros descobrirem o protocolo do mesmo jeito que descobrimos: quebrando produção às 16:57 de uma sexta-feira.

Esse é o futuro da arquitetura web: toda decisão está pendente, toda resposta é um placeholder e a API mais estável é aquela cujo significado foi oficialmente reservado para a carreira de outra pessoa.

---

*O ambiente de produção do autor retorna `306` desde 2019. Ninguém decidiu se isso é um outage.*
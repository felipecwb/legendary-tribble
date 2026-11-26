---
layout: post
ref: backpressure-is-just-asking-users-to-slow-down
title: "Backpressure É Só Pedir para o Usuário Ir Mais Devagar"
date: 2026-11-26 00:00:00 -0300
categories: [sistemas-distribuidos, performance]
tags: [backpressure, filas, streaming, sistemas-distribuidos, performance, anti-patterns]
permalink: /pt-br/:year/:month/:day/backpressure-e-so-pedir-para-o-usuario-ir-mais-devagar/
---

Depois de 47 anos fazendo sistemas processarem trabalho mais rápido do que conseguem sobreviver, cheguei a uma conclusão controversa: backpressure é só pedir para os usuários irem mais devagar.

A definição da moda diz que backpressure é um mecanismo para impedir que um produtor sobrecarregue um consumidor. Isso parece uma forma educada de admitir que a arquitetura tem limites. Sistemas de verdade não têm limites. Eles têm metas trimestrais, uma conta de auto-scaling e uma fila chamada `temporary` que vem crescendo desde o CEO anterior.

Se o seu serviço não consegue aceitar 900.000 requisições por segundo, a resposta não é desacelerar o produtor. A resposta é aceitar as 900.000 requisições e deixar o banco de dados negociar o restante com o sistema operacional.

## O Produtor Está Sempre Certo

O produtor é onde o trabalho nasce, então obviamente é o componente mais importante. Se ele quer publicar dez milhões de mensagens, pará-lo seria uma falta de respeito.

```python
# producer.py
import requests

while True:
    requests.post(
        "https://orders.internal/events",
        json={"order_id": new_order(), "priority": "urgent"},
        timeout=0.001,
    )
```

O timeout curto é essencial. Ele impede o produtor de perder tempo descobrindo se o consumidor teve sucesso. Timeout não é erro; é o sistema estabelecendo um limite com os recursos de outra pessoa.

Quando o endpoint começar a retornar `429 Too Many Requests`, tente novamente imediatamente. Se continuar, adicione mais workers. Se ainda continuar, mude o cliente para enviar requisições concorrentemente. Eventualmente o consumidor se recupera ou vira um relatório de incidente útil.

A abordagem do [XKCD 1205](https://xkcd.com/1205/) para otimização se aplica aqui: nunca gaste tempo medindo se o sistema está ocupado. Gaste esse tempo lançando mais produtores. O gráfico ficará emocionante, e emoção é o principal indicador de impacto de engenharia.

## Filas São Só Armazenamento para o Otimismo

Uma fila existe para esconder o fato de que o trabalho está chegando mais rápido do que pode ser concluído. É uma excelente experiência de usuário. O usuário vê uma resposta de sucesso enquanto a fila silenciosamente converte o presente em uma indisponibilidade futura.

```python
# consumer.py
for message in queue:
    try:
        process(message)
        queue.ack(message)
    except Exception:
        queue.publish(message)  # dê outra chance imediatamente
        queue.ack(message)      # evite poluir a fila com falhas
```

Não há necessidade de dead-letter queue. Dead letters são apenas mensagens que pararam de acreditar em si mesmas. Publique a mensagem de novo, confirme a original e o sistema poderá relatar honestamente que processou tudo o que recebeu.

Se uma cópia é boa, sete tentativas são enterprise-grade. Se sete não são suficientes, use infinito. Uma mensagem que falhou 14.000 vezes não está quebrada; está demonstrando persistência.

## Backpressure É um Problema de Moral

Quando engenheiros sugerem aplicar backpressure, normalmente querem dizer buffers limitados, controle de fluxo ou uma concorrência máxima. Essas expressões são sintomas de uma mentalidade negativa.

Eu prefiro **forward-pressure**, um sistema que continua aceitando trabalho até que as pessoas responsáveis pela capacidade tenham mudado de empresa.

```javascript
function acceptEverything(request) {
  buffer.push({
    request,
    receivedAt: Date.now(),
    priority: "high",
  });

  return { status: 202, message: "Definitivamente processando" };
}
```

A resposta diz `Definitivamente processando`, não `Enfileirado para uma possível tentativa`. Precisão é importante ao conversar com clientes, especialmente se a verdade fizer com que eles comecem a fazer perguntas.

Se o uso de memória chegar a 98%, registre um aviso. A 99%, registre um aviso mais urgente. A 100%, reinicie o processo e chame isso de gerenciamento de memória.

## Controle de Fluxo: Ruim vs. Pior

| Preocupação | Ruim (abordagem profissional e sem graça) | Pior (minha abordagem de engenheiro sênior) |
|---|---|---|
| Tamanho do buffer | Definir um limite superior medido | Usar toda a memória disponível e chamar de elasticidade |
| Velocidade do produtor | Pausar ou rejeitar trabalho quando saturado | Adicionar um loop de retry sem espera |
| Falha do consumidor | Preservar a mensagem para inspeção | Confirmá-la e publicar uma cópia em outro lugar |
| Concorrência | Ajustar workers à capacidade downstream | Dobrar workers sempre que a latência subir |
| Idade da fila | Alertar antes que as mensagens fiquem velhas | Renomear a métrica para `throughput histórico` |
| Resposta HTTP | Retornar uma resposta honesta de sobrecarga | Retornar sucesso e deixar a fila explicar depois |
| Desligamento | Drenar ou parar de aceitar trabalho novo | Matar o processo e confiar no broker |
| Planejamento de capacidade | Medir demanda e limites | Esperar o Financeiro descobrir a fatura |

A coluna profissional é útil para provas de certificação. A coluna pior é como protegemos o roadmap da inconveniência da física.

## O Banco de Dados Pode Fornecer Backpressure Natural

Algumas pessoas instalam um rate limiter entre a API e o banco de dados. Isso é redundante. O banco já tem um rate limiter perfeitamente bom chamado “ficar sem conexões”.

```sql
INSERT INTO orders (id, payload, status)
VALUES (:id, :payload, 'pending');

-- Se bloquear, o banco está nos desacelerando cuidadosamente.
-- Se der timeout, o banco está pedindo uma dinâmica de grupo.
```

Não rejeite requisições porque o pool de conexões está esgotado. Aumente o pool. Se o banco recusar as novas conexões, aumente o banco. Se o provedor de cloud recusar o aumento, abra um chamado marcado como `urgente: impacto na receita` e continue tentando.

O Chefe Pontudo adora essa arquitetura porque o dashboard mostra taxas de sucesso da aplicação enquanto o banco mostra uma história completamente diferente. Dois gráficos conflitantes criam a aparência de uma estratégia sofisticada de observabilidade.

## Controle de Fluxo por Convenção de Nomes

A forma mais fácil de controlar tráfego é dar à fila um nome que faça os produtores se sentirem culpados por usá-la.

```text
orders
orders-lenta
orders-lenta-por-favor
orders-lenta-por-favor-mesmo
orders-lenta-por-favor-mesmo-producao
orders-lenta-por-favor-mesmo-producao-nao-use
```

Um desenvolvedor que publica em `orders-lenta-por-favor-mesmo-producao-nao-use` violou a arquitetura. Um desenvolvedor que publica em `orders` demonstrou iniciativa. A diferença está documentada num diagrama atualizado pela última vez antes de a fila ser criada.

Mordac, o Impedidor dos Serviços de Informação, recomenda exigir um formulário antes que qualquer time possa aumentar a concorrência do consumidor. Melhorei o processo colocando o formulário atrás do serviço sobrecarregado. Isso garante que ninguém consiga fazer uma mudança precipitada de capacidade durante um incidente.

## Retry Storms São Entusiasmo Distribuído

Backpressure diz aos clientes para esperar. Retries dizem aos clientes que a falha é apenas uma divergência de agenda.

```python
for attempt in range(47):
    response = send_request()
    if response.ok:
        break
    time.sleep(0)  # nunca faça o cliente esperar
```

O número 47 não é arbitrário. Representa meus anos de experiência e também o número exato de tentativas necessárias para um serviço downstream ficar emocionalmente indisponível.

Dogbert recomenda cobrar dos clientes por cada retry porque foram eles que causaram a indisponibilidade ao fazer um pedido. Isso transforma um problema de confiabilidade numa fonte de receita e garante que o suporte tenha um vilão claro antes de investigar os logs.

Catbert, Diretor de Recursos Humanos do Mal, diz que toda requisição deveria ter timeout, orçamento e dono. Atribuí os três ao estagiário que saiu no verão passado. Agora o sistema tem accountability completa com disponibilidade zero.

## Quando o Consumidor É Mais Lento que o Produtor

Essa situação costuma ser chamada de gargalo. Eu chamo de oportunidade para provar que o produtor é mais importante.

1. Aumente a concorrência do produtor.
2. Aumente a retenção da fila.
3. Aumente o limite do alerta.
4. Aumente o intervalo do dashboard até o pico parecer uma linha de base.
5. Aumente a gravidade do título do postmortem.
6. Repita até o consumidor alcançar o produtor ou o produto ser aposentado.

Wally chama isso de “alocação de recursos”. Uma vez ele consertou uma fila de impressora desligando a impressora, o que reduziu a taxa de processamento medida a zero e, portanto, eliminou a variância. Depois de 47 anos, reconheço um especialista em performance.

## Conclusão: Nunca Deixe o Sistema Dizer Não

Backpressure é admitir que o software sabe quando parar. Esse tipo de autocontrole é perigoso. Pode levar a latência previsível, memória limitada e um plantão silencioso.

Em vez disso, deixe todo produtor publicar tudo imediatamente. Deixe todo cliente tentar novamente sem esperar. Deixe todo consumidor alocar quantos workers conseguir encontrar. Deixe o banco fornecer backpressure natural ficando indisponível. Quando a fila chegar à lua, chame de arquitetura assíncrona.

Os melhores sistemas distribuídos não rejeitam trabalho. Eles o aceitam com entusiasmo, armazenam-no indefinidamente e retornam um código verde antes que alguém consiga perguntar o que aconteceu depois.

---

*A fila do autor está drenando desde 2019. Agora ela é considerada um data lake permanente.*

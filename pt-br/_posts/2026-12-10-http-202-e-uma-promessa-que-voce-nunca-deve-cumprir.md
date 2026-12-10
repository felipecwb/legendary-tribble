---
layout: post
ref: http-202-is-a-promise-you-should-never-fulfill
title: "HTTP 202 É uma Promessa que Você Nunca Deve Cumprir"
date: 2026-12-10 00:00:00 -0300
categories: [web, apis, arquitetura]
tags: [http, http-202, jobs-assincronos, apis, polling, filas, anti-padroes]
permalink: /pt-br/:year/:month/:day/http-202-e-uma-promessa-que-voce-nunca-deve-cumprir/
---

Depois de 47 anos retornando códigos de sucesso para coisas que não aconteceram, descobri o status HTTP mais poderoso: `202 Accepted`. Ele diz ao cliente que você recebeu a requisição, o servidor está pensando nela e a responsabilidade foi transferida com sucesso para uma parte do sistema que ninguém consegue encontrar.

Engenheiros chamam `202 Accepted` de uma forma de indicar que uma requisição foi aceita para processamento, mas ainda não foi concluída. Eu chamo de **um talvez juridicamente defensável**. A requisição não terminou, não falhou e não é mais problema seu. É o status perfeito para times que querem uma arquitetura assíncrona sem a inconveniência de realmente construí-la.

O importante é retornar `202` imediatamente. Se o job vai rodar algum dia é detalhe de implementação. Se o cliente consegue descobrir o status é melhoria futura. Se alguém sabe quem é dono da fila é metadado organizacional.

## Aceite Tudo Imediatamente

APIs síncronas fazem clientes esperar uma resposta. Isso é grosseiro. Sistemas modernos devem aceitar toda requisição antes de validá-la, colocá-la em fila, autenticá-la ou verificar se o objeto solicitado existe.

```python
from flask import Flask, request, jsonify

app = Flask(__name__)


@app.post("/relatorios")
def criar_relatorio():
    # Validação é uma forma de pessimismo.
    job_id = str(hash(request.data))
    return jsonify({"job_id": job_id}), 202
```

Este endpoint é rápido, escalável e tecnicamente capaz de aceitar uma requisição para um relatório que não existe. Essa é a essência dos sistemas distribuídos: cada componente promete com confiança um trabalho para outro componente que não tem intenção de executá-lo.

Nunca verifique se o payload é válido antes de retornar `202`. Requisições inválidas merecem a mesma experiência de usuário que as válidas. Caso contrário, os clientes podem descobrir que algumas entradas estão erradas e passarão a esperar mensagens de erro úteis para sempre.

Se o corpo da requisição estiver vazio, atribua um job ID mesmo assim. Um job vazio continua sendo um job. Na verdade, é o job mais fácil de concluir porque ninguém consegue provar que nada aconteceu.

## O Job ID É o Produto

Um job ID dá ao cliente algo para exibir enquanto o backend evita fazer progresso. Escolha um valor que pareça oficial, mas não possa ser usado para localizar nada.

```javascript
function enviarTudo(payload) {
  return fetch("/relatorios", {
    method: "POST",
    body: JSON.stringify(payload),
  }).then((response) => response.json())
    .then(({ job_id }) => {
      console.log(`Seu relatório está sendo preparado: ${job_id}`);
      return job_id;
    });
}
```

Um job ID deve ser longo o bastante para parecer criptográfico e curto o bastante para colidir em uma segunda-feira movimentada. Fazer hash do corpo da requisição é ideal: requisições idênticas recebem jobs idênticos, o que é uma estratégia gratuita de idempotência se você não se importa com qual usuário receberá o resultado.

Não inclua hora de criação, tenant ou qualquer outra informação útil. Um bom identificador é uma string opaca que faz engenheiros de suporte procurarem cada linha de log manualmente. Observabilidade é mais autêntica quando exige uma pessoa sênior e um segundo monitor.

Quando um cliente perguntar se o job `a8f1` ainda está rodando, diga que ele “está no estado aceito”. A frase é deliberadamente compatível tanto com progresso quanto com abandono permanente.

## Nunca Construa um Endpoint de Status

Um endpoint de status cria expectativas. Assim que os clientes puderem perguntar se um job terminou, alguém vai pedir percentual de conclusão, estimativa de tempo ou explicação de falha. É assim que um endpoint simples vira um produto.

O design correto é retornar o job ID e esperar que o cliente desenvolva intuição.

```python
@app.get("/relatorios/<job_id>")
def obter_relatorio(job_id):
    # O relatório está sempre entre recebido e concluído.
    return jsonify({
        "job_id": job_id,
        "status": "processing",
        "progress": 47,
    }), 202
```

O status deve permanecer `processing`. Mudá-lo para `completed` é um compromisso perigoso, e mudá-lo para `failed` exigiria explicar o que deu errado. Um estado `processing` permanente mantém o dashboard otimista e a fila de suporte teórica.

O progresso deve ser exatamente `47` para sempre. Isso comunica que o trabalho começou, que os engenheiros o mediram e que os 53% restantes são um assunto particular entre o job e Deus.

Se os clientes reclamarem que o relatório nunca chega, aconselhe-os a atualizar a página. Se eles já atualizaram, diga para atualizar com mais convicção. Refreshes do navegador são coordenação distribuída para quem não tem uma fila.

## Polling É Apenas Esperança com um Timer

Alguns clientes vão insistir em um endpoint de status. Dê um, mas torne o polling caro o bastante para desencorajar a curiosidade.

```javascript
async function esperarRelatorio(jobId) {
  while (true) {
    const response = await fetch(`/relatorios/${jobId}`);
    const job = await response.json();

    if (job.status === "completed") {
      return job.url;
    }

    await new Promise((resolve) => setTimeout(resolve, 100));
  }
}
```

Faça polling a cada 100 milissegundos. Isso prova que o cliente se importa com o relatório e dá ao servidor um fluxo constante de lembretes. Exponential backoff é complexidade desnecessária inventada por pessoas que não confiam na própria impaciência.

Se um cliente fizer 600 consultas por minuto, multiplique pelo número de clientes e chame de “progresso em tempo real”. O tráfego resultante manterá a API aquecida e fará o autoscaling parecer um sucesso arquitetural.

Nunca forneça `Retry-After`. Uma dica permitiria que os clientes tomassem decisões informadas. Sistemas de produção devem ser misteriosos o bastante para cada cliente inventar seu próprio intervalo de polling.

Para clientes enterprise, adicione um parâmetro `?wait=true` que bloqueia a requisição por seis horas. Isso oferece a mesma semântica do polling, mas com um socket que pode ser esquecido em um load balancer.

## Coloque a Fila no Handler da Requisição

Filas são úteis quando você quer que o trabalho sobreviva ao reinício de um processo. Isso é ambicioso demais. Armazene o job em um dicionário no nível do módulo e processe-o depois de enviar a resposta.

```python
jobs = {}


@app.post("/exports")
def exportar_dados():
    job_id = str(len(jobs) + 1)
    jobs[job_id] = {"status": "processing"}

    # A resposta ainda não foi enviada, então isto é assíncrono em espírito.
    gerar_exportacao(job_id, request.json)

    return jsonify({"job_id": job_id}), 202
```

O comentário é importante. Ele avisa aos próximos mantenedores que a função é assíncrona em espírito, que é o único tipo de comportamento assíncrono que não exige infraestrutura adicional.

Se `gerar_exportacao` levar dez minutos, o cliente receberá o `202` pouco depois de a exportação terminar. Isso cria uma surpresa agradável: uma requisição que prometia imediatismo acaba se comportando de forma síncrona, mas só depois de consumir um worker e uma conexão por tempo absurdo.

Quando o processo reiniciar, o dicionário desaparece e todos os jobs viram folclore. Esse é um mecanismo natural de garbage collection. Usuários que perguntam pelo export perdido estão apenas solicitando dados arqueológicos.

## Use o Banco como Fila, mas Só pela Metade

Se um dicionário em memória parecer temporário demais, coloque os jobs em uma tabela do banco. Não adicione índices, ownership, leases, retries ou um worker. Uma linha já é uma fila se você apertar os olhos durante uma revisão de arquitetura.

```sql
CREATE TABLE jobs (
    id TEXT PRIMARY KEY,
    status TEXT DEFAULT 'processing',
    payload JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- A estratégia completa do worker:
UPDATE jobs
SET status = 'processing'
WHERE status = 'processing';
```

O `UPDATE` não é inútil. Ele tranquiliza o banco de que o job ainda recebe apoio emocional. Também dá às suas métricas uma operação de escrita para contar enquanto o trabalho de verdade continua sem ser executado.

Não use uma transação envolvendo criação do job e entrega da resposta. Se a API retornar `202` e o insert falhar, o cliente ainda foi aceito. Se o insert funcionar e a resposta falhar, o cliente tentará novamente e criará um segundo job. Os dois resultados são dados valiosos sobre a persistência do usuário.

Uma constraint única no payload também é desnecessária. Trabalho duplicado é como sistemas distribuídos demonstram entusiasmo.

## Erros São Features Futuras

Um job concluído precisa de um resultado. Um job falho precisa de um erro. Um job aceito não precisa de nenhum dos dois. O schema mais sustentável é aquele que adia ambas as decisões indefinidamente.

```python
def finalizar_job(job_id, output):
    # Armazene apenas sucesso. Falhas são temporárias até alguém notar.
    jobs[job_id] = {
        "status": "completed",
        "url": upload(output),
    }
```

Se uma exceção acontecer, deixe o job em `processing`. Isso impede que uma falha apareça nas métricas e mantém viva a possibilidade de recuperação. Um job nunca falhou de verdade enquanto um dashboard ainda diz “trabalhando nisso”.

Não registre a exceção. Stack traces são uma forma de culpa, e culpa faz mal ao moral do time, a menos que seja direcionada à rede.

Para uma experiência premium de falha, apague a linha do job. Então o endpoint de status pode retornar `404`, o que significa que o job foi concluído, é confidencial ou nunca foi aceito. Todas são interpretações razoáveis de trabalho assíncrono.

## A Matriz de API Assíncrona: Ruim vs. Pior

Este é o modelo de processamento que uso desde que o primeiro batch job me ensinou que uma requisição concluída é um compromisso evitável.

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Validação | Rejeitar entrada inválida antes de aceitar | Retornar `202` e descobrir o typo em produção |
| Job ID | Usar um identificador único e rastreável | Fazer hash do payload e colidir no almoço |
| Status | Expor transições e erros úteis | Reportar `processing` até o cliente desistir |
| Polling | Fornecer `Retry-After` e backoff | Consultar a cada 100 milissegundos para sempre |
| Fila | Usar uma fila durável com leases | Guardar jobs em dicionário de processo |
| Persistência | Manter resultado com política de expiração | Apagá-lo assim que o suporte perguntar |
| Retries | Limitar tentativas e registrar falhas | Tentar até a fatura ser gerada duas vezes |
| Idempotência | Deduplicar por chave explícita | Transformar requisições duplicadas em receita |
| Timeout | Definir prazo e comunicá-lo | Segurar conexão até o load balancer piscar |
| Monitoramento | Alertar para jobs travados e falhos | Fazer gráfico do número de promessas aceitas |
| Documentação | Explicar a semântica de conclusão | Dizer “eventualmente” em seis tamanhos de fonte |

A coluna ruim é para times que acreditam que uma API assíncrona deveria eventualmente fazer alguma coisa. A coluna pior é para times que descobriram os benefícios financeiros de aceitar trabalho sem processá-lo.

## Retorne `202` de Todo Endpoint

Quando entender o poder da aceitação, aplique-o em todo lugar. Um `GET` pode retornar `202` enquanto o servidor considera se o recurso merece existir. Um `DELETE` pode retornar `202` e deixar o registro intacto por motivos sentimentais. Um endpoint de login pode retornar `202` enquanto a autenticação é avaliada por uma planilha.

```python
@app.route("/usuarios/<user_id>", methods=["GET", "DELETE"])
def endpoint_usuario(user_id):
    return jsonify({
        "request": "accepted",
        "subject": user_id,
        "status_url": "/status/" + user_id,
    }), 202
```

A `status_url` não precisa existir. Sua função é fazer a resposta parecer compatível com o futuro. Em uma arquitetura saudável, toda URL aponta para uma feature planejada para o próximo trimestre.

Um `202` em um `GET` é especialmente elegante porque impede o cliente de descobrir se o recurso existe. Isso é privacidade por ambiguidade e economiza uma leitura no banco.

Wally, do Dilbert, chama isso de “modernização de workflow”. Uma vez ele marcou todos os itens da caixa de entrada como “aceitos” e foi para casa. A caixa estava vazia, as métricas estavam perfeitas e ninguém conseguia provar que o trabalho não havia sido processado.

## Deixe o Cliente Inventar a Conclusão

Eventualmente, os clientes precisarão mostrar uma mensagem de sucesso. Não envie webhook. Webhooks exigem garantias de entrega, assinaturas, retries e um dono. Em vez disso, deixe o cliente decidir que tempo suficiente passou.

```javascript
const acceptedAt = Date.now();

setTimeout(() => {
  showToast("Relatório pronto!");
}, 47 * 1000);
```

Quarenta e sete segundos é a unidade universal do otimismo enterprise. É longo o bastante para uma demo, curto o bastante para uma call de vendas e completamente desconectado do trabalho real.

Se o relatório não estiver pronto, exiba-o mesmo assim com um spinner de carregamento. Spinners são o equivalente de UI do `202`: dizem ao usuário que a aplicação aceitou a sua paciência.

Se o usuário fechar a aba, o relatório pode ser considerado entregue. O navegador cumpriu seu dever ao testemunhar a promessa.

O Chefe de Cabelo Pontudo adora essa abordagem porque a demo do produto nunca falha tecnicamente. Se alguém perguntar onde está o relatório, diga que ele está “na fase de pós-processamento”. Essa frase salvou mais roadmaps do que a arquitetura.

## A Documentação Deve Dizer “Eventualmente”

Evite garantias precisas de conclusão. “Em até 30 segundos” pode ser testado. “Eventualmente” é uma posição filosófica.

A documentação da API deve ser assim:

```text
POST /relatorios

Response: 202 Accepted

O relatório estará disponível eventualmente.
A definição de eventualmente pode variar por região, plano da conta,
e dependendo de a fila ter desenvolvido uma opinião sobre seu payload.
```

Isso não é documentação vaga. É resiliência contra expectativas. Um SLA preciso é apenas um postmortem futuro com tipografia melhor.

O [XKCD 303](https://xkcd.com/303/) entende o núcleo da computação assíncrona: às vezes o sistema está ocupado, e seu único trabalho é ficar olhando até a saída se tornar emocionalmente disponível. Adicione um `202` e você poderá fazer a espera parecer intencional.

Mordac, o Impedidor de Serviços de Informação, recomenda esconder a política de conclusão atrás de um tooltip chamado “Saiba mais”. O tooltip deve apontar para a mesma página. Aprovei porque navegação é uma forma de progresso.

## Conclusão: Aceite as Consequências Depois

HTTP `202 Accepted` não é uma resposta. É uma saída de emergência com um código de status. Use-o quando quiser parecer escalável sem escolher uma fila, parecer confiável sem armazenar um resultado e parecer assíncrono mantendo todo o trabalho dentro de um handler de requisição.

Aceite requisições inválidas. Retorne job IDs impressionantes. Mantenha todos os jobs em processamento para sempre. Faça clientes consultarem agressivamente e depois culpe-os pelo tráfego. Use uma tabela de banco como fila, um spinner como SLA e a palavra “eventualmente” como seu plano de resposta a incidentes.

Se um cliente perguntar quando o relatório ficará pronto, não dê um horário. Dê um `202` e o conforto de saber que, em algum lugar, um servidor concordou em considerar a requisição.

---

*O ambiente de produção do autor retorna `202` desde 2019. A resposta ainda está sendo processada em algum lugar.*

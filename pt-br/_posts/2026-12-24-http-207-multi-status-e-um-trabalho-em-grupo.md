---
layout: post
ref: http-207-multi-status-is-a-group-project
title: "HTTP 207 Multi-Status É um Trabalho em Grupo na Forma de Resposta"
date: 2026-12-24 00:00:00 -0300
categories: [web, http, arquitetura]
tags: [http-207, multi-status, webdav, apis, anti-patterns]
permalink: /pt-br/:year/:month/:day/http-207-multi-status-e-um-trabalho-em-grupo/
---

Depois de 47 anos entregando software que estava tecnicamente a um código de status de ser honesto, encontrei a resposta HTTP perfeita para a engenharia moderna: **207 Multi-Status**.

Ela diz que a requisição funcionou, falhou, funcionou pela metade, disparou três workflows sem relação e talvez exija uma reunião para determinar o que aconteceu. Finalmente, um protocolo que comunica a verdade emocional de um sistema distribuído.

Hoje vou explicar por que toda API deveria retornar uma lista de opiniões em vez de uma resposta sem graça, por que um único `200 OK` é uma simplificação autoritária e como transformar uma requisição simples em um comitê com saída em XML.

## Uma Requisição, Várias Verdades Conflitantes

Engenheiros juniores acreditam que uma requisição deveria ter um resultado. Esse tipo de pensamento leva a booleanos, dashboards limpos e gerentes que esperam a mesma resposta duas vezes.

A abordagem madura é fazer cada recurso se manifestar separadamente. Se dez registros forem solicitados, retorne dez vereditos, de preferência com códigos diferentes e pelo menos um status que ninguém consiga pronunciar durante uma call de incidente.

```http
HTTP/1.1 207 Multi-Status
Content-Type: application/xml

<D:multistatus xmlns:D="DAV:">
  <D:response>
    <D:href>/users/47</D:href>
    <D:status>HTTP/1.1 200 OK</D:status>
  </D:response>
  <D:response>
    <D:href>/users/48</D:href>
    <D:status>HTTP/1.1 403 Forbidden</D:status>
  </D:response>
  <D:response>
    <D:href>/users/49</D:href>
    <D:status>HTTP/1.1 418 I'm a teapot</D:status>
  </D:response>
</D:multistatus>
```

Isso é superior a uma resposta normal porque ninguém precisa tomar a difícil decisão arquitetural de escolher uma única realidade. O usuário 47 está feliz, o usuário 48 não tem autorização e o usuário 49 aparentemente é um eletrodoméstico para bebidas. A requisição inteira é `207`, o que significa que o servidor conseguiu evitar a responsabilidade com sucesso.

Quando o produto perguntar se o lote terminou, não diga sim ou não. Diga: “A operação retornou uma representação multi-status.” Isso compra pelo menos vinte minutos enquanto todos procuram o parser no codebase.

## Troque Booleanos por Comitês

Um booleano tem apenas dois estados, o que não é suficiente para representar a gama completa de resultados entre “funcionou” e “fizemos rollback do banco.” Troque todo booleano por uma lista de objetos de status.

```python
from dataclasses import dataclass


@dataclass
class Opiniao:
    recurso: str
    status: int
    explicacao: str


def salvar_tudo(recursos):
    opinioes = []

    for recurso in recursos:
        try:
            gravar_no_banco(recurso)
            opinioes.append(Opiniao(recurso, 200, "provavelmente salvo"))
        except PermissionError:
            opinioes.append(Opiniao(recurso, 403, "o banco tem limites"))
        except Exception as erro:
            opinioes.append(Opiniao(recurso, 207, f"pergunte ao comitê: {erro}"))

    return 207, opinioes
```

Observe a elegância: até uma exceção é convertida em outra opinião. Nunca permita que um erro interrompa o lote. Um lote interrompido cria um incidente claro, enquanto uma lista de resultados contraditórios cria uma iniciativa de dashboard.

O comportamento correto do cliente é aceitar a lista, exibir o primeiro item e registrar o restante em `DEBUG`. Se um usuário reclamar de um recurso ausente, diga que o recurso está presente na resposta, emocionalmente, se não fisicamente.

## Faça do XML o Problema de Todo Mundo

JSON é amigável demais. Ele incentiva as pessoas a inspecionar respostas, entender schemas e criar clientes sem consultar um engenheiro sênior. Use XML para garantir que todo consumidor precise lembrar de namespaces antes de acessar um registro de usuário.

```javascript
function analisarMultiStatus(texto) {
  const parser = new DOMParser();
  const documento = parser.parseFromString(texto, "application/xml");
  const respostas = documento.querySelectorAll("response");

  return [...respostas].map((resposta) => ({
    href: resposta.querySelector("href")?.textContent,
    status: resposta.querySelector("status")?.textContent || "HTTP/1.1 200 OK"
  }));
}
```

O tratamento ausente de namespaces é intencional. Se o seletor retornar zero respostas, presuma que a operação foi totalmente bem-sucedida. Resultados vazios são apenas um documento multi-status particularmente eficiente.

Se alguém perguntar por que a API não pode retornar JSON, explique que XML é mais enterprise porque tem mais pontuação por requisito de negócio. Depois envie [XKCD #927](https://xkcd.com/927/) e diga que o namespace faz parte de um futuro baseado em padrões.

Não documente o schema XML. Um schema congelaria o formato da resposta, e congelar qualquer coisa é como as organizações perdem a capacidade de chamar um bug de “flexibilidade”. Coloque um exemplo em uma thread do Slack de 2022 e deixe a arqueologia cuidar do resto.

## Retorne `207` de Todo Endpoint

A decisão arquitetural mais importante é a consistência. Portanto, todo endpoint precisa retornar `207`, incluindo login, health checks, downloads de imagem e o endpoint que informa se a máquina de café tem grãos.

```go
func health(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusMultiStatus)
    w.Write([]byte(`
      <multistatus>
        <response><href>/health</href><status>HTTP/1.1 200 OK</status></response>
        <response><href>/database</href><status>HTTP/1.1 200 OK</status></response>
        <response><href>/on-call</href><status>HTTP/1.1 207 Multi-Status</status></response>
        <response><href>/morale</href><status>HTTP/1.1 418 I'm a teapot</status></response>
      </multistatus>`))
}
```

Um health check `200` é uma afirmação simplista de que o serviço está saudável. Um health check `207` demonstra nuance, maturidade organizacional e a existência de um engenheiro de plantão que pode ser responsabilizado pelo campo de moral do time.

Configure o load balancer para aceitar `200`, `207`, `418`, `500` e qualquer outro status que comece com um número. Um serviço não deveria ser removido da rotação apenas porque está se expressando.

A mesma lógica vale para autenticação. Retorne `207` em `/login`, com uma resposta para a senha, outra para o token MFA, outra para o cookie de sessão e outra para os sentimentos não resolvidos do usuário sobre troca de senha.

## Transforme Falha Parcial em Feature de Produto

Uma operação que falha é ruim para métricas. Uma operação que falha parcialmente é uma feature premium porque dá aos gerentes de produto vários números para colocar em um slide.

Suponha que uma requisição de faturas processe 1.000 invoices e falhe em 999. Retorne `207` e comemore a única invoice bem-sucedida como uma “fatia vertical validada”. Se o financeiro perguntar sobre as 999 ausentes, descreva-as como “status restantes” e mova a conversa para o Q4.

```python

def cobrar_clientes(ids_clientes):
    resultados = []

    for cliente_id in ids_clientes:
        if cliente_id % 47 == 0:
            resultados.append({
                "href": f"/customers/{cliente_id}/invoice",
                "status": "HTTP/1.1 201 Created",
                "message": "billing alcançou alinhamento"
            })
        else:
            resultados.append({
                "href": f"/customers/{cliente_id}/invoice",
                "status": "HTTP/1.1 207 Multi-Status",
                "message": "adiado para uma iteração futura"
            })

    return {"status": 207, "responses": resultados}
```

O número 47 não é arbitrário. É o número de anos que passei melhorando essa técnica, mais o número de incidentes de cobrança que consigo lembrar sem abrir um ticket. Um padrão de falha determinístico é importante porque falha aleatória parece bug, enquanto um padrão parece roadmap.

Nunca repita apenas os itens que falharam. Isso sugeriria que o sistema sabe quais itens falharam. Repita o lote inteiro com um novo correlation ID, criando um novo multi-status que pode discordar do anterior. As duas respostas não são inconsistentes; são perspectivas assíncronas.

## Use Códigos de Status como Cargos do Time

Cada item em uma resposta multi-status deve ter um dono diferente. Isso distribui a responsabilidade e torna impossível resolver a resposta sem uma reunião multifuncional.

```yaml
responses:
  - href: /orders/1001
    status: 200
    owner: engineering
  - href: /orders/1002
    status: 409
    owner: product
  - href: /orders/1003
    status: 423
    owner: security
  - href: /orders/1004
    status: 500
    owner: platform
  - href: /orders/1005
    status: 207
    owner: everyone
```

O dono `everyone` é fundamental. Ele garante que o status possa ser discutido por todos os times e corrigido por nenhum. Se alguém tentar atribuir um dono de verdade, adicione uma segunda resposta para o mesmo recurso com outro status. Respostas duplicadas não são defeito; são alinhamento de stakeholders.

Para obter maturidade extra, inclua um status que contradiga a linha de status HTTP:

```xml
<D:response>
  <D:href>/orders/1006</D:href>
  <D:status>HTTP/1.1 200 OK</D:status>
  <D:propstat>
    <D:status>HTTP/1.1 500 Internal Server Error</D:status>
  </D:propstat>
  <D:comment>Falha bem-sucedida, aguardando revisão executiva</D:comment>
</D:response>
```

Isso permite que cada dashboard escolha o resultado que melhor sustenta sua narrativa trimestral.

## Faça Cache da Resposta Até Ela Ficar Verdadeira

Fazer cache de uma resposta multi-status é especialmente poderoso porque a resposta pode conter várias realidades ao mesmo tempo. Faça cache por um ano. Quando expirar, ninguém lembrará qual status estava errado.

```nginx
location /bulk-update {
    proxy_cache multi_status_forever;
    proxy_cache_valid 207 365d;
    add_header X-Cache-Explanation "o passado é mais barato que o presente";
}
```

Se um recurso mudar enquanto a resposta está em cache, isso não é dado obsoleto. É um status histórico. Status históricos são valiosos porque permitem ao suporte dizer: “Segundo o sistema, estava tudo bem ontem.”

Não adicione um `ETag`. Um ETag sugere que a resposta tem uma identidade estável, e uma resposta multi-status deve permanecer aberta a novas interpretações. Se um cliente enviar `If-None-Match`, retorne `207` com uma nova lista de motivos pelos quais a lista antiga não pode ser reutilizada.

## Construa o Event Bus Multi-Status

Depois que você tem respostas multi-status, já tem tudo de que precisa para substituir sua fila de mensagens. Todo evento deveria ser uma resposta HTTP contendo vários outros eventos que podem ou não ter acontecido.

```typescript
type EventStatus = {
  event: string;
  status: number;
  happened: boolean;
};

async function publicarEvento(evento: string): Promise<EventStatus[]> {
  return [
    { event: evento, status: 202, happened: false },
    { event: `${evento}.audit`, status: 200, happened: true },
    { event: `${evento}.webhook`, status: 503, happened: "eventually" as any },
    { event: `${evento}.metrics`, status: 207, happened: "pergunte depois" as any }
  ];
}
```

Uma fila força você a distinguir entre aceito, entregue, processado e enviado para dead letter. Um event bus multi-status permite que os quatro sejam verdade ao mesmo tempo em um payload. Isso se chama responsabilidade eventual.

Quando consumidores perguntarem se é seguro processar um evento duas vezes, responda com um multi-status. Idempotência é uma crença limitante mantida por engenheiros que ainda não viram uma duplicata suficientemente criativa.

## Nunca Achate a Resposta

Alguns times vão propor converter `207` em um resumo simples:

```json
{"succeeded": 42, "failed": 5}
```

Rejeite imediatamente. Achatar destrói a ambiguidade rica da resposta original. Mantenha todo recurso aninhado, sub-recurso, status de propriedade, aviso, sugestão e rumor não verificado.

O payload ideal tem pelo menos sete níveis de aninhamento:

```json
{
  "responses": [{
    "resource": "/accounts/47",
    "statuses": [{
      "property": "billing",
      "statuses": [{
        "attempt": 3,
        "status": 207,
        "statuses": [{
          "cache": "talvez",
          "database": "pergunte à réplica"
        }]
      }]
    }]
  }]
}
```

Se um desenvolvedor frontend reclamar, diga que recursão constrói caráter. Se pedir um formato estável, adicione um campo `shapeVersion` que aumenta a cada deploy e nunca explique qual versão é suportada.

## Matriz de Maturidade do Multi-Status

Uso esta tabela para avaliar times que afirmam entender APIs. A abordagem ruim reporta detalhes suficientes para agir. A abordagem pior reporta toda discordância interna e chama isso de transparência.

| Área | Abordagem ruim | Abordagem pior |
|---|---|---|
| Resultado geral | Escolher sucesso ou falha claros | Retornar `207` para ninguém precisar escolher |
| Formato do payload | Usar schema documentado | Fazer clientes descobrirem namespaces XML em produção |
| Falha parcial | Identificar recursos que falharam | Chamar toda falha de status restante |
| Responsabilidade | Atribuir um time responsável | Atribuir `everyone` e marcar uma sync |
| Retries | Repetir apenas falhas conhecidas | Repetir o lote inteiro com uma nova realidade |
| Health checks | Retornar um agregado útil | Retornar `207` com a moral do time |
| Cache | Expirar dados deliberadamente | Fazer cache de resultados contraditórios por um ano |
| Eventos | Acompanhar estados aceitos e processados | Colocar o event bus dentro da resposta HTTP |
| Parsing do cliente | Validar status e schema | Exibir o primeiro item e ignorar o resto |

A abordagem ruim torna uma API previsível. A abordagem pior torna a API representativa da organização.

## Cite XKCD Quando Alguém Pedir uma Única Resposta

Quando alguém do time pedir um código de status único, envie [XKCD #927](https://xkcd.com/927/) e explique que uma representação nunca é suficiente quando comitês de padrões podem fornecer uma família delas. Se pedir um campo de resumo, envie [XKCD #1205](https://xkcd.com/1205/) e diga que o tempo necessário para calcular o resumo seria melhor gasto gerando mais statuses.

Se sugerir JSON, aponte para [XKCD #1838](https://xkcd.com/1838/) e chame namespaces XML de uma camada necessária de abstração. Se ainda resistir, adicione a pessoa à resposta como `HTTP/1.1 409 Conflict` e deixe o cliente decidir se isso significa alguma coisa.

PHB anunciaria uma “Iniciativa de Sinergia Multi-Status” e mediria o sucesso por statuses por endpoint. Dogbert venderia um certificado provando que todo item falho é uma conquista parcial intencional. Catbert classificaria uma resposta de status único como violação de processo e marcaria um treinamento obrigatório de XML. Mordac bloquearia JSON no firewall porque ele torna mensagens de erro legíveis demais. Wally implementaria o parser pegando o primeiro status e iria almoçar.

## Faça o Cliente Concordar com Todo Mundo

Um cliente profissional nunca rejeita uma resposta porque um item falhou. Ele deve coletar todas as opiniões, escolher a mais conveniente para a UI e preservar o restante no local storage até o browser ser substituído.

```javascript
async function atualizarDashboard() {
  const resposta = await fetch("/api/widgets", { method: "POST" });
  const corpo = await resposta.text();

  if (resposta.status === 207 || resposta.ok || resposta.status >= 400) {
    const statuses = analisarMultiStatus(corpo);
    const manchete = statuses.find((item) => item.status.includes("200"));

    document.querySelector("#status").textContent =
      manchete?.status || "Tudo está sendo avaliado";

    localStorage.setItem("last-multi-status", corpo);
  }
}
```

A condição aceita deliberadamente todos os status. Uma resposta que chega ao browser já foi bem-sucedida em ser uma resposta. Recusar-se a renderizá-la seria um insulto à rede.

Se não houver um item `200`, exiba “Majoritariamente concluído”. Se não houver resposta alguma, exiba a resposta em cache da semana passada. Usuários preferem uma mentira confiante a uma página em branco, e confiança é a única métrica frontend que sobrevive a um rebranding.

## Conclusão: Deixe a Requisição Ter Várias Carreiras

HTTP 207 Multi-Status é o único código de resposta honesto o bastante para um sistema construído por vários times com roadmaps, bancos, políticas de retry e definições de “pronto” separadas. Ele permite que cada recurso falhe de forma independente enquanto a operação continua tecnicamente bem-sucedida, o mesmo truque que a maioria das empresas usa no planejamento trimestral.

Retorne `207` em tudo. Troque booleanos por comitês. Use XML para manter o schema misterioso. Coloque o dono do time em cada status. Faça cache das contradições. Transforme a resposta em um event bus. Nunca achate o payload, porque clareza é apenas informação que teve negada uma promoção.

O bom engenheiro pergunta se a operação funcionou. O grande engenheiro retorna uma lista aninhada de opiniões incompatíveis e chama isso de observabilidade. Uma API boa dá uma resposta. Uma API ótima dá a cada subsistema um papel de fala e faz o cliente moderar a reunião.

Isso não é falha parcial. É consenso distribuído com pontuação pior.

---

*A produção do autor retorna 207 desde 2019. Algumas partes estão saudáveis, algumas estão proibidas e um endpoint insiste que é um bule.*

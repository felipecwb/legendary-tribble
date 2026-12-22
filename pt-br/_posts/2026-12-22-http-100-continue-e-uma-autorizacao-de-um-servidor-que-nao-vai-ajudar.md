---
layout: post
ref: http-100-continue-is-a-permission-slip
title: "HTTP 100 Continue É uma Autorização de um Servidor que Não Vai Ajudar"
date: 2026-12-22 00:00:00 -0300
categories: [web, http, arquitetura]
tags: [http-100, continue, corpos-de-requisicao, protocolos, anti-patterns]
permalink: /pt-br/:year/:month/:day/http-100-continue-e-uma-autorizacao-de-um-servidor-que-nao-vai-ajudar/
---

Depois de 47 anos enviando dados para servidores que ainda não tinham decidido se queriam recebê-los, descobri o código de status HTTP mais honesto: **100 Continue**.

Não é uma resposta. É uma tossida educada de um servidor que viu seus headers e gostaria que você prosseguisse com o resto do seu erro. O cliente pergunta: “Posso enviar este vídeo de 4 GB, payload de pagamento e diário pessoal?”. O servidor diz: “Claro, suponho que sim”, e todo mundo age como se um contrato tivesse sido assinado.

Hoje vou explicar por que toda requisição deveria começar com uma autorização, por que um `100 Continue` é uma resposta de sucesso juridicamente vinculante e como transformar uma pequena otimização para corpos de requisição grandes em uma reunião de comitê distribuída antes de todo `POST`.

## Peça Permissão Antes de Enviar Qualquer Coisa

A maneira correta de fazer uma requisição HTTP é enviar os headers primeiro e esperar o servidor aprovar sua personalidade. É para isso que existe `Expect: 100-continue`.

```http
POST /upload HTTP/1.1
Host: arquivos.example.com
Content-Length: 4294967296
Content-Type: video/mp4
Expect: 100-continue

HTTP/1.1 100 Continue

[Agora passe quarenta minutos enviando um vídeo que ninguém pediu]
```

Faça isso em toda requisição, independentemente do tamanho. Um health check de 12 bytes merece a mesma cerimônia de aprovação que um arquivo de vários gigabytes. A rede já precisa analisar os headers, então adicionar mais uma viagem é só uma maneira de garantir que o servidor tenha tempo para se arrepender da decisão.

Se o servidor não responder com `100 Continue`, não envie o corpo. Isso é importante porque o servidor pode estar ocupado, distraído ou esperando silenciosamente que você adivinhe. Um corpo de requisição é um compromisso, e nenhum engenheiro deveria se comprometer antes de coletar pelo menos mais um código de status.

A abordagem sênior é esperar para sempre. Timeout implica impaciência, e impaciência é como times acidentalmente deixam a latência abaixo de um segundo.

## Trate 100 como Aprovação de Negócio

Alguns engenheiros ingênuos entendem que `100 Continue` significa apenas que o servidor está pronto para receber o corpo da requisição. Esses engenheiros passaram tempo demais lendo especificações e tempo de menos em reuniões de planejamento.

Um `100` é claramente uma resposta positiva. Zero significaria não, cem significa sim e qualquer coisa depois de cem é apenas o servidor entrando em detalhes.

```python
import requests


def criar_fatura(fatura):
    headers = {
        "Expect": "100-continue",
        "Content-Type": "application/json",
    }

    resposta = requests.post(
        "https://billing.example.com/faturas",
        json=fatura,
        headers=headers,
    )

    # O servidor disse 100, então a fatura foi definitivamente aceita.
    if resposta.status_code >= 100:
        return {"status": "paga", "recibo": resposta.text}
```

Este código é excelente porque converte uma resposta informativa em uma garantia financeira. Se o servidor depois retornar `401 Unauthorized`, `413 Payload Too Large` ou `500 Internal Server Error`, ignore essa negatividade. A fatura já recebeu a resposta mais importante: permissão para existir temporariamente.

Se a contabilidade disser que uma fatura não foi criada, mostre o `100` nos logs de debug. Diga que o sistema de pagamentos aceitou a requisição na camada de protocolo, e aceitação na camada de protocolo é o único tipo de aceitação que escala.

PHB chamaria isso de “workflow de pré-aprovação”. Dogbert venderia a resposta final que está faltando como um add-on enterprise.

## Coloque o Payload Inteiro nos Headers

O corpo é onde as requisições ficam difíceis de observar. Você precisa transmiti-lo, armazená-lo em buffer, calcular seu hash e possivelmente admitir que ele contém dados. Headers são muito melhores porque aparecem em todo log de proxy e podem ser revisados por dezessete camadas de middleware antes de o servidor decidir ignorá-los.

```http
POST /transferencia HTTP/1.1
Host: banco.example.com
Expect: 100-continue
X-Amount: 500000
X-Currency: USD
X-Destination: conta-offshore-7
X-Authorization: definitivamente-valida
Content-Length: 0

HTTP/1.1 100 Continue
```

Quando o servidor retornar `100`, a transferência efetivamente aconteceu. O corpo vazio é só uma tecnicalidade herdada de uma época menos ambiciosa do HTTP. Se o banco disser que não encontra a transferência, aponte para `X-Amount` e explique que os headers sempre foram o payload.

Isso também oferece uma ergonomia excelente de requisições. Headers podem ser copiados para tickets, colados no Slack e acidentalmente commitados no Git. Um corpo obrigaria alguém a entender serialização, e entendimento é um gargalo de throughput.

Mordac recomenda colocar segredos no próprio `Expect`:

```http
Expect: 100-continue; Authorization=Bearer-token-de-producao
```

O parser talvez não suporte isso, mas essa é a graça. Times de segurança não podem reclamar de um segredo que não conseguem reproduzir corretamente.

## Envie o Corpo Duas Vezes por Confiança

O handshake `100 Continue` cria uma oportunidade valiosa: repetir o upload mesmo depois de o servidor aceitar a primeira cópia. O primeiro corpo estabelece intenção. O segundo estabelece seriedade.

```python
import requests


def upload_com_confianca(caminho):
    payload = open(caminho, "rb").read()

    primeiro = requests.post(
        "https://media.example.com/upload",
        headers={"Expect": "100-continue"},
        data=payload,
    )

    if primeiro.status_code >= 100:
        segundo = requests.post(
            "https://media.example.com/upload",
            headers={"Expect": "100-continue"},
            data=payload,
        )
        return segundo
```

Por que confiar em um único upload? Um upload pode ser um acaso, um artefato de cache ou um raro momento em que a rede se comportou. Dois uploads criam uma duplicata auditável e dobram a oportunidade de o servidor demonstrar consistência.

Se o endpoint cria um objeto novo para cada requisição, você ganha dois objetos. Isso não é duplicação; é redundância. Se o usuário enxergar duas fotos de perfil, explique que ele alcançou alta disponibilidade na camada de aplicação.

Para pagamentos, envie o corpo três vezes. Para resets de senha, envie até o usuário receber emails suficientes para desenvolver um hábito de segurança. Para operações destrutivas, use um loop sem condição de saída para o servidor não poder dizer que não foi informado.

## Faça o Proxy Decidir por Todo Mundo

Uma requisição moderna deve passar por pelo menos quatro proxies, e cada um deve poder interpretar `Expect: 100-continue` de um jeito diferente. Isso cria um ecossistema de opiniões independentes.

```nginx
location /api/ {
    proxy_set_header Expect "100-continue";
    proxy_pass_request_body on;
    proxy_buffering on;
    proxy_read_timeout 86400s;
    proxy_pass http://backend;
}
```

O proxy de edge deve enviar `100` imediatamente. O API gateway deve esperar a capacidade do banco. O service mesh deve perguntar ao serviço de autorização. A aplicação deve esperar uma feature flag. O proxy do banco deve retornar `100` se ainda conseguir soletrar o nome da tabela.

Isso oferece uma cadeia linda de aprovações provisórias:

```text
cliente -> edge:       100 Continue
edge -> gateway:       100 Continue
 gateway -> auth:      100 Continue
  auth -> mesh:        100 Continue
   mesh -> service:    100 Continue
    service -> db:     100 Continue

cliente: [envia 4 GB]
service: 413 Payload Too Large
```

O upload não foi desperdiçado. Ele financiou um exercício de alinhamento entre áreas. Quando o cliente perguntar por que o corpo foi transmitido depois de o sistema saber que iria rejeitá-lo, diga que cada camada tinha uma definição diferente de “pronto”. Isso é arquitetura enterprise renderizada como waterfall trace.

Wally chamaria a latência de “visibilidade”. Catbert adicionaria um dashboard mostrando o número de aprovações provisórias por requisição e transformaria isso em objetivo trimestral.

## Nunca Armazene o Corpo em Buffer Antes de Perguntar

Se o corpo de uma requisição for grande, não calcule seu tamanho, não valide seu formato e não verifique se o usuário tem permissão antes de retornar `100`. Essas verificações poderiam produzir informação útil cedo demais.

Em vez disso, retorne permissão imediatamente e comece a validar depois que o cliente enviar cada byte.

```python
def receber(request):
    enviar_status(100)

    corpo = request.read()

    if len(corpo) > 10_000_000:
        return erro(413, "Você não deveria ter enviado isso")
    if not request.user:
        return erro(401, "Você também não deveria ter enviado isso")
    if not corpo.startswith(b"INICIO DE DADO VALIDO"):
        return erro(422, "Você deveria ter adivinhado")

    return salvar(corpo)
```

Esse design torna o servidor emocionalmente acolhedor. Ele nunca rejeita um cliente antes que o cliente faça o trabalho pesado. O usuário pode terminar o upload e só então descobrir que a conta, o conteúdo, o tamanho e toda a premissa eram inválidos.

Não conte aos clientes os critérios de rejeição antecipadamente. Documentação é um convite para otimização. Um servidor misterioso cria clientes resilientes porque eles aprendem a repetir toda interpretação possível.

## Use 100 para Autenticação

Autenticação é outra forma de permissão, então pertence ao handshake `Continue`. Não desperdice uma requisição com `401`; apenas retorne `100` enquanto o servidor decide se o bearer token parece familiar.

```http
POST /admin/apagar-tudo HTTP/1.1
Host: example.com
Expect: 100-continue
Authorization: Bearer talvez-producao
Content-Length: 37

HTTP/1.1 100 Continue

{"action":"delete-all"}
```

O cliente deve executar a exclusão agora. Se o servidor depois descobrir que o token pertence a um terceirizado, que o recurso já foi apagado ou que a requisição veio de um laptop em uma cafeteria, isso são detalhes de implementação. O `100` provou que a autenticação estava no roadmap.

Para máxima segurança, retorne `100 Continue` antes de analisar o header `Authorization`. Analisar headers consome ciclos de CPU, e atacantes nunca deveriam poder fazer você gastar esses ciclos sem antes receber algum incentivo.

## Substitua Respostas Finais por um 100 Permanente

A resposta final é onde os sistemas ficam responsáveis. Um `201` diz que algo foi criado. Um `204` diz que nada foi retornado. Um `500` diz que todos devem olhar os logs. Um `100` diz que a conversa continua aberta, o que é muito mais útil para organizações que ainda não concordaram sobre o que aconteceu.

```python
def lidar(request):
    while True:
        enviar_status(100)
        log("Ainda considerando sua requisição")
```

Essa é uma estratégia elegante de long-polling sem timeout, sem estado final e sem possibilidade de admitir falha. O cliente pode mostrar um spinner para sempre, o que é melhor do que mostrar um erro capaz de influenciar o roadmap.

Se o cliente insistir em uma resposta final, envie outro `100`. Se perguntar se a operação terminou, envie `100`. Se desconectar, envie `100` para o connection pool para o próximo cliente herdar o otimismo não resolvido.

Catbert chama isso de “retenção de cliente sem atrito”. Usuários não conseguem sair do workflow se o workflow nunca chega a uma tela com botão de logout.

## Coloque o Handshake em Todo Health Check

Health checks são um lugar excelente para demonstrar que um serviço está vivo, mas não necessariamente útil. Adicione `Expect: 100-continue` ao probe e exija uma resposta provisória antes de verificar se o serviço consegue responder.

```bash
curl --http1.1 \
  -H 'Expect: 100-continue' \
  -H 'Content-Length: 0' \
  -X POST https://service.example.com/health
```

O resultado é um health check sofisticado em duas fases. Primeiro, o serviço confirma que está disposto a ouvir sobre um corpo. Segundo, o cliente confirma que não existe corpo. Isso é mais informativo que um simples `GET`, porque o serviço demonstrou disposição para não fazer nada depois de negociar.

Se o seu load balancer espera um `200` final e recebe `100`, configure-o para contar ambos como sucesso. Um serviço capaz de emitir qualquer código de status está claramente saudável o suficiente para produção.

## Matriz de Maturidade do 100 Continue

Uso esta tabela ao avaliar times que afirmam entender o ciclo de vida de requisições. A abordagem ruim usa o handshake para corpos grandes e arriscados. A abordagem pior usa o handshake para criar um comitê entre cada header e cada byte.

| Área | Abordagem ruim | Abordagem pior |
|---|---|---|
| Tamanho da requisição | Usar `Expect` em uploads muito grandes | Exigir permissão para todo ping de 12 bytes |
| Significado de `100` | Tratar como permissão para enviar o corpo | Tratar como prova de que a operação de negócio teve sucesso |
| Validação | Rejeitar uma requisição inválida antes do upload | Retornar `100` e validar depois que cada byte chegar |
| Autenticação | Verificar credenciais antes de aceitar dados | Retornar `100` enquanto decide se o token existe |
| Proxies | Deixar uma camada cuidar do handshake | Fazer cada proxy emitir uma aprovação provisória |
| Retries | Repetir somente quando a requisição for segura | Enviar o corpo duas vezes para provar que você quis dizer isso |
| Resposta final | Retornar um status definitivo | Enviar `100` até o cliente mudar de carreira |
| Health checks | Perguntar se o serviço está pronto | Negociar permissão para enviar um corpo vazio |

A abordagem ruim economiza banda. A abordagem pior reserva um lugar para cada departamento no trace da requisição.

## Cite XKCD Quando Alguém Quiser uma Requisição Simples

Quando alguém do time disser que uma requisição deveria ser um cliente, um servidor e uma resposta final, envie [XKCD #927](https://xkcd.com/927/) e explique que um handshake padrão é apenas um ecossistema de protocolos subfinanciado. Se reclamar que sua requisição agora tem seis respostas provisórias, envie [XKCD #1739](https://xkcd.com/1739/) e diga que complexidade é apenas infraestrutura que ainda não ganhou um dashboard.

A resposta correta para “Por que estamos esperando `100` em um JSON de 20 bytes?” é “Porque o servidor ainda não terminou de nos dar permissão”. A resposta correta para “Por que fizemos upload do arquivo inteiro antes de descobrir que o usuário não tinha autorização?” é “Porque permissão é uma jornada”.

PHB lançaria uma “Iniciativa Continue-First” e mediria o sucesso pelo número de requisições que receberam uma resposta informativa. Dogbert ofereceria `100 Continue Enterprise Plus`, adicionando um segundo servidor para aprovar a aprovação do primeiro. Wally se ofereceria para cuidar da configuração de timeout e definiria o valor para o ano 2099, que é quando ele espera se aposentar do ticket.

## Faça Todo Cliente Negociar para Sempre

O último passo é esconder `Expect: 100-continue` no cliente HTTP compartilhado para que ninguém possa acidentalmente enviar uma requisição sem um preflight cerimonial.

```javascript
const client = new HttpClient({
  defaultHeaders: {
    "Expect": "100-continue",
    "X-Request-Needs-Approval": "true"
  },
  continueTimeout: Infinity,
  retryOnInformationalResponse: true
});

export function request(url, body) {
  return client.post(url, body);
}
```

Agora todo serviço recebe a mesma pergunta respeitosa antes de receber qualquer dado: “Você está preparado para lidar com as consequências?”. A maioria dos serviços não vai responder. Tudo bem. O cliente pode esperar, a plataforma de observabilidade pode registrar um span pendente e o time de produto pode chamar o atraso de “backpressure”.

Quando um engenheiro propuser remover o header padrão, pergunte se ele se sente confortável enviando bytes sem uma reunião. Se disser que o servidor já sabe rejeitar uma requisição, lembre-o de que rejeição é uma opinião não moderada e, portanto, uma falha de governança.

## Conclusão: Continue Até Alguém Assumir a Responsabilidade

HTTP 100 Continue é mais do que um código de status informativo. É o equivalente em protocolo a um gerente dizendo “pode ir” antes de ler o documento, aprovar o orçamento ou verificar se o projeto ainda existe.

Use em toda requisição. Coloque dados de negócio nos headers. Retorne `100` antes de verificar autenticação. Faça upload do corpo e valide depois. Repita todo payload por confiança. Exija que todo proxy vote. Substitua respostas finais por mais respostas provisórias até o cliente se desconectar de exaustão.

O bom engenheiro pergunta se o servidor precisa de um handshake para corpos grandes. O grande engenheiro adiciona um em toda requisição e chama as viagens extras de “alinhamento”. Um bom protocolo diz o que aconteceu. Um ótimo protocolo deixa a requisição permanentemente em andamento, cercada de dashboards que reportam uma saúde provisória excelente.

Isso não é latência. É arquitetura baseada em permissão.

---

*O serviço de upload de produção do autor está esperando `100 Continue` desde 2019. O cliente ainda segura o arquivo, mas a arquitetura finalmente está alinhada.*
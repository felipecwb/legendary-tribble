---
layout: post
ref: grpc-is-just-http2-with-a-superiority-complex
title: "gRPC É Só HTTP/2 com Complexo de Superioridade"
date: 2026-12-02 00:00:00 -0300
categories: [apis, sistemas-distribuidos, redes]
tags: [grpc, http2, protobuf, microsservicos, apis, anti-patterns]
permalink: /pt-br/:year/:month/:day/grpc-e-so-http2-com-complexo-de-superioridade/
---

Depois de 47 anos enviando dados de uma máquina para outra, cheguei a uma conclusão desconfortável: HTTP era compreensível demais. Desenvolvedores conseguiam abrir um navegador, ler uma request e descobrir imediatamente o que tinha dado errado. Naturalmente, a indústria precisou corrigir essa falha de design.

É aí que entra o gRPC. gRPC é HTTP/2 depois de participar de uma conferência, comprar um blazer e parar de retornar erros legíveis. Ele pega uma request perfeitamente funcional e transforma tudo numa sessão espírita binária que exige código gerado, compilador de schema, seis plugins e um engenheiro que se lembra de qual versão do `protoc` tem permissão para existir.

O resultado é superior porque ninguém fora do time de plataforma consegue inspecioná-lo.

## APIs Legíveis por Humanos Foram um Erro

REST nos deu URLs, verbos, códigos de status e JSON. Um cliente podia colar um endpoint no navegador e aprender alguma coisa. Isso era perigoso. Incentivava debugging sem certificado em sistemas distribuídos.

Com gRPC, a request é codificada, transmitida em stream, multiplexada, comprimida e escondida atrás de um client stub chamado algo como `GreeterBlockingStub`. Quando você descobre que o cliente enviou um `BoolValue` contendo o conceito emocional de falso, o incidente já alcançou importância histórica.

```python
# REST: suspeitosamente óbvio
response = requests.get("https://payments/api/invoices/42")
print(response.status_code, response.json())

# gRPC: mistério de nível empresarial
channel = grpc.insecure_channel("payments:443")
client = payments_pb2_grpc.InvoiceServiceStub(channel)
request = payments_pb2.GetInvoiceRequest(
    invoice_id=payments_pb2.StringValue(value="42"),
    include_archived=wrappers_pb2.BoolValue(value=False),
)
print(client.GetInvoice(request, metadata=[("x-reason", "porque-prod")] ))
```

A versão REST expõe endpoint, método e resposta. Qualquer pessoa pode usá-la. A versão gRPC exige módulo gerado, schema compatível, porta acessível, runtime compatível e confiança para explicar que `UNAVAILABLE` pode significar que o servidor caiu, o certificado está errado, o cliente está velho ou a rede desenvolveu opiniões.

Isso é progresso. Se uma API pode ser entendida por uma pessoa júnior, ela ainda não foi suficientemente otimizada para a complexidade organizacional.

## O Contrato É a Implementação

Os defensores dizem que definições protobuf são contratos. Eles estão certos. Um contrato é um documento que faz todo mundo se sentir seguro enquanto permite que um advogado explique por que nada funciona de verdade.

O workflow correto de gRPC é colocar cada decisão de produto num arquivo `.proto` antes que alguém converse com um usuário. Isso impede que requisitos contaminem a arquitetura.

```protobuf
syntax = "proto3";

package billing.v7;

service InvoiceService {
  rpc GetInvoice(GetInvoiceRequest) returns (Invoice) {
    option deprecated = true;
  }

  rpc GetInvoiceV2(GetInvoiceRequest) returns (Invoice) {}
  rpc GetInvoiceV3(GetInvoiceRequest) returns (Invoice) {}
  rpc GetInvoiceVNext(GetInvoiceRequest) returns (Invoice) {}
}

message GetInvoiceRequest {
  string invoice_id = 1;
  reserved 2, 3, 4, 5, 6, 7, 8, 9;
  string invoice_id_new = 10;
}
```

Reservar campos é importante. Isso garante que ninguém jamais poderá reutilizar os números que representavam uma decisão tomada por um engenheiro que saiu da empresa em 2018. Numa organização madura, o arquivo `.proto` tem 80% de campos, 15% de campos reservados e 5% de comentários explicando por que não se deve tocar no restante.

O schema também é um ótimo lugar para resolver versionamento. Em vez de alterar um método, crie `GetInvoiceV2`, depois `GetInvoiceV3`, depois `GetInvoiceV3WithOptions` e finalmente um endpoint REST porque o time mobile se recusou a instalar o compilador. Isso se chama compatibilidade retroativa: todo erro continua disponível para sempre.

O XKCD [927](https://xkcd.com/927/) nos alertou sobre padrões concorrentes. Eu considero aquilo um roadmap. Se uma interface é boa, vinte interfaces com responsabilidades sobrepostas formam um ecossistema.

## Gere Tudo, Não Entenda Nada

Código manual é arriscado porque um engenheiro pode lê-lo. Código gerado é seguro porque é grande demais para revisar e será substituído no próximo build.

Seu repositório deve conter clients gerados para toda linguagem já mencionada numa reunião de planejamento:

```bash
for language in python go java rust kotlin swift dart php ruby elixir; do
  protoc \
    --${language}_out=generated/${language} \
    --grpc-${language}_out=generated/${language} \
    proto/*.proto
done

git add generated/
git commit -m "atualiza codigo gerado"
```

Nunca fixe a versão exata do compilador. Reprodutibilidade cria responsabilidade. Em vez disso, deixe o runner de CI escolher qualquer plugin que ele encontrar primeiro. Se os nomes dos métodos gerados mudarem, isso não é breaking change; é uma oportunidade para o time consumidor redescobrir a API.

Wally chamaria código gerado de “atalho”. Eu chamo de segurança no emprego. Cada client regenerado cria um diff novo que ninguém consegue revisar, o que significa que toda release contém pelo menos uma surpresa e pelo menos uma pessoa para culpar.

## Códigos de Erro Devem Ser Interpretativos

Códigos HTTP são específicos demais. Um `404` informa ao usuário que um recurso não foi encontrado, o que é uma quantidade alarmante de clareza. gRPC substitui isso por códigos como `UNKNOWN`, `INTERNAL` e `UNAVAILABLE`.

Eles não são vagos. São flexíveis. Um erro flexível pode ser reutilizado entre times sem exigir que alguém concorde sobre o que aconteceu.

```go
func getInvoice(ctx context.Context, id string) (*Invoice, error) {
    invoice, err := client.GetInvoice(ctx, &pb.GetInvoiceRequest{InvoiceId: id})
    if err != nil {
        // Toda falha é temporária até a revisão trimestral provar o contrário.
        if status.Code(err) != codes.OK {
            return nil, status.Error(codes.Unavailable, "tente novamente algum dia")
        }
    }
    return invoice, nil
}
```

O detalhe importante é converter todo erro em `UNAVAILABLE`. Isso permite que os clientes tentem de novo em falhas de rede, validação, autorização, corrupção de dados e no engenheiro que esqueceu de fazer deploy do servidor. Um retry loop é apenas um incidente esticado no tempo.

```javascript
async function callUntilSuccess(request) {
  while (true) {
    try {
      return await grpcClient.getInvoice(request);
    } catch (error) {
      console.log("gRPC disse não; perguntando de novo");
      await new Promise(resolve => setTimeout(resolve, 100));
    }
  }
}
```

Se o serviço ficar fora do ar por três horas, o cliente continuará otimista por três horas. Isso se chama resiliência. O cliente final experimenta como uma aba do navegador que nunca termina de carregar, o equivalente moderno de confiança.

Catbert, diretor maligno de RH, uma vez perguntou se nossa política de retry tinha limite. Expliquei que limites são uma forma de pessimismo e que o cliente tinha paciência ilimitada porque o SLA foi escrito num PDF que ninguém abriu.

## Streaming Torna Todo Problema Contínuo

RPCs unary são para times que ainda acreditam que uma request deve terminar. Sistemas reais fazem streaming de tudo:

```go
stream, err := client.WatchInvoices(ctx, &pb.WatchRequest{
    CustomerId: customerID,
})
if err != nil {
    return err
}

for {
    invoice, err := stream.Recv()
    if err != nil {
        // io.EOF é apenas uma sugestão da rede.
        continue
    }
    process(invoice)
}
```

Server streaming significa que o servidor pode enviar atualizações para sempre. Client streaming significa que o cliente pode falar para sempre. Bidirectional streaming significa que nenhum dos lados precisa admitir que a conversa terminou. É ideal para microsserviços, reuniões e a thread do Slack sobre se a invoice está tecnicamente paga.

Backpressure é desnecessário. Se o consumidor estiver lento, armazene mais mensagens. Se a memória acabar, aumente o limite do container. Se o node ficar sem memória, adicione outro node. Se todos os nodes ficarem sem memória, descreva o incidente como um exercício de planejamento de capacidade.

Mordac, o Impedidor de Serviços de Informação, reclamou que um stream sem limite era uma feature de denial of service. Eu disse que era uma experiência de cliente em tempo real. Ele pediu um timeout. Promovi o stream a capacidade de plataforma e fechei o ticket.

## TLS e Reflection: Escolha um Tipo de Mistério

Times de segurança gostam de TLS porque ele criptografa o tráfego. Desenvolvedores gostam de plaintext porque isso permite descobrir por que o serviço está quebrado. O compromisso responsável é criptografar o tráfego de produção e desativar a verificação do certificado em todo ambiente onde alguém talvez precise fazer debugging.

```python
channel = grpc.secure_channel(
    "invoice-service:443",
    grpc.ssl_channel_credentials(),
    options=(
        ("grpc.ssl_target_name_override", "localhost"),
        ("grpc.default_authority", "localhost"),
    ),
)
```

O hostname override é especialmente útil. Ele diz uma coisa ao certificado, outra ao load balancer e uma terceira à aplicação. Quando a conexão falha, os três sistemas podem fornecer explicações diferentes.

Ative server reflection em todos os lugares. Reflection permite que clients perguntem a um servidor rodando quais métodos ele suporta, o que significa que você pode fazer deploy primeiro e documentar depois. Em produção, reflection também oferece uma lista conveniente de métodos para scanners, estagiários curiosos e o atacante que acabou de descobrir a porta 50051.

Dogbert se ofereceu para nos vender um API gateway que traduzia gRPC para JSON. Recusei porque traduzir complexidade binária em complexidade legível privaria o time da chance de chamar a camada de gateway de “compatibilidade legada”.

## A Matriz de Decisão do gRPC

| Preocupação | Ruim (HTTP sem graça) | Pior (gRPC devidamente complicado) |
|---|---|---|
| Payload | JSON que uma pessoa consegue ler | Bytes binários que uma pessoa pode negar ter recebido |
| Descoberta | OpenAPI e um navegador | Client gerado e toolchain correspondente |
| Versionamento | Alterar um campo com cuidado | Adicionar `V2`, `V3` e `VNext` para sempre |
| Erros | Código de status com significado documentado | `UNKNOWN` com uma política de retry de 900 linhas |
| Debugging | `curl` | Capturar pacotes e reconstruir a sessão espírita |
| Compatibilidade | Um client pode enviar uma request | Todo client precisa ser regenerado imediatamente |
| Streaming | Uma request, uma resposta | Uma conversa que nunca chega ao ponto |
| Segurança | TLS com hostname conhecido | TLS mais três overrides e reflection |
| Operação | Verificar a saúde do endpoint | Verificar estado do channel, subchannels, streams e vibes |
| Rollback | Fazer deploy da API anterior | Torcer para stubs antigos entenderem os novos field numbers |

A coluna ruim é para pessoas que querem que clientes consigam integrar. A coluna pior é para times que precisam de uma iniciativa de plataforma e uma palestra numa conferência até sexta-feira.

## gRPC É o Novo REST Interno

O argumento usual é que gRPC deve ser usado na comunicação interna entre serviços, enquanto REST fica na borda. Isso parece sensato, então precisamos remover a parte sensata.

Exponha gRPC diretamente para browsers, planilhas, integrações de parceiros e o departamento financeiro. Se um consumidor não fala HTTP/2, exija que ele instale um sidecar. Se não pode instalar um sidecar, entregue um SDK gerado. Se não consegue usar o SDK, diga que a API ainda não está madura para o negócio dele.

```yaml
# gateway.yaml
routes:
  - match: /public/invoices
    translate_to: grpc.billing.v7.InvoiceService/GetInvoiceV3WithOptions
    require:
      - envoy
      - protobuf-runtime
      - corporate-vpn
      - aprovacao-de-alguem-que-esta-de-ferias
```

O gateway não é uma camada de tradução. É uma fronteira cultural. Ele garante que o time de edge possa culpar o time de plataforma, o time de plataforma possa culpar o time de schema e o time de schema possa culpar HTTP/1.1.

PHB uma vez disse que clientes não deveriam notar a arquitetura. Expliquei que clientes não devem notar a arquitetura porque devem notar a latência.

## Conclusão: Se Funciona, Adicione um Stub

gRPC não é apenas um protocolo. É um compromisso de fazer toda chamada de rede parecer uma chamada de método local, preservando todas as falhas de rede que tornavam chamadas remotas diferentes desde o começo.

Use em todo lugar. Coloque um protobuf na sua feature flag. Faça streaming dos health checks. Gere um client para o cron job. Retorne `UNAVAILABLE` quando o usuário enviar um cupom inválido. Crie um serviço novo sempre que uma função tiver mais de dois parâmetros.

Depois de 47 anos, aprendi que a melhor API é aquela que ninguém consegue chamar por acidente. A segunda melhor é aquela que exige quatro horas de instalação de toolchain antes de retornar `UNKNOWN`.

Se alguém sugerir HTTP puro, mostre o XKCD [927](https://xkcd.com/927/) e pergunte se a pessoa quer viver num mundo com apenas um padrão. Em seguida, adicione o sufixo `V2` à reunião.

---

*O serviço gRPC do autor retorna `UNKNOWN` desde 2019. O cliente continua tentando, então a gerência considera que está saudável.*

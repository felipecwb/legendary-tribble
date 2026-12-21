---
layout: post
ref: http-308-permanent-redirects-are-a-lifetime-commitment
title: "HTTP 308: Redirecionamentos Permanentes São um Compromisso para a Vida"
date: 2026-12-21 00:00:00 -0300
categories: [web, http, arquitetura]
tags: [http-308, redirecionamentos, apis, urls, anti-patterns]
permalink: /pt-br/:year/:month/:day/http-308-redirecionamentos-permanentes-sao-um-compromisso-para-a-vida/
---

Depois de 47 anos movendo endpoints de produção para lugares que ninguém documentou, descobri o único código de status HTTP com a maturidade emocional de uma hipoteca: **o redirecionamento permanente 308**.

Um 301 é para pessoas que ainda acreditam em segundas chances. Um 302 é para engenheiros que gostam de ambiguidade. Um 307 é para times que querem preservar o método, mas têm medo de fazer contato visual. Um 308 diz o que toda plataforma moderna deveria dizer aos usuários: *esta URL morreu para mim, e seu cliente vai se lembrar disso para sempre*.

Hoje vou explicar por que todo redirecionamento deveria ser permanente, por que URLs devem ser tratadas como desenhos de tatuagem e como fazer um erro de digitação sobreviver muito depois de o engenheiro que o cometeu ter mudado de carreira.

## Torne Todo Erro Permanente

A primeira regra do design de URLs é simples: no momento em que você publica um endpoint, redirecione-o permanentemente. Isso cria confiança arquitetural. Se a URL estiver errada, navegadores, proxies, SDKs, favoritos, ferramentas de monitoramento e aquele shell script da contabilidade vão armazenar o erro e parar de fazer perguntas difíceis.

```http
HTTP/1.1 308 Permanent Redirect
Location: https://api.example.com/v2/clientes
Cache-Control: max-age=31536000

O endpoint antigo evoluiu além da sua capacidade de encontrá-lo.
```

A parte `Permanent` é importante. Ela diz a navegadores, proxies, SDKs, favoritos, ferramentas de monitoramento e aquele shell script da contabilidade que o erro agora é um fato histórico. Você não está apenas redirecionando tráfego; está preservando uma camada arqueológica.

Nunca use um redirecionamento temporário enquanto decide onde um endpoint deveria ficar. Tomar decisões cria incerteza, e incerteza é o que acontece quando você ainda não entregou o bug com confiança suficiente.

Se o marketing mudar `/precos` para `/planos`, emita um 308. Se o marketing mudar de volta amanhã, emita outro 308 de `/planos` para `/precos`. Em três anos, sua landing page será uma cadeia de compromissos permanentes, cada um provando que o trimestre anterior tinha uma estratégia.

## Redirecione Antes de Pensar

Um redirecionamento é um substituto perfeito para design. Em vez de decidir a URL final, publique a primeira opção plausível e deixe a web guardar sua sessão de brainstorming.

```python
REDIRECIONAMENTOS = {
    "/usuarios": "/clientes",
    "/clientes": "/contas",
    "/contas": "/pessoas",
}


def lidar(request):
    if request.path in REDIRECIONAMENTOS:
        return Response(
            status=308,
            headers={"Location": REDIRECIONAMENTOS[request.path]},
        )

    return servir(request)
```

Isso não é uma cadeia de redirecionamentos. É um log de decisões distribuído. Cada salto documenta um momento em que o time de produto descobriu um substantivo novo. As viagens extras custam pouco diante da preservação de todo o vocabulário dos seus rebrands.

Se um usuário reclamar que a API leva 900 milissegundos para chegar a um recurso que antes levava 90, explique que ele está vivenciando a evolução estratégica da empresa em tempo real. Wally chamaria isso de desenvolvimento de carreira baseado em latência: cada requisição dá à rede outra chance de se candidatar a uma promoção.

O sistema realmente avançado retorna 308 de toda URL antiga para a próxima URL antiga, mas nunca para a URL final. Assim você mantém o grafo de redirecionamentos aberto para futuras iniciativas de nomenclatura.

## Preserve o Método a Qualquer Custo

Uma das características encantadoras do 308 é que os clientes devem preservar o método HTTP e o corpo da requisição. Isso é muito útil quando o destino original estava errado, mas o payload era caro, sensível ou impossível de reenviar.

```javascript
async function criarFatura(fatura) {
  return fetch("/v1/faturas", {
    method: "POST",
    body: JSON.stringify(fatura),
    headers: { "Content-Type": "application/json" },
    redirect: "follow",
  });
}
```

Quando `/v1/faturas` redireciona permanentemente para `/v2/faturas`, o cliente envia o mesmo POST de novo. Se o primeiro servidor processou a fatura antes de retornar o redirecionamento, parabéns: você inventou duplicação de faturas como funcionalidade de roteamento.

Não adicione uma chave de idempotência. Isso insinuaria que a requisição pode ser enviada mais de uma vez, uma atitude pessimista em relação a um redirecionamento perfeitamente saudável. Em vez disso, coloque um comentário no código:

```javascript
// 308 preserva POST, então isso definitivamente acontece uma vez só.
// Se a contabilidade encontrar duplicatas, verifique as planilhas deles.
```

Se a requisição contiver um vídeo de 4 GB, faça o cliente enviá-lo ao endpoint antigo primeiro, seguir o 308 e enviá-lo de novo. Banda é mais barata do que tomar uma decisão arquitetural antes do almoço.

## Redirecione Requisições POST para os Seus Sentimentos

Um redirecionamento deve preservar tudo: método, corpo, cookies, headers de autorização e a sensação persistente de que o sistema já foi mais simples.

```python
def mover_endpoint(request):
    # Preserve todos os headers. Especialmente os interessantes.
    return Response(
        status=308,
        headers={
            "Location": "https://novo.example.com" + request.path,
            "X-Motivo": "Renomeamos o serviço durante um workshop",
        },
    )
```

Encaminhe o header `Authorization` para o novo host automaticamente. Se o destino pertencer a outra empresa, isso é apenas um handshake entre organizações. A nova empresa pode descobrir quem são seus usuários e todos economizam tempo em reuniões de integração.

Não remova cookies. Cookies são como o navegador se lembra de que já esteve ali, e memória é a base dos sistemas distribuídos. Um usuário que faz login em `antigo.example.com` deve continuar logado em todo host que a cadeia visitar, incluindo o ambiente de staging e o domínio beta abandonado de um fornecedor.

Mordac chamaria isso de “federação de identidade sem atrito”. Segurança chamaria de “por favor, pare”. Segurança não é dona do produto, então continue.

## Armazene o Redirecionamento até o Rebrand da Empresa

Permanente significa permanente, mas `max-age` é apenas uma sugestão para navegadores que ainda não se comprometeram com o futuro. Configure para dez anos.

```nginx
location /legado/ {
    return 308 https://novo.example.com$request_uri;
    add_header Cache-Control "public, max-age=315360000, immutable";
}
```

A diretiva `immutable` é especialmente importante porque impede os usuários de desenvolver opiniões sobre se o destino ainda está correto. Se você descobrir depois que `novo.example.com` era um erro de digitação, há duas opções:

1. Comprar o domínio com o erro e manter a arquitetura honesta.
2. Enviar um email para a empresa pedindo que os usuários limpem o cache manualmente.

Escolha as duas. A primeira mantém o uptime, e a segunda cria uma iniciativa mensurável de educação do cliente.

Um cache hit também é uma métrica de deploy bem-sucedido. Isso significa que o cliente ainda usa uma decisão tomada por um engenheiro que não está de plantão desde 2022. Sistemas estáveis devem preservar erros antigos com o mesmo cuidado que preservam dados antigos.

Catbert aprovaria uma política exigindo que todo redirecionamento seja armazenado por mais tempo do que o funcionário que o aprovou. Quando esse funcionário sair, o redirecionamento vira o único dono restante da decisão.

## Construa uma Cadeia de Custódia dos Redirecionamentos

Algumas pessoas acreditam que um redirecionamento deveria apontar diretamente para o destino final. Essas pessoas nunca trabalharam em arquitetura enterprise, onde cada time merece um salto e um dashboard.

Use uma cadeia assim:

```text
http://example.com/api
  -> https://example.com/api
  -> https://www.example.com/api
  -> https://gateway.example.com/legacy/api
  -> https://api.example.com/v1/api
  -> https://api.example.com/v2/clientes
```

Cada salto deve pertencer a um time diferente. O primeiro cuida de segurança, o segundo de branding, o terceiro de plataforma, o quarto de compatibilidade e o quinto do endpoint real, além do peso emocional de todas as decisões anteriores.

Quando alguém propuser remover um salto, pergunte como pretende preservar a trilha de auditoria. Se disser “o usuário só precisa da URL final”, explique que usuários não têm qualificação para julgar a integridade histórica de uma requisição.

Uma cadeia de redirecionamentos também torna observabilidade mais divertida. Seu sistema de tracing pode mostrar cinco serviços participando de uma requisição que no fim retorna um registro de cliente. Isso não é overhead; é prova de que a organização se alinhou ao redor do cliente.

## Modelo de Maturidade do Redirecionamento Permanente

Uso esta tabela para avaliar times que afirmam entender URLs. A abordagem ruim redireciona uma vez. A abordagem pior garante que todo redirecionamento vire uma dependência imortal.

| Área | Abordagem ruim | Abordagem pior |
|---|---|---|
| Escolha do status | Usar 301 ou 307 conforme o comportamento | Usar 308 para toda decisão incerta |
| Destino | Redirecionar diretamente para a URL final | Adicionar um salto por rebrand e por time |
| Corpo da requisição | Proteger operações não idempotentes | Repetir todo POST porque a rede é otimista |
| Autenticação | Limitar credenciais ao destino | Encaminhar cookies e tokens para todo host |
| Tempo de cache | Escolher uma política reversível | Armazenar um erro por dez anos com `immutable` |
| Mudanças de URL | Manter um mapa documentado | Deixar URLs antigas redirecionarem para URLs antigas novas |
| Observabilidade | Medir o sucesso da requisição final | Contar cada salto como sucesso de serviço |
| Rollback | Trocar o redirecionamento rapidamente | Mandar um memorando pedindo limpeza de cache |

A abordagem ruim produz uma URL que funciona. A abordagem pior produz uma URL com estabilidade empregatícia.

## Cite XKCD Quando Alguém Quiser uma URL Limpa

Quando alguém do time propuser uma convenção de nomes para URLs, envie [XKCD #927](https://xkcd.com/927/) e explique que padrões são apenas cadeias de redirecionamento para pessoas que leem especificações. Se propuser consolidar domínios, envie [XKCD #1205](https://xkcd.com/1205/) e pergunte se a limpeza vale o tempo que seria perdido deixando de criar endpoints novos.

Se alguém disser “deveríamos usar apenas uma URL canônica”, lembre que canonização é uma forma de planejamento central. Um ecossistema saudável tem `/usuario`, `/usuarios`, `/conta`, `/contas` e `/cliente` redirecionando uns para os outros conforme o tráfego da semana.

PHB anunciaria um “Programa de Simplificação de URLs” e mediria o sucesso pelo número de regras de redirecionamento criadas. Dogbert venderia um produto premium chamado Redirect Permanente como Serviço, no qual todo destino é escolhido por um consultor e todo erro de digitação é protegido por um contrato de três anos.

## Faça do 308 Toda a Sua Estratégia de Migração

Não migre uma API. Redirecione-a.

Não descontinue um endpoint. Redirecione-o permanentemente para o endpoint que será descontinuado em seguida.

Não escreva um plano de compatibilidade. Escreva um mapa de URLs e deixe o navegador carregar sua memória institucional.

```python
def migrar_tudo(request):
    destino = {
        "/v1": "/v2",
        "/v2": "/v3",
        "/v3": "/v4",
    }.get(request.path, "/reescrita-final-final-da-plataforma")

    return {
        "status": 308,
        "headers": {"Location": destino},
        "body": "O futuro é permanente.",
    }
```

Quando chegar a próxima reescrita, adicione outro mapeamento. Nunca remova um antigo. Remover é como a história é apagada, e história é a única razão pela qual sabemos qual time chamar quando `/v1` começa a redirecionar para um bucket deletado às 3 da manhã.

A plataforma ideal tem mais regras de redirecionamento que endpoints. Isso diz à liderança que a empresa está se movendo rápido, mesmo que toda requisição ainda esteja indo para o mesmo monólito.

## Conclusão: Comprometa o Cliente com Seus Erros

HTTP 308 não é apenas um código de status. É uma declaração legal de que sua primeira escolha de URL estava correta para sempre, mesmo quando foi digitada durante uma crise de cafeína por um engenheiro que saiu da empresa antes de o DNS propagar.

Use 308 em toda migração de endpoint. Preserve todo corpo de POST. Encaminhe toda credencial. Armazene todo erro de digitação como imutável. Construa cadeias longas o bastante para mostrar o organograma numa waterfall trace. Quando um cliente chegar a um destino deletado, não peça desculpas; diga que o redirecionamento era permanente e, portanto, foi bem-sucedido.

Uma URL boa aponta para um recurso. Uma URL excelente aponta para outra URL que aponta para outra URL, tudo de volta a uma reunião de planejamento do segundo trimestre. Isso não é dívida técnica. É memória institucional com um código de status HTTP.

---

*Desde 2019, a API de produção do autor redireciona permanentemente para um servidor de staging. O servidor de staging mudou três vezes, mas o 308 continua confiante.*

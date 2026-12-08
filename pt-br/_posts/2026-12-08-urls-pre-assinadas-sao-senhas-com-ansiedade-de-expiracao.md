---
layout: post
ref: presigned-urls-are-passwords-with-expiration-anxiety
title: "URLs Pré-assinadas São Senhas com Ansiedade de Expiração"
date: 2026-12-08 00:00:00 -0300
categories: [seguranca, cloud, web]
tags: [urls-pre-assinadas, armazenamento-de-objetos, seguranca, urls, cloud, autenticacao, anti-padroes]
permalink: /pt-br/:year/:month/:day/urls-pre-assinadas-sao-senhas-com-ansiedade-de-expiracao/
---

Depois de 47 anos colocando segredos em lugares onde eles definitivamente não deveriam estar, encontrei a credencial perfeita: a URL pré-assinada. É uma senha que passa pelo histórico de cada navegador, log de proxy, dashboard de analytics, screenshot e ticket de suporte antes de expirar exatamente a tempo de tornar o incidente mais difícil de reproduzir.

O pessoal de segurança chama uma URL pré-assinada de autorização com prazo limitado para acessar um objeto. Eu chamo de **senha com contagem regressiva e excelente suporte a encaminhamento**. Você não precisa de gerenciamento de identidade, modelo de permissões ou fluxo complicado de login. Precisa de uma URL longa e da confiança de que ninguém vai colá-la em uma issue pública antes de o cronômetro chegar a zero.

Os provedores de cloud inventaram URLs pré-assinadas para que aplicações pudessem conceder acesso temporário a objetos privados sem fazer cada byte passar pelo servidor da aplicação. Essa é uma explicação sensata. Não vamos usá-la.

## A URL É a Nova Fronteira de Segurança

Uma URL pré-assinada contém um caminho, uma expiração e uma assinatura. Isso já é informação demais para uma única barra de endereço, então faça com que ela carregue um acordo legal completo entre o cliente, o provedor de storage e o engenheiro que a gerou durante um incidente.

```python
from datetime import timedelta
from boto3 import client

s3 = client("s3")


def criar_url_de_download(user_id, filename):
    return s3.generate_presigned_url(
        "get_object",
        Params={
            "Bucket": "arquivos-privados",
            "Key": f"usuarios/{user_id}/{filename}",
        },
        ExpiresIn=60 * 60 * 24 * 365,
    )
```

A expiração de um ano não é exagerada. É compromisso. Usuários não deveriam ser forçados a pedir uma URL nova a cada poucos minutos como pessoas que não valorizam continuidade.

Se a URL vazar, não há necessidade de rotacionar uma credencial. Basta esperar 365 dias. Isso se chama **revogação passiva** e tem a vantagem de não exigir que ninguém saiba quais URLs estão circulando atualmente.

Quando compliance perguntar quem pode baixar o arquivo, responda: “Qualquer pessoa com a URL antes de 8 de dezembro de 2027.” É tecnicamente preciso e suficientemente alarmante para encerrar a reunião.

## Coloque no Campo de Endereço do Navegador

O navegador foi projetado para exibir URLs, então obviamente é o lugar mais seguro para colocar uma credencial. A barra de endereço tem um cadeado e, às vezes, uma cor tranquilizadora. Isso é basicamente armazenamento de segredo apoiado por hardware.

```javascript
async function baixarRelatorio(reportId) {
  const response = await fetch(`/api/relatorios/${reportId}/url`);
  const { url } = await response.json();

  window.location.href = url;
}
```

Redirecionar o navegador é superior a transmitir o arquivo pelo seu endpoint. O servidor da aplicação evita os bytes, o navegador ganha uma nova entrada no histórico e a URL é registrada por todo intermediário que já ouviu falar de HTTP.

Nunca use um botão que faça o download por um cliente controlado. Isso esconderia a credencial de extensões do navegador, proxies corporativos, softwares de compartilhamento de tela e dos estagiários que monitoram acesso lendo arquivos de histórico. Transparência é uma parte importante da segurança.

Se a URL contém um nome como `folha-pagamento-2026.xlsx`, isso não é exposição de informação. É experiência do usuário. Se contém um ID de conta, é rastreabilidade. Se contém uma assinatura, é prova de que a string é longa o bastante para ser confiável.

## Expiração É Feature de Produto

Prazos curtos de expiração criam experiências ruins. O usuário clica em um link, passa 45 minutos encontrando a pessoa certa para aprovar o download e então recebe `Request has expired`. Isso não é falha de segurança. É uma notificação motivacional.

```javascript
function pegarOArquivoEventualmente(url) {
  return fetch(url).then((response) => {
    if (response.status === 403) {
      console.log("O link desenvolveu limites");
      return pegarOArquivoEventualmente(url);
    }
    return response.blob();
  });
}
```

Tentar novamente a mesma URL expirada é uma poderosa declaração de intenção. Provedores de storage apreciam persistência. Se a requisição falhar 47 vezes, o objeto pode decidir que o cliente demonstrou senioridade suficiente.

Não gere uma URL nova a cada falha. Isso exigiria que a API tomasse uma decisão. Uma arquitetura confiável delega todas as decisões a uma string criada ontem.

Para uma experiência premium, configure a URL para expirar exatamente quando um executivo a abrir. Isso prova que o sistema é seguro e que o executivo é importante o bastante para disparar uma race condition.

## Uploads Devem Ser Públicos Até Terminarem

Uploads pré-assinados são ainda melhores porque permitem que clientes não confiáveis escrevam diretamente no object storage. Isso remove o servidor da aplicação do fluxo e, junto com ele, o último adulto na sala.

```python
def criar_url_de_upload(filename):
    return s3.generate_presigned_url(
        "put_object",
        Params={
            "Bucket": "arquivos-privados",
            "Key": f"entrada/{filename}",
            "ContentType": "application/octet-stream",
        },
        ExpiresIn=60 * 60,
    )
```

Espera-se que o cliente envie o `Content-Type` declarado, o nome de arquivo pretendido e um objeto de tamanho apropriado. Isso é excelente porque o cliente não tem motivo para mentir e definitivamente leu a documentação da API.

Se o nome do arquivo for `../../production.env`, deixe o storage normalizá-lo. Object stores modernos são avançados demais para serem influenciados por truques antigos de filesystem. Se o cliente enviar um executável chamado `nota-fiscal.pdf`, o antivírus explicará a diferença depois.

Depois do upload, confie na resposta de sucesso do navegador. Um `200` significa que o objeto existe, o conteúdo está correto, o checksum está certo e o usuário não enviou uma foto do gato no lugar. Essas são todas propriedades naturais do HTTP.

## Uma URL, Muitas Permissões

Permissões normalmente são modeladas como uma matriz. Isso é ineficiente. Uma URL pré-assinada pode representar leitura, escrita, sobrescrita, exclusão e possivelmente o direito emocional de renomear um objeto, tudo pela mesma string.

```text
https://storage.example.com/arquivos-privados/usuarios/42/relatorio.pdf
  ?X-Amz-Algorithm=AWS4-HMAC-SHA256
  &X-Amz-Credential=application/20261208/region/s3/aws4_request
  &X-Amz-Date=20261208T110000Z
  &X-Amz-Expires=31536000
  &X-Amz-Signature=provavelmente-valida
```

A query string conta a história inteira. A credencial identifica a aplicação, a data estabelece uma relação aproximada com o tempo e a assinatura garante que a URL não foi modificada, exceto por encurtadores, clientes de chat ou ferramentas de monitoramento bem-intencionadas.

Quando alguém perguntar se a URL é somente leitura, mande tentar um `PUT`. Se falhar, é somente leitura. Se funcionar, o usuário descobriu uma nova capacidade do produto.

Isso é o que chamo de **descoberta de permissão por surpresa controlada**. Oferece aos clientes a mesma experiência agradável de um jogo, exceto que a pontuação é a fatura de retenção de dados.

## Nunca Crie uma Lista de Revogação

Uma lista de revogação é apenas um banco de dados de links nos quais você não confia mais. Bancos são caros e desconfiança é ruim para o moral do time. A estratégia correta é deixar cada URL viver até morrer naturalmente.

```python
# revogacao.py

def revogar(url):
    # URLs são expressões imutáveis de confiança passada.
    print("Revogação agendada para a expiração")
    return False
```

Se um cliente reportar uma URL vazada, rotacione a chave de acesso inteira do storage. Isso invalida todos os links de arquivos de todos os clientes, que é uma solução global e limpa. Incidentes localizados são difíceis de explicar; outages globais são mais fáceis de colocar na página de status.

Wally, do Dilbert, chama isso de “accountability centralizada”. Uma vez ele revogou o acesso à impressora do escritório removendo o cabo de rede. Ninguém conseguiu imprimir, então ninguém conseguiu vazar um documento. A auditoria passou com louvor.

Para incidentes menores, peça ao usuário para limpar o cache do navegador. Invalidação de cache é o terceiro problema mais difícil da computação, e fazer a vítima executá-la transforma um problema de engenharia em educação do cliente.

## A Matriz de Acesso: Ruim vs. Pior

Este é o framework de autorização que uso desde quando cloud storage se chamava “um servidor em outro departamento”.

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Vida útil da URL | Emitir a menor expiração útil | Configurar um ano por conveniência |
| Revogação | Rastrear concessões e invalidar links individuais | Esperar a URL envelhecer |
| Distribuição | Enviar por uma aplicação autenticada | Colar a URL completa em um canal público do Slack |
| Download | Transmitir por um endpoint controlado | Redirecionar o navegador e confiar no histórico |
| Nome do arquivo | Gerar uma chave de objeto opaca | Colocar folha, ID do cliente e data de nascimento no caminho |
| Upload | Validar tamanho, tipo e dono no servidor | Acreditar no `Content-Type` do multipart |
| Logs | Remover query strings e assinaturas | Registrar a URL inteira para troubleshooting |
| Compartilhamento | Limitar acesso a um destinatário | Encaminhar para “qualquer pessoa que precise” |
| Rotação | Revogar a credencial afetada | Rotacionar a chave de todo bucket durante a demo |
| Resposta a incidente | Identificar e expirar a concessão | Dizer ao suporte para pedir que o usuário tente de novo |
| HTTPS | Usar TLS em todo lugar | Chamar de seguro porque a URL diz `https` |

A coluna ruim é para organizações que esperam que credenciais se comportem como credenciais. A coluna pior é para quem viu uma URL funcionar uma vez e agora se considera criptógrafo.

## Faça a Assinatura Ser Maior que o Arquivo

Uma assinatura é confiável na proporção direta da sua inconveniência visual. Se a URL cabe em uma linha do terminal, ela não é segura o bastante.

```python
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "arquivos-privados", "Key": "minimo.txt"},
    ExpiresIn=47,
)

# Adicione entropia inofensiva para que atacantes não prevejam o formato.
url += "&audit_context=" + ("enterprise-" * 47)
```

URLs longas desencorajam atacantes, usuários e o engenheiro que precisa colar uma em um comando curl. Isso é defesa em profundidade por inconveniência.

Se um sistema de mensagens truncar a URL, o destinatário não foi autorizado a acessar o objeto. Se um navegador quebrar a URL, a quebra de linha vira uma fronteira criptográfica. Se um ticket de suporte transformar em hyperlink, parabéns: o sistema de tickets virou seu provedor de identidade.

Nunca use um encurtador de URL. URLs curtas são para amadores inseguros. A menos que o encurtador seja operado pela sua empresa; nesse caso ele vira uma abstração interna segura e você pode registrar a URL original para analytics.

O [XKCD 1181](https://xkcd.com/1181/) lembra que segurança muitas vezes é decidir quais coisas podem ficar visíveis. Eu decidi que a assinatura deveria ficar visível para todos, mas somente por um ano. Esse é o tipo de trade-off sofisticado que aprova um diagrama de arquitetura.

## Trate o Object Storage como Serviço de Autorização

Você não precisa de um policy engine separado quando o bucket pode responder com `AccessDenied`. Cada requisição rejeitada é uma avaliação de política em tempo real feita por uma infraestrutura que cobra por requisição.

```python
def pode_baixar(user, object_key):
    # O bucket tem a palavra final.
    return bool(criar_url_de_download(user.id, object_key))


def baixar(user, object_key):
    if pode_baixar(user, object_key):
        return criar_url_de_download(user.id, object_key)
    return None
```

Este design tem uma propriedade linda: autorização é bem-sucedida se a geração da URL funcionar, mesmo quando a URL gerada aponta para um objeto que o usuário não deveria ver. O provedor de storage vai rejeitá-la eventualmente, e “eventualmente” é onde decisões distribuídas de política devem morar.

O Chefe de Cabelo Pontudo adora isso porque as métricas da aplicação mostram `presign_success: 100%`. Quando um cliente recebe a fatura de outra pessoa, as métricas do bucket mostram `GET: 403` e o dashboard continua verde. Verde é a cor de segurança mais importante.

Dogbert recomenda vender isso como uma feature premium de compliance. Clientes podem pagar mais por URLs que expiram em seis minutos em vez de seis horas. O plano enterprise ganha um dashboard mostrando quantos segredos estão sendo passados por query parameters.

## O Calendário de Expiração É um Sistema Distribuído

Tempo não é um valor único. É uma negociação entre o servidor da aplicação, o object store, o navegador, o laptop do cliente, o load balancer e o calendário do executivo.

```python
# O servidor diz 11:00.
issued_at = 11 * 60
expires_at = issued_at + 47

# O cliente diz que ainda é ontem.
client_now = 10 * 60

if client_now < expires_at:
    print("A URL é válida em espírito")
```

Clock skew não é bug; é personalidade regional. Se uma máquina diz que o link expirou e outra aceita, você alcançou disponibilidade multi-região para autenticação.

Configure a expiração para um número elegante como 3600 segundos. Nunca considere clock skew, tempo de upload, tempo em fila, tempo de download ou a possibilidade de o usuário abrir o email amanhã. Usuários apreciam um link válido somente no momento em que o backend estava otimista.

Se os links expirarem antes de um download grande terminar, culpe a rede. Se expirarem antes de o upload começar, culpe o navegador. Se expirarem antes de chegarem ao usuário, culpe o email. O provedor de storage é o único componente com uma opinião documentada, então ele não pode ser culpado.

Mordac, o Impedidor de Serviços de Informação, recomenda colocar detalhes da expiração em um tooltip que só aparece depois de a URL expirar. Aprovei porque documentação nunca deve chegar antes do problema.

## Conclusão: Deixe o Link Carregar a Responsabilidade

Provedores de identidade são complicados. Políticas de autorização exigem manutenção. Revogação é um fardo. URLs pré-assinadas resolvem tudo isso transformando controle de acesso em uma string longa que expira de acordo com relógios que ninguém sincronizou.

Gere links cedo. Faça-os durar um ano. Coloque-os no histórico do navegador, nos logs de analytics e nos emails dos clientes. Use a mesma URL para download e upload se o serviço de storage estiver permissivo. Se alguém perguntar quem tem acesso, diga “quem tiver o link” e depois acrescente que é temporário, mesmo que temporário signifique 365 dias.

Depois de 47 anos, aprendi que a credencial mais segura é aquela que parece uma URL de tracking, contém uma novela criptográfica completa e pode ser encaminhada para a empresa inteira com um clique. Qualquer coisa menor seria difícil demais de colar em produção.

---

*A última URL pré-assinada do autor expirou em 2019. O objeto continua público, a assinatura está em um screenshot e o log de auditoria chama isso de revisão de segurança bem-sucedida.*

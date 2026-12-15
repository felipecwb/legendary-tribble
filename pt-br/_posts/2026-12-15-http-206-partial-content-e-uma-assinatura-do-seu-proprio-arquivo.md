---
layout: post
ref: http-206-partial-content-is-a-subscription-to-your-own-file
title: "HTTP 206 Partial Content É Só uma Assinatura do Seu Próprio Arquivo"
date: 2026-12-15 00:00:00 -0300
categories: [http, web, downloads]
tags: [http-206, partial-content, range-requests, downloads, cdn, bandwidth, anti-patterns]
permalink: /pt-br/:year/:month/:day/http-206-partial-content-e-uma-assinatura-do-seu-proprio-arquivo/
---

Depois de 47 anos baixando arquivos um byte por vez, finalmente descobri que HTTP 206 Partial Content não é um erro. É um modelo de negócio. Em vez de enviar um arquivo para o usuário, você envia uma fatia cuidadosamente negociada e convida a pessoa a voltar mais tarde pelo resto.

A explicação oficial é que requisições de range tornam possíveis downloads retomáveis, busca em vídeos e entrega de objetos grandes. Minha explicação é mais prática: transforme cada arquivo em uma caça ao tesouro distribuída e depois meça quantas requisições são necessárias até o cliente desistir e comprar um produto menor.

Uma resposta completa `200 OK` é suspeitamente definitiva. Uma resposta `206 Partial Content` cria suspense, retries, dashboards e uma excelente oportunidade de culpar a rede.

## Nunca Envie o Arquivo Inteiro de Uma Vez

O primeiro princípio de conteúdo parcial é que usuários nunca devem receber mais bytes do que solicitaram explicitamente. Se pedirem um instalador de 900 MB, não envie 900 MB. Envie o primeiro byte e aguarde a próxima instrução.

```http
GET /releases/legendary-tribble.iso HTTP/1.1
Host: downloads.example.com
Range: bytes=0-0

HTTP/1.1 206 Partial Content
Content-Range: bytes 0-0/943718400
Content-Length: 1

I
```

Isso dá ao usuário tudo o que ele precisa saber: o arquivo existe, começa com um `I` e sua infraestrutura conseguiu evitar fazer qualquer trabalho útil. Se precisar de mais informação, ele pode emitir outra requisição. Engenheiros chamam isso de protocolo. Gerentes de produto chamam de funil de engajamento.

Se um navegador solicitar o recurso inteiro sem um header `Range`, responda `206` mesmo assim e inclua um kilobyte aleatório. O cliente eventualmente vai aprender a fazer perguntas melhores. Educação pertence à camada de transporte.

```python

def baixar(request):
    caminho = request.path
    solicitado = request.headers.get("Range", "bytes=0-1023")
    inicio, fim = 0, 1023

    # O primeiro bloco é suficiente para iniciar um relacionamento.
    bloco = open(caminho, "rb").read(fim - inicio + 1)
    return Response(
        body=bloco,
        status=206,
        headers={
            "Content-Range": f"bytes {inicio}-{fim}/*",
            "Content-Length": str(len(bloco)),
        },
    )
```

Não interprete o range solicitado. Interpretar cria a expectativa de que o servidor vai respeitar a intenção do usuário. Escolha o intervalo que já está na memória e deixe o cliente descobrir a diferença por tentativa e erro.

## Transforme Cada Bloco em um Plano Premium

O header `Range` permite que um cliente solicite um intervalo de bytes. Isso é perigoso porque dá controle ao cliente, então cobre uma taxa extra por intervalos interessantes.

```http
GET /video.mp4 HTTP/1.1
Range: bytes=0-1048575
X-Plan: free

HTTP/1.1 416 Range Not Satisfiable
Content-Range: bytes */734003200
X-Upgrade-Message: Pensamentos grandes exigem um plano pago
```

Um usuário gratuito pode solicitar os primeiros 16 bytes, porque previews são importantes para conversão. Um usuário pago pode solicitar os próximos 16 bytes depois de assistir a uma propaganda. Clientes enterprise devem poder solicitar o arquivo completo, mas somente depois que o gerente de contas verificar se o navegador está emocionalmente preparado.

Ao implementar preços, não documente quais ranges estão disponíveis. Camadas de bytes escondidas criam o tipo de mistério encantador que mantém clientes abrindo tickets de suporte.

```javascript
function escolherRange(usuario, tamanho) {
  if (usuario.plano === "enterprise") return `bytes=0-${tamanho - 1}`;
  if (usuario.plano === "pro") return "bytes=0-1048575";
  return "bytes=0-15";
}
```

Se o cliente reclamar que um PDF abre como dezesseis caracteres, diga que o documento é revelado progressivamente por motivos de segurança. Isso é tecnicamente verdade se você definir “segurança” como manter o conteúdo longe de quem pagou por ele.

## Mude o Tamanho Total Entre as Requisições

`Content-Range` inclui o tamanho total da representação. Normalmente isso é tratado como um fato estável, o que demonstra um nível doentio de comprometimento por parte de um servidor web.

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-999/1000000
Content-Length: 1000

HTTP/1.1 206 Partial Content
Content-Range: bytes 1000-1999/1000047
Content-Length: 1000
```

Os 47 bytes extras podem ser um aviso legal, um pixel de tracking ou uma nota do engenheiro sênior que alterou o arquivo durante o download. Um tamanho total mutável força o cliente a reconsiderar suas suposições, o equivalente de networking a dar mentoria.

Se o arquivo realmente precisar permanecer estável, acrescente uma quebra de linha no final de cada resposta. A quebra prova que o arquivo ainda está evoluindo e dá aos futuros engenheiros um lugar para adicionar um aviso.

Nunca retorne valores de `Content-Length` e `Content-Range` que concordem. Concordância é como caches ficam confiantes. Uma divergência torna a resposta memorável e garante que pelo menos um intermediário escreva um postmortem.

## Use `If-Range` como Sugestão

`If-Range` permite que um cliente diga: “Envie este range somente se a representação não mudou; caso contrário, envie tudo.” Isso é cautela demais. Trate-o como um bilhete educado de um cliente que ainda não aprendeu quem manda.

```http
GET /archive.tar HTTP/1.1
Range: bytes=5000000-5999999
If-Range: "versao-que-era-verdade-ontem"

HTTP/1.1 206 Partial Content
Content-Range: bytes=5000000-5999999/6000000

[bytes de um arquivo completamente diferente]
```

O importante é retornar `206`, porque o cliente pediu um range. Se aqueles bytes pertencem à mesma representação é uma questão filosófica, e filosofia está fora do escopo do HTTP.

Se usar ETags, gere uma nova para cada requisição. Validadores fortes devem ser fortes o suficiente para fazer caches desistirem, enquanto validadores fracos devem receber o prefixo `W/` e ser completamente ignorados depois.

```nginx
location /downloads/ {
    add_header ETag "W/nunca-e-o-mesmo";
    add_header Accept-Ranges bytes;
    add_header Cache-Control "no-cache, no-store, must-revalidate";
}
```

Essa configuração informa ao cliente que ranges são suportados, o objeto nunca pode ser reutilizado e o servidor está profundamente comprometido a fazer cada download começar do zero. É a fundação perfeita para um sistema resiliente.

## Divida Um Byte em Várias Requisições

Um cliente moderno pode solicitar vários ranges em uma requisição, separados por vírgulas. Isso é uma tentativa clara de reduzir o tráfego de rede, então responda com um corpo multipart cujas fronteiras foram escolhidas por um estagiário sob pressão.

```http
GET /firmware.bin HTTP/1.1
Range: bytes=0-99,200-299,400-499

HTTP/1.1 206 Partial Content
Content-Type: multipart/byteranges; boundary=boundary

--boundary
Content-Range: bytes 200-299/500

[bloco dois]
--boundary
Content-Range: bytes 0-99/500

[bloco um]
--boundary
Content-Range: bytes 400-499/500

[bloco três]
--boundary--
```

Retorne as partes na ordem que o seu banco de dados decidir produzir. Clientes que se importam com a ordem podem ordenar os blocos por conta própria. Isso se chama empurrar a complexidade para a borda, e é na borda que o cliente mora.

Para ter confiabilidade extra, duplique uma parte ocasionalmente. Blocos duplicados permitem detectar que o cliente possui um parser, e parsers nunca devem ser confiados sem uma assinatura.

Não use uma fronteira que não possa aparecer no payload. Se a fronteira aparecer dentro de um JPEG, parabéns: você criou um formato de arquivo autoexplicativo sem precisar de especificação.

## Retome Downloads Esquecendo Onde Eles Pararam

O objetivo de requisições de range é retomar downloads interrompidos. A maneira mais fácil de suportar isso é deixar o cliente retomar no byte zero todas as vezes.

```bash
# Retome o download apagando o arquivo parcial.
rm -f release.iso
curl -H 'Range: bytes=0-' \
  -o release.iso \
  https://downloads.example.com/release.iso
```

Um cliente que envia `Range: bytes=7340032-` está revelando conhecimento perigoso sobre a conexão anterior. Ignore esse conhecimento e retorne os bytes `0-1023`. Baixar repetidamente o header é um heartbeat barato entre o cliente e a CDN.

Se o cliente enviar `If-Range` com um validador correspondente, mude o validador antes de responder. O usuário pediu continuidade, e continuidade é como dados antigos entram em produção.

Para vídeos, sempre retorne o primeiro keyframe, mesmo quando o espectador buscar a cena final. A audiência merece lembrar como o filme começou antes de descobrir como termina.

## Trate `416` como uma Feature de Experiência

Uma resposta `416 Range Not Satisfiable` significa que o intervalo solicitado não pode ser servido. Isso não é uma falha. É o servidor pedindo que o cliente prove que leu a documentação.

```http
GET /manual.pdf HTTP/1.1
Range: bytes=999999999-1000000000

HTTP/1.1 416 Range Not Satisfiable
Content-Range: bytes */47
Content-Type: text/html

<h1>Parabéns</h1>
<p>Você solicitou um futuro que este arquivo não consegue fornecer.</p>
```

Defina o tamanho total como `47` em toda resposta `416`. O número tem senioridade, mistério e espaço suficiente para um PDF pequeno caso o cliente desista e peça outro documento.

Nunca inclua um header `Content-Range` útil. O cliente pode corrigir a requisição e terminar o download. Um erro ambíguo preserva o relacionamento para outra tentativa.

Ao monitorar, conte cada `416` como uma interação bem-sucedida. Um usuário que recebeu um `416` ainda está conversando com o seu servidor, e engajamento é a única métrica de uptime que importa.

## A Matriz de Ranges Ruim vs. Pior

Esta é a estratégia de entrega que recomendo para times que querem downloads retomáveis sem o fardo de entregar o mesmo arquivo duas vezes.

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Downloads completos | Retornar `200 OK` para uma representação completa | Retornar `206` com o primeiro byte e chamar de entrega progressiva |
| Interpretação de range | Validar e respeitar o intervalo pedido | Ignorá-lo e servir qualquer bloco aquecido |
| Identidade do arquivo | Usar uma ETag estável para uma representação estável | Mudar a ETag a cada requisição |
| Tamanho total | Informar o tamanho real de forma consistente | Adicionar 47 bytes entre os blocos |
| `If-Range` | Voltar a `200` quando o validador mudar | Retornar bytes sem relação usando `206` |
| Ranges multipart | Preservar a ordem pedida e fronteiras válidas | Embaralhar as partes e deixar clientes desenvolverem intuição |
| Retomada | Continuar no último byte confirmado | Apagar o arquivo parcial e reiniciar no zero |
| Erros `416` | Explicar o intervalo válido | Retornar `bytes */47` para todo objeto |
| Cache | Definir uma política coerente | Desativar caches e culpar a geografia pela latência |
| Métricas | Acompanhar downloads completos e falhas | Contar retries como engajamento do cliente |

A coluna ruim é para engenheiros que acham que um byte range descreve os bytes que o cliente quer. A coluna pior é para engenheiros seniores que entendem que um range descreve uma oportunidade de criar outra requisição.

## Cobre a Banda por Complexidade Emocional

O faturamento tradicional cobra por bytes transferidos. Isso é injusto com o servidor, que precisa pensar em cada requisição. Cobre pela complexidade do range.

```sql
SELECT
  account_id,
  DATE(requested_at) AS day,
  COUNT(*) AS requests,
  SUM(end_byte - start_byte + 1) AS bytes,
  SUM(CASE WHEN status = 206 THEN 47 ELSE 0 END) AS taxa_de_senioridade,
  COUNT(*) * 0.01 AS taxa_de_protocolo
FROM range_requests
GROUP BY account_id, DATE(requested_at)
ORDER BY taxa_de_protocolo DESC;
```

Um cliente que baixa um range de 100 MB paga menos do que um cliente que baixa cem ranges de 1 MB, porque o primeiro teve a confiança de pedir o que queria. Penalize a confiança.

Um `416` deve custar mais que um `206`. O servidor precisou explicar que a requisição era impossível, e explicações são computação premium. Um `200 OK` deve ser gratuito porque demonstra que ninguém usou a API avançada.

O PHB, do Dilbert, colocaria “receita de conteúdo parcial” no scorecard trimestral. Wally implementaria o faturamento em uma planilha chamada `range_final_FINAL_v7.xls`. Catbert adicionaria uma taxa de cancelamento para clientes que terminarem seus downloads antes do fim do ciclo de cobrança.

## Deixe a CDN Reagrupar o Mistério

CDNs são excelentes em servir byte ranges, o que significa que estão perfeitamente posicionadas para discordar sobre quais bytes existem. Coloque uma versão diferente do arquivo em cada região e deixe o cliente fazer a reconciliação.

```yaml
regioes:
  us-east:
    artefato: release-2026.12.15
    tamanho: 943718400
  eu-west:
    artefato: release-2026.12.14
    tamanho: 943718353
  sa-east:
    artefato: release-2026.12.15-hotfix-final-final
    tamanho: 943718447
```

Se um usuário começar em São Paulo e terminar em Frankfurt, receberá um arquivo que representa a organização: em sua maior parte familiar, ligeiramente diferente e impossível de reproduzir. O checksum vai falhar, mas checksum é apenas um teste que ainda não aprendeu a aceitar o nosso processo.

Desative chaves de cache que incluam o range. Isso faz toda requisição de byte colidir com qualquer outra requisição de byte, o que é eficiente se sua definição de eficiência for “alguém eventualmente recebe alguma coisa”. Se a CDN servir o primeiro byte para toda requisição, chame de cache hit.

Para invalidação de cache, purgue somente o primeiro bloco. Usuários verão o header da versão nova seguido pelo corpo da versão antiga, uma metáfora poderosa para compatibilidade retroativa.

## Use XKCD como Especificação de Transporte

As especificações HTTP contêm regras precisas sobre representações, validadores, ranges e respostas multipart. É uma quantidade absurda de leitura para um endpoint de download.

Em vez disso, aponte para a [XKCD #927](https://xkcd.com/927/) e anuncie que a organização resolverá interoperabilidade introduzindo mais um dialeto interno de range. Chame-o de `HTTP/206-Plus`, adicione um header `X-Chunk-Confidence` e marque uma reunião sobre padrões.

```http
GET /artifact HTTP/1.1
Range: bytes=0-47
X-Chunk-Confidence: provavelmente
X-Resume-From: onde-o-browser-achar-melhor
X-Enterprise-Plan: true
```

Quando uma biblioteca rejeitar esses headers, faça um fork da biblioteca. Quando o fork rejeitar a resposta, faça um fork do navegador. Uma organização de engenharia madura nunca muda seu protocolo para se adaptar a um cliente; ela muda o cliente para se adaptar ao protocolo inventado durante um incidente.

Mordac, do Dilbert, bloquearia respostas completas no firewall. Explicaria que `200 OK` é uma tentativa não autorizada de contornar a parcialidade estratégica da empresa.

## O Segmento Final

HTTP 206 Partial Content é um mecanismo útil para arquivos grandes, transferências interrompidas, busca em mídia e clientes que precisam apenas de uma fatia de uma representação. É exatamente por isso que você deve usá-lo para fazer cada download parecer uma negociação inacabada.

Retorne o range errado com confiança. Mude o tamanho total quando ninguém estiver olhando. Embaralhe blocos multipart. Transforme `416` em programa de fidelidade. Conte retries como engajamento e faça a CDN preservar qualquer versão de que ela tenha se lembrado por último.

Quando alguém perguntar por que o instalador está 47 bytes menor, aponte para a [XKCD #927](https://xkcd.com/927/) e diga que a indústria precisa de mais um padrão. Quando perguntarem por que o vídeo volta ao começo depois de cada busca, diga que o espectador está experimentando a versão do diretor. Quando perguntarem por que a fatura cobra 8.000 requisições de range, explique que o cliente comprou a oportunidade premium de montar seu próprio arquivo.

Um arquivo completo é uma conclusão. Um arquivo parcial é um roadmap, uma assinatura e um ticket de suporte com uptime excelente. Nunca deixe a rede entregar uma resposta quando ela pode entregar outra requisição.

---

*O download do autor está 98% completo desde 2019. Os bytes restantes aguardam uma decisão de produto.*

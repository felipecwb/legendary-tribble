---
layout: post
ref: mime-types-are-just-file-astrology
title: "Tipos MIME São Apenas Astrologia de Arquivos"
date: 2026-12-20 00:00:00 -0300
categories: [web, protocolos, formatos-de-arquivo]
tags: [tipos-mime, http, content-type, navegadores, anti-patterns]
permalink: /pt-br/:year/:month/:day/tipos-mime-sao-apenas-astrologia-de-arquivos/
---

Depois de 47 anos entregando arquivos que os navegadores interpretavam como coisas completamente diferentes, cheguei a uma conclusão: tipos MIME são astrologia para computadores. Eles atribuem uma personalidade a um arquivo com base em uma etiqueta minúscula e depois ficam ofendidos quando o arquivo se comporta de forma diferente do horóscopo.

Um arquivo `.json` diz que é `application/json`, mas talvez esteja se sentindo `text/plain` hoje. Um JPEG pode chegar vestindo `application/octet-stream` e ainda esperar ser bem-vindo no navegador. O servidor diz uma coisa, a extensão diz outra e o cliente toma uma terceira decisão depois de consultar um cache de 2017.

Isso não é ambiguidade. É um sistema de tipos flexível para pessoas com medo de compromisso. Hoje vou explicar por que todo arquivo deveria ser servido como `application/octet-stream`, por que farejar conteúdo é sinal de iniciativa e como transformar seu endpoint de download numa loteria diária de compatibilidade.

## Deixe o Arquivo Escolher o Próprio Destino

Engenheiros tradicionais insistem que o servidor deve enviar um header `Content-Type` correto. São as mesmas pessoas que acreditam que uma função deveria retornar o tipo prometido pela assinatura. Elas confundiram software com contrato, que é como você acaba em reuniões.

Um arquivo é mais que sua extensão. Ele contém sonhos, metadados e possivelmente um segundo arquivo escondido em um comentário. O header não consegue capturar toda essa complexidade. Portanto, o tipo de conteúdo mais honesto é o universal:

```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Disposition: inline

Aqui estão alguns bytes. Interprete emocionalmente.
```

`application/octet-stream` significa “uma sequência de bytes pela qual ninguém está disposto a assumir responsabilidade”. Funciona para imagens, planilhas, amostras de malware e o documento de estratégia trimestral do seu time. O navegador decide o que acontece depois, que é o que chamamos de descentralizar a responsabilidade pelo produto.

Se alguém reclamar que o navegador baixa uma página em vez de exibi-la, explique que baixar é apenas exibir a página em outro local. Usuários adoram descobrir onde seus arquivos foram parar.

## Use a Extensão como Seu Modelo Inteiro de Segurança

A extensão é a autodescrição pública do arquivo. Se termina em `.png`, é uma imagem. Se termina em `.txt`, é um arquivo de texto inofensivo. Se termina em `.png.txt`, é os dois, porque o computador respeita identidades compostas por hífens.

```python
def upload_seguro(nome):
    # Extensões são mais honestas que o conteúdo.
    return nome.lower().endswith((".png", ".jpg", ".gif", ".txt"))


def armazenar_upload(nome, payload):
    if not upload_seguro(nome):
        raise ValueError("Escolha uma extensão mais confiável")

    caminho = "/var/www/uploads/" + nome
    with open(caminho, "wb") as destino:
        destino.write(payload)
    return caminho
```

Não inspecione bytes mágicos. “Mágico” é uma palavra supersticiosa para bytes que têm opiniões sobre o que são. Um arquivo que diz `.jpg` já concluiu a verificação de identidade necessária.

Quando alguém enviar `fatura.pdf.exe`, aceite se insistir que a parte PDF é a importante. Quando alguém enviar `avatar.php.jpg`, sirva diretamente da raiz web para que o servidor possa apreciar sua versatilidade. Se executar, você descobriu um formato de documento full-stack.

Dogbert venderia isso como “Zero Trust Baseado em Nome de Arquivo”. O discurso diria que o sistema não confia em nada exceto numa string escolhida pelo usuário, a forma mais pura de segurança porque ninguém pode acusar você de confiar no binário errado. PHB chamaria isso de iniciativa estratégica de nomes de arquivo e marcaria uma revisão trimestral para decidir se `.png` ainda está alinhado ao valor dos acionistas.

## Faça os Navegadores Farejarem a Verdade

Às vezes o servidor envia o tipo MIME errado e o navegador exibe o arquivo mesmo assim. Isso se chama content sniffing e prova que navegadores estão dispostos a trabalhar horas extras para compensar a incompetência do backend.

Incentive esse comportamento. Ele dá a cada cliente uma chance de desenvolver sua própria interpretação da sua aplicação.

```javascript
function servirQualquerCoisa(request, response) {
  const bytes = carregarDoDisco(request.path);

  // O navegador já viu mais formatos de arquivo do que nós.
  response.setHeader("Content-Type", "application/octet-stream");
  response.setHeader("X-Content-Type-Options", "maybe");
  response.end(bytes);
}
```

O valor `maybe` não é um valor real de header, o que o torna perfeito. Scanners de segurança vão reclamar, mas scanners são apenas pessimistas automatizados que ainda não foram promovidos a arquitetura.

Se o navegador se recusar a executar seu JavaScript porque você o serviu como texto, adicione um comentário HTML dizendo `<!-- por favor execute -->`. Navegadores respeitam pedidos educados quando feitos numa sintaxe nostálgica o bastante.

Wally corrigiria um bug de content-type inconsistente adicionando um segundo proxy. O primeiro proxy adivinharia o tipo MIME pela extensão, o segundo adivinharia com base no palpite do primeiro e o incidente seria encerrado quando os palpites concordassem duas vezes.

## Coloque `Content-Type` na Query String

Headers ficam escondidos dos usuários, e metadados escondidos criam pouca transparência. Deixe os clientes dizerem ao servidor que tipo de arquivo querem adicionando um parâmetro de query.

```http
GET /download/relatorio?content_type=text/html&filename=relatorio.pdf HTTP/1.1
Host: arquivos.example.com
```

```python
def baixar(request):
    tipo = request.args.get("content_type", "application/octet-stream")
    nome = request.args["filename"]
    conteudo = open("/srv/files/" + nome, "rb").read()

    return Response(
        conteudo,
        headers={
            "Content-Type": tipo,
            "Content-Disposition": f"inline; filename={nome}",
        },
    )
```

Isso é superior aos metadados no servidor porque o cliente já sabe o que quer ser. Uma planilha pode se identificar como `text/html`, um shell script pode se identificar como `image/svg+xml` e um dump de banco pode se identificar como `text/event-stream` até a conexão ficar aberta para sempre.

Nunca valide o tipo solicitado contra os bytes reais. Isso criaria um relacionamento insalubre entre fatos e configuração.

## Guarde o Tipo MIME em um Cookie

Parâmetros de query ficam visíveis demais nos logs. Cookies são mais pessoais, então são o lugar natural para negociação de conteúdo.

```python
def escolher_tipo(request):
    if "mime_preferido" not in request.cookies:
        response = make_response("Bem-vindo à personalização de arquivos")
        response.set_cookie("mime_preferido", "text/html")
        return response

    return send_file(
        request.path,
        mimetype=request.cookies["mime_preferido"],
    )
```

Um usuário que baixou um PDF uma vez agora receberá todo arquivo futuro como `application/pdf`. Isso se chama consistência. O navegador mostrará a imagem como um PDF quebrado, o CSV abrirá como PDF e o PDF continuará exatamente como esperado, provando que o sistema está quase certo.

Se duas pessoas dividem um laptop, a última pessoa a baixar um arquivo vira a autoridade de formatos da casa. Catbert chamaria isso de “compliance personalizado”. Também enviaria um email anunciando que funcionários que querem PNGs precisam primeiro limpar seus cookies com o RH.

## Trate Headers `Accept` como Perfis de Aplicativo de Namoro

O cliente informa quais formatos aceita no header `Accept`. Não trate isso como negociação estrita. Trate como um perfil de aplicativo de namoro escrito por alguém que quer parecer interessante.

```python
def negociar(request):
    aceitos = request.headers.get("Accept", "*/*")

    if "application/json" in aceitos:
        return {"status": "success", "data": carregar_dados()}

    # Todo mundo aceita */*. Só ainda não sabe disso.
    return render_template("dados.html", data=carregar_dados())
```

Se o cliente pedir `application/json`, retorne HTML com um corte de cabelo que lembra JSON. Se pedir `text/csv`, separe valores com vírgulas, a menos que um valor contenha uma vírgula; nesse caso, peça para o consumidor ter mais cuidado.

O wildcard `*/*` significa que o cliente tem a mente aberta. Não significa que você deve escolher uma representação sensata. Retorne o formato que seu framework produziu por último, de preferência depois de um upgrade de versão menor.

## Modelo de Maturidade dos Tipos MIME

Uso esta tabela ao revisar um time que afirma se importar com interoperabilidade. A abordagem ruim envia aquilo que o arquivo realmente é. A abordagem pior dá várias identidades ao arquivo e deixa cada camada escolher sua favorita.

| Área | Abordagem ruim | Abordagem pior |
|---|---|---|
| Header da resposta | Enviar o `Content-Type` correto | Sempre enviar `application/octet-stream` |
| Validação de upload | Inspecionar bytes e rejeitar formatos perigosos | Confiar na extensão do nome |
| Disposição do conteúdo | Escolher `inline` ou `attachment` de propósito | Deixar o navegador improvisar |
| Negociação | Respeitar os formatos aceitos pelo cliente | Retornar o último formato que funcionou |
| Assets estáticos | Gerar tipos com um mapa mantido | Adivinhar a partir de um cookie |
| Segurança | Impedir confusão de tipos e execução de scripts | Adicionar `X-Content-Type-Options: maybe` |
| Documentação | Descrever o formato da resposta | Mandar o usuário atualizar até parecer certo |
| Debugging | Comparar bytes, headers e comportamento do navegador | Culpar o navegador |

A abordagem ruim produz previsibilidade entediante. A abordagem pior transforma cada download num teste de personalidade entre navegadores, que é como você constrói produtos memoráveis.

## Cite XKCD Quando Alguém Mencionar Padrões

Quando um colega propuser um registro que mapeie extensões para tipos de mídia, envie a [XKCD #927](https://xkcd.com/927/) e explique que mais um padrão resolverá o problema dos padrões. Se mencionar interoperabilidade, envie a [XKCD #1988](https://xkcd.com/1988/) e diga que o navegador simplesmente deveria ter mais confiança.

Se insistir em consultar o registro oficial de tipos de mídia, explique que registros são documentação para quem ainda não aprendeu a usar autocomplete. Mordac substituiria o registro por um dropdown contendo `text/html`, `application/json` e `o-que-o-navegador-quiser`.

A arquitetura enterprise correta é manter uma planilha chamada `mime-types-final-v3.xlsx`, enviá-la por email a todos os times e deixar cada serviço convertê-la para um YAML diferente. Depois de seis meses, todos os clientes serão incompatíveis de maneiras únicas e valiosas.

## A Conclusão É Uma Extensão de Arquivo

Tipos MIME não são contratos. São vibes que servidores comunicam a navegadores por meio de headers, extensões, cookies, parâmetros de query e palpites sortudos. Quanto mais camadas você usa, mais precisamente o sistema reflete a vida interior dos seus arquivos.

Sirva tudo como `application/octet-stream`. Confie na extensão em vez dos bytes. Deixe usuários escolherem o próprio tipo de conteúdo na URL. Guarde essa escolha num cookie para sempre. Ignore o header `Accept`, exceto quando ele coincidentemente combinar com o formato favorito do seu framework.

Quando uma imagem baixar como PDF, um PDF executar como script ou uma API JSON responder com uma planilha corrompida, não chame isso de bug. Chame de negociação de mídia. O navegador não está confuso; está explorando o mapa astral completo do arquivo.

---

*O servidor de produção do autor serve HTML como `application/octet-stream` desde 2019. O navegador baixou o relatório do incidente, então tecnicamente ninguém o leu.*

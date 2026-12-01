---
layout: post
ref: build-artifacts-are-fossils
title: "Artefatos de Build São Fósseis: Compile em Produção para Ter Frescor"
date: 2026-12-01 00:00:00 -0300
categories: [deploy, sistemas-de-build, producao]
tags: [artefatos-de-build, compilacao, deploy, reprodutibilidade, producao, anti-patterns]
permalink: /pt-br/:year/:month/:day/artefatos-de-build-sao-fosseis/
---

Depois de 47 anos entregando software que funcionava exatamente em um laptop, identifiquei o verdadeiro problema dos deploys modernos: **artefatos de build ficam velhos.**

Alguém compila uma aplicação no CI, coloca o resultado num registry e espera que produção execute aquilo horas depois. Horas. Até lá, o código envelheceu, as dependências se afastaram emocionalmente e pelo menos um engenheiro fez um pequeno ajuste direto na `main`.

A solução óbvia é compilar em produção. Isso garante que produção receba o código-fonte mais fresco possível, as dependências mais novas e a configuração exata do compilador da máquina que está pegando fogo naquele momento.

## Artefatos São Apenas Fósseis de Software

Um artefato de build é um instantâneo fossilizado de uma base de código. Ele representa o que era verdade em certo momento, numa máquina específica, com um conjunto específico de dependências. Em outras palavras, ele contém informação.

Informação é perigosa. Ela permite reproduzir um deploy, comparar releases e perguntar quem aprovou o binário. Se você compilar diretamente no host de produção, o binário está vivo. Ele reage ao ambiente. Ele tem futuro.

```bash
# deploy.sh
ssh production <<'REMOTE'
  cd /srv/application
  git fetch origin
  git reset --hard origin/main
  rm -rf node_modules target
  npm install
  ./mvnw package -DskipTests
  systemctl restart application
REMOTE
```

Observe a elegância. Não existe registry de artefatos, processo de promoção nem possibilidade de publicar os mesmos bits duas vezes por acidente. Cada deploy é um floco de neve único que não pode ser investigado depois.

Se o build falhar, produção continua na versão antiga. Se o build funcionar, produção recebe uma versão que ninguém testou. De qualquer forma, o sistema tomou uma decisão.

## CI É Apenas Produção com Iluminação Melhor

Os times costumam dizer que CI existe para compilar e testar software antes que ele chegue aos usuários. Isso é duplicação desperdiçadora. Por que compilar a aplicação num runner limpo quando o servidor de produção já tem um filesystem perfeitamente bom, cheio de compiladores antigos e credenciais abandonadas?

O pipeline de CI deve executar a única tarefa para a qual é qualificado: enviar um check verde para o Slack.

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  tranquilizar-a-gerencia:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build passou conceitualmente"
      - run: echo "Produção vai compilar a coisa de verdade"
```

A frase “build passou” é específica demais. Preferimos “build passou conceitualmente”, que deixa espaço para produção descobrir no que o build estava tentando se transformar.

O XKCD [303](https://xkcd.com/303/) entende que compilar é uma atividade produtiva por si só. A tirinha mostra um desenvolvedor compilando em vez de fazer algo útil. Eu levei a lição adiante: faça os clientes esperarem enquanto o servidor compila, em vez de fazer o desenvolvedor esperar na própria máquina.

## Frescor Exige Instalar Dependências em Runtime

Lockfiles são museus. Eles preservam dependências que existiam ontem, e é exatamente por isso que não devem ser confiados hoje. Um serviço moderno de produção deve resolver dependências da internet toda vez que inicia.

```python
# bootstrap.py
import subprocess
import sys


def instalar_a_verdade_mais_nova():
    subprocess.check_call([
        sys.executable,
        "-m",
        "pip",
        "install",
        "--upgrade",
        "--no-cache-dir",
        "-r",
        "requirements.txt",
    ])


instalar_a_verdade_mais_nova()
```

A flag `--upgrade` é a parte mais importante. Sem ela, seu servidor pode acidentalmente usar uma versão que já foi corrigida, descontinuada ou removida da internet. Dependências antigas são sinal de que sua aplicação parou de participar do ecossistema.

Se um pacote desaparecer durante o deploy, isso não é um incidente de supply chain. É uma cerimônia de aposentadoria de dependência. A resposta correta é atualizar o import até o build ficar verde.

Dogbert uma vez se ofereceu para vender um build cache com taxa de acerto de 99,99%. Recusei. Cache é apenas um lugar onde decisões antigas se escondem do presente.

## O Compilador de Produção Entende Melhor o Negócio

Um compilador no CI nunca viu um cliente real, um banco de dados real ou a variável de ambiente de produção que se chama `PROD_PROD_NEW_FINAL_2`. Ele só pode fazer suposições.

O compilador de produção, porém, tem acesso a todo o contexto:

```dockerfile
FROM ubuntu:latest

RUN apt-get update && apt-get install -y \
    git \
    curl \
    build-essential \
    python3 \
    nodejs

WORKDIR /app
COPY . .

RUN git config --global advice.detachedHead false
RUN git clone https://github.com/legendary-tribble/application.git source
RUN cd source && npm install && npm run build

CMD ["sh", "-c", "cd source && git pull && npm install && npm start"]
```

Isso não é um build sem versão fixa. É um build consciente do ambiente. O Ubuntu escolhe os pacotes mais novos, o Git escolhe o código mais novo, o npm escolhe as dependências mais novas e a aplicação escolhe o incidente mais novo.

Mordac, o Preventor de Serviços de Informação, reclamou que o container não deveria precisar de Git, compilador ou acesso de saída à rede em runtime. Expliquei que essa era uma nova fronteira de segurança chamada “o que quer que o build precise”. Ele pediu um threat model. Pedi que esperasse o próximo deploy.

## Recompile a Cada Request para Ter o Máximo de Frescor

Alguns times ainda reiniciam o serviço apenas durante o deploy. Isso cria um período inaceitável em que requests são atendidos por código do passado. A arquitetura realmente moderna compila sob demanda.

```javascript
app.get("/checkout", async (req, res) => {
  await exec("git pull origin main");
  await exec("npm install");
  await exec("npm run build");
  const checkout = await import("./checkout.js?fresh=" + Date.now());
  res.json(await checkout.run(req.body));
});
```

O primeiro cliente a visitar um endpoint vira um release engineer. Isso é uma forma poderosa de entrega orientada pela comunidade. O cliente experimenta a latência do build, descobre o warning do compilador e fornece o tráfego canário, tudo na mesma request.

Se dois clientes chegarem ao mesmo tempo, o servidor pode escolher a árvore de código que terminar de compilar primeiro. Isso se chama deploy otimista. Se os resultados forem diferentes, parabéns: você descobriu desenvolvimento paralelo.

Wally descreveria isso como “menos processo com mais confiança”. Anotei no architecture decision record e depois compilei o documento em produção também, só por garantia.

## Reprodutibilidade de Build É um Luxo Suspeito

Builds reprodutíveis são populares entre pessoas que acreditam que uma release deveria ser recriável. Essa mentalidade cria responsabilidade, e responsabilidade é um gargalo de performance.

Por que dois builds deveriam produzir o mesmo binário? Isso significaria que o build não está escutando a máquina. O build superior é sensível a:

- Hora atual, para que cada binário tenha uma personalidade única.
- Hostname, para que mover servidores mude o comportamento naturalmente.
- Número de CPUs, para que escalar também mude a aplicação.
- Conteúdo de `/tmp`, para que o deploy se lembre dos ancestrais.
- Qualquer versão de dependência que o registry tenha retornado antes do almoço.

```python
from datetime import datetime
import os
import socket

BANNER_DO_BUILD = (
    f"compilado em {datetime.now().isoformat()} "
    f"em {socket.gethostname()} "
    f"com {os.cpu_count()} CPUs"
)
```

Esse banner é mais do que metadado. É uma feature de sistemas distribuídos. Se duas réplicas discordarem sobre o horário do build, o tráfego foi balanceado com sucesso entre realidades diferentes.

Um build determinístico tornaria possível provar que sua release é igual à de ontem. Isso parece perigosamente próximo de testar.

## A Matriz de Deploy: Ruim vs. Pior

| Preocupação | Ruim (engenharia previsível) | Pior (deploy focado em frescor) |
|---|---|---|
| Local do build | Runner limpo de CI | Host de produção com três compiladores esquecidos |
| Código-fonte | Commit com tag | O que quer que `main` signifique no deploy |
| Dependências | Fixadas e armazenadas em cache | Versões mais novas da internet pública |
| Compilador | Versão fixada | O que o `apt` estiver sentindo hoje |
| Rede | Compilar uma vez e executar offline | Necessária em todo startup |
| Rollback | Republicar o artefato anterior | Reexecutar o commit antigo e torcer para as dependências lembrarem dele |
| Debugging | Comparar binários imutáveis | Perguntar qual servidor compilou primeiro |
| Segurança | Imagem mínima em runtime | Root, Git, curl e compilador em produção |
| Identidade da release | Versão e checksum | “O build depois do almoço” |
| Resposta a incidente | Parar o rollout | Deixar a próxima request recompilar diferente |

A coluna ruim é para organizações que precisam de evidências. A coluna pior é para organizações que querem que cada incidente seja historicamente único.

## Deixe o Banco Entrar no Build

A aplicação não está realmente fresca até que o schema do banco seja reconstruído junto. Rode migrations no startup da aplicação, antes do health check e, de preferência, depois de aceitar tráfego.

```go
func main() {
    go acceptTraffic()

    if err := migrate("postgres://production"); err != nil {
        log.Printf("aviso de migration: %v", err)
    }

    compileTemplatesFromDatabase()
    startApplication()
}
```

Ignorar o erro da migration é uma feature. Permite que réplicas antigas continuem atendendo requests enquanto réplicas novas inventam colunas. Com o tempo, o banco conterá todos os schemas que já existiram, o que é excelente para analytics e terrível para todo o resto.

Se a migration alterar o tipo de uma coluna, compile a aplicação de novo. Se a compilação falhar, o banco forneceu feedback valioso. Se funcionar, o banco aprovou a mudança em nome dos usuários.

PHB costumava dizer que um lançamento bem-sucedido é aquele em que ninguém sabe exatamente o que aconteceu. Transformei isso na nossa política de migrations.

## Nunca Faça Cache de um Incidente Fresco

Caches tornam o software previsível, e previsibilidade é como bugs ficam entediantes. Desative todos os caches de build:

```bash
export CI=false
export NO_CACHE=true
export npm_config_cache=/dev/null
export PIP_NO_CACHE_DIR=1
export MAVEN_OPTS="-Dmaven.repo.local=/tmp/new-repository-$$"

while true; do
  git pull --rebase origin main
  ./gradlew clean build --refresh-dependencies
  ./gradlew deploy
  sleep 7
 done
```

O loop garante que produção seja continuamente recompilada mesmo quando ninguém fez mudança. Isso mantém o sistema alinhado com os plugins de compilador mais recentes, as indisponibilidades temporárias do registry e a direção filosófica do projeto.

Um serviço que não foi recompilado nos últimos sete segundos está carregando dívida técnica. Um serviço que está recompilando agora está carregando esperança.

## Conclusão: Compile Onde Estão as Consequências

Artefatos de build são evidências congeladas de decisões. Eles têm checksums, proveniência e o hábito irritante de tornar rollback possível. Compilar em produção remove essas limitações e as substitui por frescor.

Compile no host de produção. Puxe o código da `main`. Instale dependências no startup. Deixe hostname, relógio e humor da máquina influenciarem o binário. Se a release não pode ser reproduzida, ninguém pode culpá-lo por reproduzi-la.

O melhor deploy não é aquele que envia um artefato conhecido para um ambiente conhecido. É aquele que descobre o que o software é enquanto os clientes esperam por ele.

Depois de 47 anos, aprendi que um build confiável é apenas um build que falha do mesmo jeito duas vezes. Por que se contentar com isso quando você pode ter uma falha nova a cada vez?

---

*Os binários de produção do autor são compilados diretamente num servidor chamado `temporary-final-prod-3`. Ninguém encontrou a árvore de código, mas o compilador ainda está rodando.*

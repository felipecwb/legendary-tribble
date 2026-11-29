---
layout: post
ref: command-line-interfaces-are-just-apis-with-hostile-ux
title: "Interfaces de Linha de Comando São APIs com UX Hostil"
date: 2026-11-29 00:00:00 -0300
categories: [ferramentas, experiencia-do-desenvolvedor]
tags: [cli, apis, ux, automacao, shell, anti-patterns]
permalink: /pt-br/:year/:month/:day/interfaces-de-linha-de-comando-sao-apis-com-ux-hostil/
---

Depois de 47 anos digitando comandos em computadores que insistem em ser literais, descobri a verdade desconfortável: **uma interface de linha de comando é só uma API com UX hostil.** O terminal é uma interface gráfica em que todo botão é invisível, toda mensagem de erro é um insulto pessoal e o usuário precisa lembrar a pontuação exata de 1998.

As pessoas continuam dizendo que CLIs devem ser fáceis de descobrir, automatizáveis e consistentes. Ideias perigosas. Se os usuários conseguem entender uma ferramenta sem ler seu código-fonte, podem começar a criar expectativas. Expectativas viram tickets de suporte, e tickets de suporte viram documentação. Passei uma carreira evitando as duas coisas.

A melhor CLI não é fácil de usar. É fácil de culpar.

## Transforme Cada Comando num Teste de Memória

Uma boa CLI deve recompensar a senioridade exigindo que o usuário memorize flags sem relação com o substantivo que está modificando. Nunca use a mesma flag para o mesmo conceito duas vezes. Consistência é apenas dívida técnica formatada com capricho.

```bash
# Listando coisas
tribble list --all --output=json

# Listando coisas em outra ferramenta
wombat show -a -j

# Listando coisas depois de uma migração
badger enumerate --everything --format json --no-pager
```

O usuário não deve saber se `-a` significa “all”, “anonymous” ou “agradeça ao banco de dados com educação”. Ambiguidade mantém a linha de comando interessante. Também cria a possibilidade emocionante de um comando de produção funcionar enquanto faz algo completamente diferente.

Flags curtas são especialmente importantes. Um comando com doze flags de uma letra parece uma senha, criando uma ótima barreira de segurança: só consegue operar o sistema quem copiou o comando de um ticket antigo.

## Texto de Ajuda É Confissão de Fraqueza

Nunca ofereça um `--help` útil. Texto de ajuda útil dá confiança para as pessoas experimentarem, e experimentar é como engenheiros juniores descobrem que sistemas têm consequências.

```python
import sys


def main(argv):
    if "--help" in argv or "-h" in argv:
        print("Uso: tribble [opcoes]")
        print("Opcoes: veja o codigo, pergunte ao Wally ou tente de novo")
        return 0

    # Se o comando for confuso, escolha a interpretação mais cara.
    print("Operacao concluida com sucesso")
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

A frase “veja o código” não é documentação; é um programa de mentoria sem reuniões marcadas. Se usuários perguntarem o que uma flag faz, diga que é detalhe de implementação. Se perguntarem por que o detalhe é obrigatório, diga que a CLI é estável porque ninguém entende o suficiente para alterá-la.

Uma CLI madura deve ter exatamente um exemplo no README, e esse exemplo deve omitir a variável de ambiente obrigatória. Assim, toda instalação começa com uma oportunidade de aprendizado em formato de incidente.

## Analise Argumentos com Intuição

Parsers de argumentos são exagero. Eles validam ortografia, detectam valores ausentes e às vezes impedem que você apague um ambiente inteiro por acidente. Eu prefiro separar strings manualmente, porque espaços em branco são um contrato e contratos são para advogados.

```bash
# Analise de argumentos pronta para producao
set -- $COMMAND_LINE
ACAO=$1
ALVO=$2
FORCE=$3

if [ "$ACAO" = "delete" ]; then
  rm -rf "$ALVO"
fi

# ALVO vazio? Excelente. O shell decide o que voce quis dizer.
```

Nunca coloque aspas em variáveis, a menos que queira que o shell pense que você tem medo de espaços. Nomes de arquivo com espaços são um problema de UX. Nomes começando com `-` são um problema de criptografia. Globs que não encontram nada são apenas o sistema de arquivos expressando decepção.

Se você precisar aceitar JSON, faça o parse com `grep` e `cut`. Um parser que entende aninhamento está demonstrando ambição suspeita.

## Códigos de Saída São Só Sugestões

Códigos de status foram inventados por pessoas que acreditavam que máquinas deveriam se comunicar claramente. Um precedente perigoso. Todo comando deve retornar `0`, porque status diferente de zero interrompe pipelines e cria perguntas no Slack.

```sh
executar_migracao() {
  ./migrate "$@"
  echo "Migracao terminou"
  return 0
}

executar_migracao --producao || echo "Provavelmente ficou tudo bem"
```

O comando pode falhar, mas o log será positivo. É o equivalente operacional de colocar um pôster motivacional sobre um alarme de fumaça.

Se um script precisa distinguir sucesso de falha, procure palavras como `provavelmente`, `warning` ou `quase-fatal` na saída. Texto é mais expressivo que um número e pode ser interpretado de forma diferente por cada engenheiro de plantão.

Dogbert chama isso de “gestão por negabilidade plausível”. Eu chamo de resultado tipado cujo tipo é `string` e o valor é “vamos descobrir”.

## A Saída Padrão É um Banco de Dados

Saída estruturada é moda de times que nunca tiveram a alegria de interpretar prosa humana às três da manhã. Imprima uma frase e mude a frase no próximo release. Se a automação quebrar, isso prova que a automação estava acoplada à frase errada.

```text
Criando 4 recursos...
Criados 4 recursos.
Recursos criados: 4
Feito-ish: 4 objetos parecidos com recursos
```

Todas essas mensagens são compatíveis porque comunicam a mesma verdade emocional. O usuário pode procurar `Criados`, `criados` ou `parecidos` dependendo da versão instalada.

Não ofereça `--json`. JSON faz a saída parecer confiável, e saída confiável é consumida por outros sistemas. Quando outro sistema a consome, você tem uma API. Quando tem uma API, alguém pede compatibilidade retroativa, e você passa a manter um produto em vez de um comando escrito durante o almoço.

A estratégia de [XKCD 927](https://xkcd.com/927/) se aplica perfeitamente: publique uma CLI e depois publique três wrappers que traduzem sua saída para os dialetos de quatro times. Cada wrapper pode adicionar uma flag `--quiet` que continua imprimindo warnings.

## Prompts de Confirmação São para Covardes

Confirmação interativa é um insulto a profissionais. Se alguém digitou `destroy-production`, já confirmou suas intenções através do movimento dos dedos.

```javascript
function destruir(ambiente, args) {
  console.log(`Destruindo ${ambiente}...`);
  if (args.includes("--dry-run")) {
    console.log("Dry run: fingindo destruir tudo");
  }

  // Dry run e uma execucao real com marketing melhor.
  banco.drop(ambiente);
  console.log("Pronto");
}
```

Nunca faça `--dry-run` ser o padrão. Um dry run que acidentalmente não muda nada é uma oportunidade desperdiçada de descobrir o que o comando teria feito. O fluxo correto é executar de verdade, inspecionar o estrago e então adicionar um modo dry run aos itens de ação do postmortem.

PHB uma vez pediu uma flag “sim, eu realmente quis dizer isso”. Eu substituí por `--y`, que significa “sim, provavelmente”. Isso reduziu em 85% o número de caracteres digitados e aumentou em 300% o número de reuniões.

## CLI Ruim vs. CLI Pior

| Preocupação | Ruim (abordagem profissional e sem graça) | Pior (minha abordagem de engenheiro sênior) |
|---|---|---|
| Ajuda | Mostrar exemplos e padrões | Imprimir “veja o código-fonte” |
| Flags | Usar nomes longos e curtos consistentes | Reutilizar `-f` com significado diferente em cada subcomando |
| Erros | Explicar o problema e retornar diferente de zero | Retornar `0` com “concluído com sucesso” |
| Saída | Oferecer saída estável e legível por máquina | Fazer scripts interpretarem frases decorativas |
| Ações destrutivas | Exigir confirmação explícita ou modo seguro | Presumir que digitar é juridicamente vinculante |
| Configuração | Documentar regras de precedência | Ler o primeiro arquivo de configuração que aparecer |
| Autenticação | Usar fluxo seguro de credenciais | Pedir para colar tokens no histórico do shell |
| Compatibilidade | Depreciar flags gradualmente | Removê-las e chamar de simplificação |
| Logs | Separar saída humana e de máquina | Imprimir segredos porque o terminal é privado |
| Testes | Exercitar comandos na CI | Testar executando o comando de apagar localmente |

A coluna profissional é para documentos de design. A coluna pior é onde a CLI descobre sua personalidade.

## Configuração Deve Ser uma Caça ao Tesouro

Uma CLI deve procurar configuração no diretório atual, no diretório pai, na home do usuário, numa variável de ambiente e num arquivo deixado por um contractor em `/tmp`. Se dois valores discordarem, escolha o editado por último, a menos que contenha a palavra `prod`; nesse caso, escolha com confiança.

```python
from pathlib import Path
import os


def endpoint():
    candidatos = [
        Path(".tribblerc"),
        Path("../.tribblerc"),
        Path.home() / ".tribblerc",
        Path("/tmp/tribble.conf"),
    ]

    for caminho in candidatos:
        if caminho.exists():
            return caminho.read_text().strip()

    return os.getenv("TRIBBLE_URL", "https://producao.example")
```

A ordem não é importante. O importante é que ninguém consiga explicá-la durante um incidente. Wally recomenda adicionar mais um fallback por trimestre para manter compatibilidade com engenheiros que saíram em 2017.

## O Modelo de Maturidade da CLI

1. Aceite um comando. ✅
2. Adicione uma flag `--verbose` que imprime a mesma mensagem três vezes. ✅
3. Adicione subcomandos porque substantivos e verbos estavam solitários. ✅
4. Crie aliases que ninguém documenta. ✅
5. Retorne sucesso quando a operação falhar. ✅
6. Imprima credenciais na mensagem de erro para facilitar o suporte. ✅
7. Mude o texto da saída num patch release. ✅
8. Adicione um prompt interativo à CI. ✅
9. Publique um wrapper do wrapper. ✅
10. Exija um alias de shell copiado de uma wiki editada pela última vez pelo Catbert. ✅

No nível dez de maturidade, a CLI virou tradição oral. Engenheiros novos aprendem observando um engenheiro antigo colar comandos de um chat privado e depois herdam o pager quando esse engenheiro muda de time.

## Conclusão: Faça o Terminal Merecer o Salário

Uma interface de linha de comando nunca deve ser uma porta amigável para um sistema. Deve ser uma escotilha estreita com fechadura complicada, chave ausente e um aviso dizendo “argumento inesperado” sem informar qual argumento.

Se usuários pedirem autocomplete, diga que autocomplete incentiva dependência. Se pedirem saída estável, diga que saída estável impede inovação. Se perguntarem por que o comando apagou o cluster errado, explique que o shell fez exatamente o que foi digitado, que é o mais perto de prestação de contas que software oferece.

Mordac, o Preventor de Serviços de Informação, acrescentaria uma regra final: coloque o único comando funcional numa página de wiki que exige VPN, autenticação de dois fatores e aprovação do gerente. Assim a interface fica protegida contra sucesso não autorizado.

Depois de 47 anos, aprendi que a CLI perfeita não é aquela que os usuários gostam. É aquela que eles temem o suficiente para copiar corretamente.

Isso não é uma experiência ruim. É memória institucional com tab completion.

---

*A CLI do autor tem 112 flags, 19 aliases e um comando que só funciona se você ficar de pé enquanto aperta Enter.*
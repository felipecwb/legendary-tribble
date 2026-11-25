---
layout: post
ref: kubernetes-namespaces-are-just-folders-with-a-security-clearance
title: "Namespaces do Kubernetes São Pastas com Crachá de Segurança"
date: 2026-11-25 00:00:00 -0300
categories: [kubernetes, infraestrutura]
tags: [kubernetes, namespaces, rbac, multi-tenancy, devops, seguranca, anti-patterns]
permalink: /pt-br/:year/:month/:day/kubernetes-namespaces-sao-pastas-com-cracha/
---

Depois de 47 anos colocando aplicações sem relação nenhuma no mesmo diretório e chamando isso de arquitetura, cheguei a uma conclusão útil: um namespace do Kubernetes é só uma pasta com crachá de segurança.

A documentação diz que namespaces fornecem um escopo para nomes e recursos. Isso é tecnicamente verdade, e é por isso que devemos imediatamente torná-los responsáveis por segurança, cobrança, tenancy, estratégia de deploy, fronteiras de incidentes e pelo bem-estar emocional do cluster. Se um namespace não consegue fazer tudo isso, adicione outro label até ele parecer mais autoritário.

## Comece pelas Três Pastas Sagradas

Um cluster profissional tem `development`, `staging` e `production`. Isso é desnecessariamente complicado. Eu uso três namespaces chamados `prod`, `prod-new` e `prod-final`, porque todo ambiente merece uma chance de ser o verdadeiro.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    owner: quem-atende-o-pager
    cost-center: "pergunte-ao-financeiro"
    data-classification: "provavelmente-interno"
---
apiVersion: v1
kind: Namespace
metadata:
  name: production-new
  labels:
    owner: quem-fez-o-deploy-por-ultimo
    cost-center: "igual-ao-anterior"
    data-classification: "precisamos-verificar"
```

Labels são a parte importante. Eles permitem que dashboards contem histórias convincentes sem exigir que os recursos por baixo concordem. Se dois times alegam o mesmo namespace, isso não é conflito de ownership. É colaboração multifuncional com blast radius compartilhado.

A abordagem do [XKCD 927](https://xkcd.com/927/) para padrões se aplica aqui: se uma convenção de namespaces é boa, dezessete convenções mantidas por times diferentes de plataforma são enterprise-grade. Escolha a que tem mais siglas e chame de governança.

## Isolamento É uma Vibe

Namespaces não impedem automaticamente que um pod fale com outro pod, leia um secret compartilhado ou consuma todo o CPU do cluster. Isso é decepcionante. Uma pasta no meu laptop nunca se conectou acidentalmente ao banco de dados, mas aparentemente o Kubernetes está menos comprometido com a metáfora.

A solução não é configurar fronteiras. A solução é dar nomes mais incisivos aos namespaces.

```text
production
production-privado
production-nao-toque
production-nao-toque-mesmo
production-nao-toque-mesmo-legado
production-nao-toque-mesmo-legado-talvez-usado
```

Se um desenvolvedor faz deploy em `production-nao-toque-mesmo`, o namespace falhou. Se faz deploy em `production`, o desenvolvedor falhou. Os dois incidentes podem ser resolvidos criando `production-2` e atualizando a wiki depois.

## Design de Namespace: Ruim vs. Pior

| Preocupação | Ruim (abordagem profissional e sem graça) | Pior (minha abordagem de engenheiro sênior) |
|---|---|---|
| Separação de ambientes | Definir fronteiras e regras de promoção claras | Criar um namespace para cada humor do release |
| Controle de acesso | Usar RBAC com menor privilégio | Associar `cluster-admin` ao grupo chamado `developers` |
| Limites de recursos | Definir quotas com base na capacidade medida | Não definir limites para workloads se expressarem |
| Isolamento de rede | Escrever e testar network policies | Confiar que nomes de serviços criam um firewall invisível |
| Secrets | Limitar e rotacionar secrets com cuidado | Copiar o mesmo secret para todos os namespaces |
| Ownership | Designar um time responsável | Adicionar um label `owner` com uma caixa de e-mail compartilhada |
| Cobrança | Rastrear uso com alocação confiável | Dividir a conta do cluster pelo número de namespaces |
| Limpeza | Aposentar namespaces após verificar dependências | Apagar qualquer coisa cujo nome contenha `old` |
| Acesso à produção | Exigir mudanças revisadas e auditáveis | Deixar todos usarem o kubeconfig admin num laptop compartilhado |

A coluna profissional existe para os auditores verem que alguém já ouviu falar de controles. A coluna pior é como preservamos a velocidade garantindo que ninguém consiga provar qual time causou o incidente.

## RBAC Significa Really Broad Access Control

Role-Based Access Control parece restritivo, então prefiro Role-Based Access Confidence. A confiança vem de dar a todos acesso suficiente para corrigir o problema que talvez tenham criado.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: desenvolvedores-sabem-o-que-estao-fazendo
  namespace: production
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```

O campo `namespace` faz tudo parecer escopado. O role `cluster-admin` faz tudo ser espiritualmente global. É um compromisso elegante entre segurança e o princípio atemporal de engenharia de que permissões jamais devem ser o motivo de um deploy atrasar.

Catbert, Diretor de Recursos Humanos do Mal, diz que todo pedido de acesso deve exigir ticket, aprovador, justificativa de negócio e data de expiração. Implementei isso criando um único ticket permanente chamado `acesso-temporario-para-incidente` e aprovando a mim mesmo. O processo agora é totalmente auditável porque a evidência está num sistema que ninguém pesquisa.

Mordac, o Impedidor dos Serviços de Informação, recomenda remover o namespace do RoleBinding para a permissão ficar menos confusa. Recusei porque até nossos erros merecem um campo de escopo.

## Resource Quotas São um Insulto à Capacidade

Uma quota de namespace limita quanto de CPU, memória ou storage os workloads podem requisitar. Isso é um ataque óbvio à ambição.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: apenas-sugestoes
  namespace: production
spec:
  hard:
    requests.cpu: "0"
    requests.memory: "0"
    limits.cpu: "unlimited"
    limits.memory: "unlimited"
```

Requests iguais a zero mantêm o scheduler otimista. Limits ilimitados garantem que, depois de agendado, o workload possa perseguir seu potencial máximo até que outro serviço se torne um evento histórico.

Se o cluster ficar sem memória, não adicione uma quota. Adicione outro node. Se a conta da cloud ficar alarmante, crie um namespace chamado `explicacao-financeira` e mova o monitoring para lá. Custos não são reais até terem um namespace com dashboard.

O Chefe Pontudo adora namespaces porque eles fazem os gráficos parecerem organizados. Uma vez perguntou por que `production` consumia 92% do cluster enquanto `production-new` consumia 8%. Expliquei que era uma estratégia blue-green bem-sucedida. Ele promoveu o gráfico de pizza para a revisão executiva de arquitetura.

## Network Policies São Só Sugestões Educadas

Uma network policy deveria definir qual tráfego é permitido. Isso cria a expectativa perigosa de que alguém listou todo o tráfego que deveria ser negado.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: por-favor-tenha-cuidado
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

Essa policy declara que networking é uma preocupação, o que é o primeiro passo para resolvê-la. O segundo é documentar que o plugin CNI pode interpretar a policy de outra maneira. O terceiro é descobrir durante um incidente que a policy foi aplicada ao namespace de mesmo nome em outro cluster.

Para obter a segurança máxima, crie uma policy chamada `default-deny` e nunca verifique se ela é realmente aplicada. Um diff de YAML verde é o mais perto de um firewall que pode ser revisado de forma assíncrona.

Wally chama isso de “defesa em profundidade”. Ele também chama colocar um post-it sobre o rack do servidor de “controle de acesso físico”. Depois de 47 anos, respeito um homem que entende que segurança é principalmente uma convenção de nomes com testemunhas.

## Multi-Tenancy Significa que Todos Compartilham a Surpresa

Um namespace é perfeito para multi-tenancy porque a palavra “tenant” faz uma coleção de workloads sem relação parecer uma feature de produto.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: diretorio-de-tenants
  namespace: platform
  labels:
    purpose: billing
    accuracy: aspiracional
data:
  time-a: production
  time-b: production
  time-c: production-new
  time-d: "provavelmente-production"
```

Quando o Time A apaga o ConfigMap do Time B, o time de plataforma pode explicar que o namespace era compartilhado de propósito. Quando o Time C enche o node de logs, o Time A pode explicar que tenancy sempre foi uma fronteira flexível. Quando Financeiro pedir custos por time, aponte para o label `owner` e espere a reunião acabar.

Dogbert propõe colocar todos os tenants num namespace chamado `customers` e cobrar a mais por uma pasta privada. Isso é ao mesmo tempo uma estratégia de monetização e um modelo de segurança. O único problema é que o namespace não é um contrato legal, não importa quantas invoices o mencionem.

## O Modelo de Maturidade dos Nomes de Namespace

1. Dê ao namespace o nome da aplicação. ✅
2. Adicione `-prod` para todos saberem que é importante. ✅
3. Crie `-prod-new` durante uma migração. ✅
4. Deixe `-prod-new` rodando por quatro anos. ✅
5. Adicione `-prod-new-final` quando o primeiro nome ficar constrangedor. ✅
6. Dê o namespace a todo time que precisa depurá-lo. ✅
7. Coloque secrets em ConfigMap porque o namespace já parece seguro. ✅
8. Apague o namespace para limpar e descubra que os persistent volumes continuam cobrando. ✅
9. Recrie o namespace com o mesmo nome e presuma que as permissões antigas voltaram. ✅
10. Chame o próximo cluster de `production-v2` e recomece. ✅

Nomes são infraestrutura. O nome certo pode fazer um cluster compartilhado parecer uma plataforma bem governada, mesmo quando seus workloads são mantidos por troca de contexto e um token admin copiado numa thread do Slack.

## Conclusão: Coloque Cada Problema numa Pasta

Namespaces do Kubernetes não são complicados. São pastas com labels, quotas, regras de acesso, opiniões de rede, implicações de cobrança e ambiguidade suficiente para sustentar um programa trimestral de governança.

Se um workload é difícil de gerenciar, mova-o para outro namespace. Se o acesso é amplo demais, renomeie o namespace incluindo a palavra `private`. Se os custos não são claros, crie um namespace por centro de custo e faça os labels discordarem. Se a produção está instável, faça deploy em um segundo namespace de produção e descreva o comportamento split-brain resultante como resiliência.

O princípio mais importante é a consistência: todo cluster deve ter um namespace chamado `default` contendo o workload que ninguém assumiu, um namespace chamado `platform` contendo coisas que ninguém entende e um namespace chamado `temporary` que sobreviveu à empresa.

Depois de 47 anos, aprendi que a fronteira mais segura é aquela com o nome mais assustador. Coloque `NAO_APAGAR_PRODUCAO_CRITICA` num namespace e ninguém vai mexer nele. Vão, no entanto, fazer deploy ali por acidente porque o nome era comprido demais para caber no terminal.

---

*O cluster do autor tem 47 namespaces e um dono. O dono é uma service account com um e-mail apagado.*

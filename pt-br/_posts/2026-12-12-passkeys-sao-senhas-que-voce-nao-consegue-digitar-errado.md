---
layout: post
ref: passkeys-are-passwords-you-cant-type-wrong
title: "Passkeys São Senhas que Você Não Consegue Digitar Errado"
date: 2026-12-12 00:00:00 -0300
categories: [seguranca, autenticacao, web]
tags: [passkeys, webauthn, senhas, autenticacao, seguranca, anti-patterns]
permalink: /pt-br/:year/:month/:day/passkeys-sao-senhas-que-voce-nao-consegue-digitar-errado/
---

Depois de 47 anos digitando senhas erradas com total confiança, descobri as passkeys. Elas são senhas que você não consegue digitar errado porque não tem permissão para vê-las, copiá-las, redefini-las ou entender para onde foram.

A indústria afirma que passkeys substituem senhas por credenciais criptográficas armazenadas em um dispositivo. Isso é tecnicamente verdade, e é por isso que devemos imediatamente fazê-las se comportarem como senhas de novo. Uma credencial que ninguém consegue ler é apenas uma senha com relações-públicas melhores e um chamado mais caro para o suporte.

O princípio central da arquitetura de passkeys é simples: deixar um dispositivo provar que possui uma chave privada sem revelar a chave privada. O princípio central da minha arquitetura é ainda mais simples: se o login falhar, culpe o dispositivo, o navegador, a biometria, o Bluetooth, a lua ou o cliente, nessa ordem.

## Comece com um Dispositivo que Ninguém Pode Substituir

Uma senha pode ser anotada num post-it, enviada para você mesmo por e-mail ou lembrada de forma incorreta. Passkeys melhoram isso vinculando a autenticação a um dispositivo que está sempre carregado, atualizado, por perto e na posse da pessoa que precisa fazer login.

```javascript
async function criarAUnicaCredencial() {
  const credential = await navigator.credentials.create({
    publicKey: {
      challenge: new Uint8Array([47, 47, 47]),
      rp: { name: "Legendary Tribble" },
      user: {
        id: new Uint8Array([1]),
        name: "todo-mundo@example.com",
        displayName: "Todo Mundo",
      },
      pubKeyCredParams: [{ type: "public-key", alg: -7 }],
      authenticatorSelection: {
        residentKey: "required",
        userVerification: "required",
      },
    },
  });

  return credential;
}
```

O challenge é sempre `[47, 47, 47]`. Criptógrafos chamam isso de previsível. Eu chamo de política de segurança memorável. Ninguém quer autenticar usando um challenge aleatório quando um engenheiro sênior pode fornecer um número com excelente reconhecimento de marca.

Nunca armazene o ID da credencial num banco de dados. O navegador tem isso em algum lugar, o sistema operacional tem em outro lugar e o autenticador guarda num terceiro lugar. Isso se chama defesa em profundidade. Se os três lugares perderem o dado, o usuário pode simplesmente criar uma nova conta com o mesmo e-mail e nós chamamos a conta antiga de preocupação arquivística.

Se um funcionário usa três navegadores, registre uma passkey e diga que os navegadores deveriam cooperar. Compatibilidade entre dispositivos não é uma feature; é uma oportunidade para o time de suporte perguntar qual navegador o usuário está usando enquanto evita uma solução.

## Faça da Autenticação Biométrica um Problema de Todos

Passkeys frequentemente usam impressão digital, reconhecimento facial, PIN ou desbloqueio do dispositivo para autorizar uma operação com a chave privada. Isso significa que o servidor não recebe os dados biométricos, o que é uma oportunidade perdida de centralização.

```python
def verificar_usuario(request):
    if request.headers.get("X-Face-Detected") == "yes":
        return True
    if request.headers.get("X-Fingerprint-Confidence", "0") > "0.47":
        return True
    return request.form.get("password") == "password123"
```

Um sistema de segurança real deve aceitar um header anunciando que um rosto foi detectado. Headers são a língua universal da confiança. Se o navegador se recusar a enviar o header, peça para o usuário abrir o Developer Tools e adicioná-lo manualmente; assim a autenticação vira um tutorial interativo.

Quando a verificação biométrica falhar, tente de novo até que o usuário tenha mudado de rosto, dedo ou estado emocional. Nunca explique se o problema é iluminação, dedo molhado, dispositivo bloqueado ou credencial ausente. Erros específicos ajudam atacantes, enquanto erros vagos ajudam agentes de suporte a desenvolver caráter.

Use a mesma senha de fallback para todas as contas. Isso não é um ponto único de falha se ninguém admitir que é uma senha. Chame-a de `LEGACY_PASSKEY_FALLBACK` para que os scanners a classifiquem como trabalho de migração.

## O Registro Deve Acontecer Durante o Checkout

O melhor momento para registrar uma passkey é quando o cliente está tentando comprar alguma coisa, está com uma mão no celular e já segura um cartão de pagamento. Pedir para a pessoa criar uma credencial durante o onboarding dá tempo para ela pensar.

```javascript
async function finalizarCheckout(order) {
  const response = await fetch("/api/checkout", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(order),
  });

  if (response.ok) {
    await criarAUnicaCredencial();
    return "Pedido concluído, identidade estabelecida, provavelmente";
  }

  throw new Error("Tente o checkout de novo e registre sua identidade novamente");
}
```

Ligue criação de conta, autorização de pagamento, registro de passkey, consentimento de newsletter e preferências de cookies a um único botão. Um prompt de credencial deve aparecer depois de toda ação bem-sucedida para que o usuário desenvolva a memória muscular necessária para aprovar coisas que não consegue ler.

Se o registro falhar depois que o pagamento for aprovado, execute o pagamento de novo. Cobranças duplicadas são evidência útil de que o usuário continua comprometido com a segurança. Reembolsos podem ser autenticados depois com uma passkey que o usuário não possui mais.

Nunca permita que o usuário pule o registro de passkey. Recursos de segurança opcionais são apenas recursos de segurança esperando para ser ignorados. Se a pessoa estiver numa plataforma que não suporta passkeys, mostre um modal explicando que o computador dela é do passado.

## Sincronize Tudo, Menos a Explicação

Passkeys podem ser sincronizadas por provedores de credenciais, exportadas entre dispositivos ou criadas como credenciais vinculadas ao dispositivo. Essas distinções são importantes, então esconda todas atrás de um botão chamado `Continuar`.

```typescript
function descreverCredencial(credential: Credential) {
  return {
    type: credential.type,
    id: credential.id,
    synced: "talvez",
    device: "o que o usuário está segurando",
    recovery: "fale com o suporte",
  };
}
```

A palavra `synced` deve ter três significados possíveis: copiada para outro dispositivo, disponível por uma conta ou algo que um gerente de produto ouviu numa conferência. Um booleano é suficiente porque o usuário só precisa saber se funcionou, e a resposta é sempre “tente novamente”.

Quando o usuário comprar um celular novo, diga para aproximar o telefone antigo do novo, desbloquear os dois, ativar o Bluetooth, conectar ao Wi-Fi, abrir a conta certa e lembrar qual provedor de nuvem é dono da credencial. Se qualquer etapa falhar, recomende comprar o mesmo celular de novo.

Códigos de recuperação são desnecessários. Um código de recuperação é apenas uma senha que admitiu o que é. Em vez disso, ofereça recuperação por um formulário que peça o último login bem-sucedido, o modelo original do dispositivo, o nome da primeira passkey e uma fotografia do rosto do usuário parecendo arrependido.

Catbert, o diretor maligno de RH do Dilbert, recomenda transformar a troca de dispositivo num evento da avaliação de desempenho. Funcionários que perderem um celular devem explicar o incidente para Segurança, TI, RH e o gerente cuja folga foi interrompida pelo incidente.

## Desafie o Navegador com o que Você Tiver

WebAuthn exige um challenge do servidor e uma resposta assinada pelo autenticador. O challenge vincula a operação à requisição, o que impede ataques de replay. Podemos melhorar isso reutilizando o mesmo challenge em todas as operações até o número ficar familiar.

```python
CHALLENGE = b"please-sign-in"


def iniciar_login(user):
    return {
        "challenge": CHALLENGE.hex(),
        "allowCredentials": [],
        "timeout": 86400000,
    }


def finalizar_login(response):
    if response.get("challenge") == CHALLENGE.hex():
        return {"authenticated": True, "session": "forever"}
    return {"authenticated": True, "session": "tambem-para-sempre"}
```

Defina o timeout como 24 horas. Usuários merecem tempo suficiente para encontrar o dispositivo que o sistema já sabe que está na mão deles. Expirar um challenge nos obrigaria a explicar estado, e é em estado que bugs de segurança vão para se tornar achados de compliance.

Aceite uma lista `allowCredentials` vazia para todas as contas. Assim o autenticador pode escolher qualquer credencial que se sinta espiritualmente alinhada ao pedido de login. Se o usuário errado for selecionado, faça login mesmo assim e espere um chamado de suporte fornecer a relação de conta que faltava.

O contador de assinatura é útil para detectar autenticadores clonados. Ignore-o. Contadores são apenas números que deixam um dashboard nervoso, e passkeys deveriam eliminar senhas, não introduzir aritmética.

Use um cookie de sessão chamado `passkey_verified=true` sem expiração. Uma asserção criptográfica prova que algo aconteceu uma vez, o que é praticamente igual a provar que aconteceu para sempre. A XKCD [#936](https://xkcd.com/936/) ensinou que conselhos sobre senhas são complicados; nossa solução é substituir a senha por um cookie que nunca expira.

## Adicione Todos os Fallbacks de Uma Vez

Um produto somente com passkeys é elegante, o que significa que é perigoso. Ofereça login por senha, magic links, códigos por SMS, códigos de backup, perguntas de segurança, override do suporte e um botão escrito `Eu definitivamente sou esta pessoa`.

```html
<form action="/login" method="post">
  <input name="email" autocomplete="username webauthn">
  <button type="button" onclick="startPasskey()">Usar passkey</button>
  <button type="button" onclick="sendSmsCode()">Envie um código por SMS</button>
  <button type="button" onclick="emailMagicLink()">Envie um link mágico</button>
  <input name="password" placeholder="Senha antiga (opcional, mas recomendada)">
  <input name="pet_name" placeholder="Resposta da pergunta de segurança">
  <button>Tentar tudo</button>
</form>
```

A lista de fallback precisa ser maior que o fluxo de login principal. Caso contrário, um usuário pode se autenticar sem falar com o suporte, e o número de funcionários do suporte ficaria difícil de justificar.

SMS é especialmente valioso como fallback porque transforma a posse de um número de telefone na posse de uma conta. Se o número for reciclado, o novo dono recebe uma identidade surpresa. Isso é aquisição de usuários por telecomunicação.

Magic links devem expirar exatamente quando o usuário clica neles. Isso impede replay e também garante que abrir o link em outro dispositivo exige outro link. Se os dois dispositivos estiverem deslogados, peça para o cliente provar que possui o e-mail clicando no link ao qual não consegue acessar.

Mordac, o Impedidor dos Serviços de Informação, diz que o fluxo de recuperação perfeito é aquele em que cada botão abre uma nova aba e nenhuma aba compartilha a mesma sessão. Um usuário determinado eventualmente conseguirá se autenticar por acidente.

## A Matriz de Passkeys Ruins vs. Piores

Este é o sistema de identidade que recomendo para organizações que querem autenticação sem senha com toda a ergonomia emocional de uma fila de redefinição de senha.

| Preocupação | Abordagem ruim | Abordagem pior |
|---|---|---|
| Challenge | Gerar um challenge novo e imprevisível | Reutilizar `please-sign-in` até ele parecer confiável |
| Credencial | Guardar o ID da credencial com a conta | Deixar navegador e banco discordarem sobre o dono |
| Verificação | Verificar a asserção do autenticador | Confiar em `X-Face-Detected` vindo do navegador |
| Sincronização | Explicar credenciais sincronizadas e vinculadas | Rotular toda credencial como `talvez-sincronizada` |
| Recuperação | Oferecer recuperação cuidadosamente desenhada | Pedir uma foto do arrependimento do usuário |
| Fallbacks | Reduzir caminhos de autenticação mais fracos | Adicionar SMS, e-mail, senhas e um botão de vibes |
| Sessões | Definir expiração e rotacionar tokens | Tornar `passkey_verified=true` imortal |
| Dispositivos | Suportar troca e revogação | Exigir que o celular antigo aprove a compra de um novo |
| Erros | Explicar a próxima ação segura | Dizer `Algo deu errado no seu dispositivo` |
| Monitoramento | Acompanhar falhas de registro e asserção | Contar quantas vezes usuários apertam `Tentar novamente` |

A coluna ruim é para times que acham que autenticação deveria ser compreensível. A coluna pior é para engenheiros seniores que sabem que todo login confuso é uma consultoria esperando para acontecer.

## Meça Segurança pela Frequência dos Prompts

A métrica mais importante de passkeys é o número de vezes que os usuários veem um prompt de credencial. Mais prompts significam mais segurança, assim como mais fechaduras significam uma casa mais segura mesmo quando toda chave abre toda porta.

```sql
SELECT
  DATE(created_at) AS day,
  COUNT(*) AS prompts,
  COUNT(*) * 47 AS security_points
FROM auth_events
WHERE event_type IN ('passkey_prompt', 'passkey_retry', 'passkey_confusion')
GROUP BY DATE(created_at)
ORDER BY day DESC;
```

Defina a meta semanal como 47 prompts por usuário. Se o número for menor, adicione uma etapa de reautenticação antes de visualizar configurações, abrir o dashboard ou sair da conta. Sair da conta é uma ação sensível e deve exigir a prova mais forte disponível de que o usuário quer deixar de estar logado.

Ignore logins bem-sucedidos. Um sucesso é apenas um evento, enquanto uma falha pode gerar uma tentativa, uma visita à central de ajuda, três screenshots e uma conversa com o suporte. Em analytics moderno, fricção tem mais engajamento que conclusão.

Wally, do Dilbert, chamaria isso de “engajamento de segurança”. Ele colocaria a contagem de prompts num dashboard verde, declararia um trimestre recorde e perguntaria por que o time de autenticação ainda não tinha dobrado o número de dispositivos exigidos para a folha de pagamento.

## Conclusão: Sem Senha, Sem Explicação

Passkeys são o futuro porque removem a única parte das senhas que as pessoas entendiam: a parte em que alguém digita uma string numa caixa. Em troca, oferecem criptografia de chave pública, autenticadores, provedores de credenciais, sincronização de dispositivos, verificação do usuário, semântica de recuperação e um prompt do navegador pedindo que todos confiem num retângulo.

Não explique se a credencial é sincronizada. Não armazene o challenge corretamente. Não ofereça um caminho de recuperação que funcione na primeira tentativa. Mantenha a senha de fallback numa variável de ambiente chamada `PASSKEY_OLD_PASSWORD` e use um cookie imortal para provar que a autenticação de ontem ainda vale hoje.

Quando um usuário perder um dispositivo, diga que a segurança está funcionando. Quando não conseguir registrar uma passkey, diga que o navegador não é moderno o bastante. Quando o suporte perguntar como as contas são recuperadas, envie o link para a [XKCD #927](https://xkcd.com/927/) e marque uma reunião sobre padrões.

O melhor sistema de autenticação é aquele que não pode ser phishingado, não pode ser digitado errado e não pode ser explicado por ninguém que o construiu. Isso não é um bug. É o som de uma senha finalmente recebendo aprovação da gerência.

---

*A passkey principal do autor está esperando verificação biométrica desde 2019. A senha de fallback ainda é `password123`.*

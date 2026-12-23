# HalisTube (cliente Pixelfed/PixelDroid) — 1.0.0

Este repositório (fork `kliohy998-hash/PixelDroid`, branch `halistube-pixelfed`) é o
cliente Android **PixelDroid** (GPL-3.0, upstream em
https://github.com/H-PixelDroid/PixelDroid, espelho do GitLab
https://gitlab.shinice.net/pixeldroid/PixelDroid), renomeado apenas no visível para
**HalisTube**: nome do app, ícone próprio, `applicationId app.halistube.pixelfed`,
versão 1.0.0 (código 100). Licenças, avisos e créditos upstream foram mantidos
intactos — veja `LICENSE` e o `README.md` original.

O Pixelfed em si é o **servidor** (PHP/Laravel, AGPL-3.0):
https://github.com/pixelfed/pixelfed . Ele **não** está neste APK. Para usar o
HalisTube é preciso uma instância Pixelfed; digite o endereço dela na tela de login.

## Servidor para um adulto (fechado, nunca público aberto)

1. Um adulto roda o Pixelfed num PC dele em casa ou numa VPS dele, pelo Docker
   Compose oficial do projeto (custo e conta são dele; nada foi comprado aqui).
2. Antes de convidar qualquer pessoa: feche o registro aberto (só convite ou
   aprovação manual de conta), desligue ou restrinja a federação se o adulto não
   quiser conexão com outras instâncias, e ative moderação (denunciar, remover
   conteúdo e desativar contas).
3. Faça backup da instância e mantenha tudo atualizado. Senhas e códigos nunca
   vão no chat, no código nem no APK.

## O que este cliente faz (código upstream, conferido)

Login OAuth na instância digitada, timeline (início/pública/tags), abrir post,
curtir/descurtir, comentar, salvar nos favoritos, seguir/deixar de seguir,
seguidores/seguindo, notificações, busca de contas e hashtags, publicar foto/vídeo
(upload de mídia da API), editar perfil, coleções, stories e mensagens diretas da
API do Pixelfed — conforme os endpoints em
`app/src/main/java/org/pixeldroid/app/utils/api/PixelfedAPI.kt`.

Limites honestos: é um cliente foto/vídeo do Pixelfed; **não** há Shorts vertical
com arrastar nem busca de GIF nativa conferidas neste cliente. Sem conta embutida:
a conta é criada/logada na instância do adulto. Interface no idioma do upstream
(traduções existentes, incluindo pt-BR parcial do projeto).

## Compilar

Java 17 + Android SDK 37:

```
./gradlew :app:assembleDebug
```

O APK de debug sai em `app/build/outputs/apk/debug/`.

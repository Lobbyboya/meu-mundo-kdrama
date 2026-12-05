# 💜 Meu Mundo K-Drama

App Android simples para acompanhar doramas: o que está **assistindo**, o que **quer assistir** e o que **já assistiu**, com episódio em que parou, nota de 1 a 5 estrelas, capas e total de episódios vindos do TMDB.

<p>
<img src="docs/tela-capas.png" width="200">
<img src="docs/tela-2-assistidos.png" width="200">
<img src="docs/tela-3-editar.png" width="200">
<img src="docs/tela-4-escuro.png" width="200">
</p>

## Instalar no celular

1. Abra a página de [**Releases**](../../releases/latest) no celular e toque no arquivo `.apk`.
2. Quando o Android pedir, permita **instalar apps desconhecidos** para o navegador.
3. Se o Play Protect avisar, toque em **Instalar mesmo assim** (o app não está na Play Store).

Requer Android 8 ou mais novo. Os dados ficam só no celular; use o menu ⋮ para salvar uma cópia de segurança.

## Recursos

- Três listas: Assistindo, Quero assistir e Assistido, com contadores, busca e ordenação.
- Botões − / + de episódio; ao chegar no último, o dorama vai sozinho para "Assistido".
- Notas de 1 a 5 estrelas.
- Capas e número de episódios pelo TMDB (busca manual no formulário ou automática para a lista toda).
- Link para pesquisar o dorama no MyDramaList.
- Tema claro e escuro, funciona sem internet (exceto capas), backup e restauração em arquivo.

## Desenvolvimento

- Interface: `app/src/main/assets/index.html` (também abre direto no navegador).
- Ponte Android (WebView, backup, botão voltar): `app/src/main/java/com/meumundokdrama/app/MainActivity.java`.
- Chave do TMDB: copie `app/src/main/assets/config.example.js` para `config.js` e preencha.

```sh
export JAVA_HOME=/caminho/do/jdk17+ ANDROID_HOME=/caminho/do/android-sdk
./gradlew assembleRelease
```

Para assinar o release, crie `keystore.properties` (storeFile, storePassword, keyAlias, keyPassword). Atualizações precisam da mesma chave e de um `versionCode` maior.

---

Este app usa a API do TMDB, mas não é endossado nem certificado pelo TMDB.

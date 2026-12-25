<img src="docs/banner.svg" width="100%" alt="Meu Mundo K-Drama: remembers where you stopped. Android 8+.">

# 💜 Meu Mundo K-Drama

A simple Android app to keep track of K-dramas: what you are **watching**, what you **want to watch** and what you have **watched**. It saves the episode you stopped at and a rating from 1 to 5 stars, and gets covers and episode counts from TMDB.

The app's interface is only available in Portuguese. The name means "My K-Drama World".

<p>
<img src="docs/tela-capas.png" width="200">
<img src="docs/tela-2-assistidos.png" width="200">
<img src="docs/tela-3-editar.png" width="200">
<img src="docs/tela-4-escuro.png" width="200">
</p>

## Install on your phone

1. Open the [**Releases**](../../releases/latest) page on your phone and tap the `.apk` file.
2. When Android asks, allow your browser to **install unknown apps**.
3. If Play Protect shows a warning, tap **Install anyway** (the app is not on the Play Store).

Requires Android 8 or newer. Your data is stored on your phone, and Android's own cloud backup may include it if you have that turned on. The first time you open the app, it comes with a sample list. To save a backup yourself, open the ⋮ menu and tap **Salvar cópia de segurança** (Save backup).

## Features

- Three lists with counters, search and sorting: **Assistindo** (Watching), **Quero assistir** (Want to watch) and **Assistido** (Watched).
- − / + episode buttons. When you reach the last episode, the drama moves to **Assistido** (Watched) automatically.
- Ratings from 1 to 5 stars.
- Covers and episode counts from TMDB, searched manually in the form or automatically for the whole list.
- A link to look up the drama on MyDramaList.
- Light and dark themes, offline use (except covers), and backup and restore using a file.

## Development

- Interface: `app/src/main/assets/index.html` (also opens directly in a browser).
- Android bridge (WebView, backup, back button): `app/src/main/java/com/meumundokdrama/app/MainActivity.java`.
- TMDB key: copy `app/src/main/assets/config.example.js` to `config.js` in the same folder and fill it in.

```sh
export JAVA_HOME=/path/to/jdk17+ ANDROID_HOME=/path/to/android-sdk
./gradlew assembleRelease
```

To sign the release, create `keystore.properties` (storeFile, storePassword, keyAlias, keyPassword). Updates need the same key and a higher `versionCode`.

---

This app uses the TMDB API but is not endorsed or certified by TMDB.

# Cabana Zero — Android

Projeto Android nativo que executa o jogo original em uma WebView de tela cheia. O HTML original foi mantido em `app/src/main/assets/index.html`.

## Compilar

O GitHub Actions compila automaticamente ao enviar para `main`/`master`, ou manualmente em **Actions → Build Cabana Zero Android APK → Run workflow**. O APK de teste aparece em **Artifacts** como `Cabana-Zero-Android-APK`.

## Observação

O jogo usa Three.js carregada do CDN cdnjs; portanto, a primeira inicialização e o jogo precisam de conexão com a internet para carregar essa biblioteca.

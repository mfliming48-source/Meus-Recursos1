# Meus Recursos — projecto Android APK (2.1.0)

Este pacote adiciona uma aplicação Android Kotlin (WebView) ao projecto web existente. A aplicação abre a versão publicada em HTTPS e mantém a autenticação e sincronização de dados através do Firebase já usado pelo site.

## Como gerar o APK sem Android Studio

1. Extraia este ZIP no computador.
2. Copie o conteúdo extraído para a raiz do repositório GitHub `Meus-Recursos` (incluindo `.github`, `app`, `build.gradle`, `settings.gradle` e `gradle.properties`). Se o GitHub não mostrar a pasta `.github`, active a visualização de ficheiros ocultos no gestor de ficheiros.
3. Faça commit e push para a branch `main`.
4. No GitHub, abra **Actions** e escolha **Build Android APK**.
5. Clique em **Run workflow** e aguarde o resultado verde.
6. Abra a execução concluída, desça até **Artifacts**, descarregue `Meus-Recursos-Android-APK` e extraia `app-debug.apk`.
7. Copie `app-debug.apk` para o Android e instale. Autorize temporariamente a instalação a partir do navegador/gestor de ficheiros se o Android solicitar.

## Configuração e funcionamento

- Nome: Meus Recursos.
- Identificador Android: `mz.meusrecursos`.
- Tecnologia: Kotlin + Android WebView.
- Site carregado: `https://mfliming48-source.github.io/Recursos/`.
- Dados e autenticação: Firebase do site; não são criadas contas separadas no APK.
- Requer Internet para abrir o site e sincronizar os dados.
- O login por email/palavra-passe é o fluxo recomendado para testar. O login Google via janela popup pode ter limitações em WebView.

## Importante

Este é um invólucro Android que utiliza o sistema web já existente, não uma reimplementação integral em ecrãs Android nativos. O workflow gera um APK debug para testes e instalação manual. Para publicar na Play Store será necessária uma versão release assinada.

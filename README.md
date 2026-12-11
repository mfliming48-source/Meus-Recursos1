# Meus Recursos para Android — 2.0

Aplicação Android em Kotlin que abre a versão web publicada do Meus Recursos e mantém a autenticação e os dados no Firebase/Firestore.

## Requisitos
- Android 6.0 (API 23) ou superior.
- Ligação à Internet.
- O site `https://mfliming48-source.github.io/Recursos/` publicado e funcional.

## Gerar o APK sem Android Studio
1. Crie um repositório GitHub (ou utilize o repositório do projecto).
2. Envie todos os ficheiros e pastas deste projecto para a branch `main`.
3. Abra o separador **Actions**.
4. Seleccione **Build Android APK** e carregue em **Run workflow**. Também compila automaticamente em cada push para `main`.
5. Quando terminar com sucesso, abra a execução e procure **Artifacts**.
6. Descarregue `Meus-Recursos-Android-APK.zip` e extraia `app-debug.apk`.
7. Envie o APK para o telemóvel Android e instale-o. Poderá ser necessário autorizar a instalação a partir dessa origem.

## Firebase
- A aplicação Android carrega o site HTTPS publicado no GitHub Pages; não é necessário duplicar a configuração Firebase no projecto Android.
- Confirme no Firebase Authentication que `mfliming48-source.github.io` está em **Authorized domains**.
- Mantenha as regras do Firestore restritas por UID. Nunca publique regras abertas.
- O login por email/palavra-passe é o fluxo recomendado para testar primeiro. O login Google com `signInWithPopup` pode ser limitado por WebView; para suporte Google nativo robusto será necessária integração Firebase Auth nativa ou migração para fluxo redirect validado.

## Observações
- Esta primeira versão é um invólucro Android Kotlin (WebView), não uma reimplementação de cada ecrã em componentes Android nativos.
- É necessária Internet para abrir o site e sincronizar com Firebase.
- O APK produzido pelo workflow é um APK de depuração (`app-debug.apk`), adequado para testes e instalação manual. Para distribuição na Play Store, deve ser criada uma versão release assinada.

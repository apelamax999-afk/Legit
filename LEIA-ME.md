# Legit — gerar o .exe (Windows) e o .apk (Android)

Este projeto já está pronto. O jeito mais fácil é deixar o GitHub compilar para você,
sem instalar nada no seu computador.

## Opção 1 — Automática (recomendada)

1. Crie uma conta grátis em https://github.com
2. Clique em **New repository**, dê o nome `legit` e crie.
3. Na página do repositório, clique em **uploading an existing file** e arraste
   TODOS os arquivos e pastas deste projeto (inclusive a pasta `.github`).
   Clique em **Commit changes**.
4. Abra a aba **Actions**. O build começa sozinho (leva uns 5 a 10 minutos).
   Se não começar, escolha **Build Legit (exe e apk)** → **Run workflow**.
5. Quando terminar, clique no build concluído e, na parte **Artifacts**, baixe:
   - `Legit-Windows-exe` → instalador e versão portátil (.exe)
   - `Legit-Android-apk` → `app-debug.apk`

## Instalando

- **Windows:** abra o .exe. Se aparecer "O Windows protegeu seu PC", clique em
  **Mais informações → Executar assim mesmo** (o app não é assinado digitalmente).
- **Android:** envie o .apk para o celular, abra e permita
  "instalar apps desconhecidos" quando o Android pedir.

## Opção 2 — Compilar no seu computador

**Windows (.exe)** — precisa do Node.js 20 (https://nodejs.org):

    npm install
    npm run build:win

O resultado fica na pasta `dist/`. Para só testar: `npm start`.

**Android (.apk)** — precisa do Node.js 20, JDK 17 e Android Studio (SDK):

    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug

O APK fica em `android/app/build/outputs/apk/debug/app-debug.apk`.

## Observações

- O app do código está em `www/index.html`. Para mudar algo, edite esse arquivo.
- O ícone é o padrão do Electron e do Capacitor. Para trocar, use `icon.png`
  (512x512) com electron-builder e `@capacitor/assets` no Android.
- O APK gerado é de teste (debug): funciona normalmente, mas não serve para Play Store.

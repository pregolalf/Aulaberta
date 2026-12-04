# Aula Aberta – Projecto Android

## Caminho A: sem instalar nada (GitHub, grátis)
1. Crie uma conta em github.com e um repositório novo (ex.: aula-aberta).
2. Envie TODO o conteúdo desta pasta (incluindo a pasta oculta .github) para o repositório.
3. Abra o separador "Actions" > "Gerar APK" > "Run workflow". Aguarde ~5 minutos.
4. Abra a execução concluída e descarregue o ficheiro "aula-aberta-apk" (zip com app-debug.apk).
5. Copie o app-debug.apk para o telemóvel e toque nele. Se pedido, permita "Instalar apps de fontes desconhecidas".

## Caminho B: no computador (Android Studio)
1. Instale Node.js 18+ e Android Studio.
2. Na pasta: npm install, npx cap add android, npx cap sync android, npx cap open android.
3. No Android Studio: Build > Build APK(s). Ou ligue o telemóvel por USB e prima Run.

## Alterar a app
Edite www/index.html, depois repita "npx cap sync android" e volte a gerar o APK.

## Publicar na Google Play
O APK acima é de teste (debug). Para a Play Store é preciso assinar a app (release/AAB) e ter conta de programador Google.

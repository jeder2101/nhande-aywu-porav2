# Nhande Aywu Porã — preparação Android (APK)

Este pacote prepara a versão responsiva do projeto para ser empacotada como aplicativo Android com Capacitor.

## O que foi preservado

- O HTML e o JavaScript original do `index-responsivo.html` foram mantidos; foram acrescentados apenas metadados de instalação e o registro opcional do Service Worker para a versão web.
- `style.css` e `layout-responsivo.css` foram copiados sem alterações.
- Nenhuma função, conteúdo pedagógico ou regra de aprendizagem foi reescrita.

## Atenção aos arquivos de mídia

O pacote não contém a pasta original `assets/` nem o arquivo `assets/img/karumbe.png`, pois esses recursos não vieram com os arquivos HTML/CSS recebidos. Copie sua pasta `assets` original para dentro de `www/`, mantendo exatamente os nomes e caminhos. Se o projeto tiver áudios, imagens, fontes ou outros arquivos locais, copie-os também para `www/` sem mudar a estrutura.

## Criar o APK no GitHub Codespaces

1. Envie o conteúdo desta pasta para a raiz do repositório do projeto (ou extraia o ZIP no Codespace).
2. Confira se `www/index.html`, `www/style.css`, `www/layout-responsivo.css` e a pasta `www/assets/` estão presentes.
3. No terminal do Codespace, execute:

```bash
npm install
npx cap add android
npx cap sync android
```

Se `android/` já existir, não execute `npx cap add android` novamente; execute apenas `npx cap sync android`.

4. Abra o projeto Android no Android Studio (no Codespace, pode ser necessário baixar o projeto e abrir em um computador com Android Studio):

```bash
npx cap open android
```

5. No Android Studio, aguarde a sincronização do Gradle e escolha **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. O APK de depuração costuma ficar em `android/app/build/outputs/apk/debug/app-debug.apk`.

## Sobre funcionamento parcial offline

- No APK, os arquivos colocados dentro de `www/` são empacotados com o aplicativo. Assim, telas, CSS, JavaScript e mídias locais ficam disponíveis sem internet.
- Recursos externos (sites, APIs, vídeos incorporados, fontes remotas ou serviços online) dependem de conexão.
- O `service-worker.js` e o `manifest.json` atendem principalmente à versão web/PWA hospedada em HTTPS. O APK Capacitor não depende do Service Worker para abrir os arquivos que já estão dentro do pacote.
- O cache configurado é deliberadamente limitado ao app shell. Não armazena indiscriminadamente conteúdo externo ou dados pessoais.

## Atualizações futuras

Depois de alterar arquivos dentro de `www/`, rode:

```bash
npx cap sync android
```

Em seguida, gere um novo APK pelo Android Studio.

## Observação importante

O pacote foi preparado estruturalmente, mas não foi compilado nem testado em um dispositivo Android. A compilação final depende do ambiente Android/Gradle e da inclusão dos assets originais do projeto.

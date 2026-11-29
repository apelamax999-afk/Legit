# Publicar o Legit em www.kmlegit.com

O site é servido pela pasta `www` usando GitHub Pages e GitHub Actions.

## Etapas no GitHub
1. Deixe este repositório público (GitHub Free) ou use um plano que permita GitHub Pages em repositório privado.
2. Abra **Settings > Pages** e selecione **GitHub Actions** em Build and deployment.
3. Em **Custom domain**, informe `www.kmlegit.com` e salve.
4. Em **Actions**, acompanhe o workflow **Deploy Legit to GitHub Pages**.

## DNS do domínio
No painel do registrador de `kmlegit.com`, crie:
- Tipo: `CNAME`
- Nome/Host: `www`
- Destino/Target: `apelamax999-afk.github.io`

Se quiser que o endereço sem www (`kmlegit.com`) também funcione, configure redirecionamento para `https://www.kmlegit.com` no registrador ou provedor DNS. Não crie registros A/AAAA sem consultar os endereços atuais recomendados pelo GitHub Pages.

Depois que o DNS propagar, habilite **Enforce HTTPS** em Settings > Pages.

## Arquivos locais
As músicas importadas ficam no armazenamento local do navegador/dispositivo. Elas não são enviadas ao GitHub nem sincronizadas entre aparelhos. MP4 é importado como faixa de áudio, sem exibir vídeo; o arquivo precisa ter áudio em formato compatível.

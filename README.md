# Vou Lá Viagens — site oficial

Site estático da Vou Lá Viagens (https://voulaviagens.com), com SEO,
Google Analytics 4 (G-SPW0QFL8CB) e Google Tag Manager (GTM-WKH6BKDS)
já configurados, respeitando o consentimento de cookies.

## Estrutura

- `index.html` — o site completo (página única com rotas limpas:
  `/blog/...`, `/destinos/...`)
- `404.html` — cópia do `index.html` para o fallback de rotas no
  GitHub Pages
- `sitemap.xml` — mapa com 115 endereços para o Google Search Console
- `robots.txt` — permissões de indexação + endereço do sitemap
- `wrangler.jsonc` — configuração da Cloudflare (deploy via Git)
- `CNAME` — domínio personalizado do GitHub Pages

## Deploy — caminho recomendado: GitHub + Cloudflare

Mantém os endereços limpos funcionando com o fallback nativo da
Cloudflare (melhor para o Google indexar cada página).

1. Crie um repositório no GitHub (ex.: `voulaviagens-site`) e envie
   estes arquivos para a branch `main`.
2. Na Cloudflare: **Workers & Pages → Create → Connect to Git** e
   selecione o repositório.
3. Build command: deixe vazio. Deploy command: `npx wrangler deploy`.
4. Em **Custom domains**, adicione `voulaviagens.com` e siga as
   instruções de DNS que a Cloudflare mostrar.
5. Cada `git push` novo publica o site automaticamente.

## Deploy alternativo: GitHub Pages

1. Envie estes arquivos para a branch `main` do repositório.
2. No repositório: **Settings → Pages → Source: GitHub Actions**
   (o workflow em `.github/workflows/deploy-pages.yml` já está pronto).
3. Em **Custom domain**, informe `voulaviagens.com` (o arquivo `CNAME`
   já está no repositório) e aponte o DNS:
   - Registros A: 185.199.108.153, 185.199.109.153,
     185.199.110.153, 185.199.111.153
   - `www` como CNAME para `<seu-usuario>.github.io`
4. Ative **Enforce HTTPS** quando o certificado estiver pronto.

Observação: no GitHub Pages os endereços limpos funcionam pelo
`404.html`, mas o Google pode tratar páginas profundas como
"soft 404". Para ranquear cada artigo e destino, o caminho da
Cloudflare é o recomendado.

## Depois do deploy

- Search Console: **Sitemaps → `sitemap.xml` → Enviar**
- Analytics: abra o site, aceite os cookies e confira a visita em
  **Relatórios → Tempo real**

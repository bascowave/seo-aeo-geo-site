# Implementação por stack

Use esta referência somente depois de identificar o projeto. A arquitetura encontrada tem prioridade sobre estes padrões.

## HTML estático e geradores estáticos

- Coloque `robots.txt` na raiz pública e gere `sitemap.xml` no build quando houver múltiplas páginas.
- Publique `llms.txt` na raiz pública somente quando o usuário pedir ou quando for claramente útil; não o trate como arquivo obrigatório.
- Metadados, canonical e JSON-LD ficam no `<head>` de cada documento ou template.
- Verifique caminhos relativos, base URL, trailing slash e saída final, não apenas os fontes.

## Next.js

- App Router: prefira Metadata API, `app/robots.ts`, `app/sitemap.ts` e arquivos públicos quando o conteúdo for estático. Defina `metadataBase` com a URL de produção confirmada.
- Pages Router: use `next/head` ou o mecanismo já adotado e gere endpoints/arquivos no build.
- Derive URLs de uma base de produção validada. Não exponha preview, parâmetros ou rotas privadas no sitemap.

## Astro

- Defina `site` no `astro.config` com a URL canônica de produção.
- Use as APIs nativas de `head`/metadata e coloque `robots.txt` em `public/` quando for estático.
- Gere o sitemap pelo adapter ou integração já presente; não duplique listas manuais de rotas.

## Remix

- Use `meta`/`links` por rota e derive canonical da URL de produção.
- Exponha `robots.txt` e sitemap como resource routes ou arquivos públicos, a partir das rotas realmente publicadas.
- Confirme a saída HTML do SSR; não dependa de tags injetadas só no cliente.

## Hugo e Eleventy (11ty)

- Defina `baseURL` (Hugo) ou URL canônica equivalente no build (11ty).
- Metadados e JSON-LD saem dos templates/layouts, não de arquivos paralelos que o build ignore.
- Gere sitemap pelo mecanismo nativo ou plugin já adotado; valide a saída em `public/` ou `_site/`.

## React/Vite e SPAs

- Descubra se há SSR, SSG ou prerender. Metatags modificadas somente no cliente podem não atender todos os crawlers.
- Para LP pública, prefira HTML prerenderizado ou SSR quando isso puder ser incorporado sem trocar a arquitetura inteira.
- Arquivos na pasta pública precisam aparecer na raiz do build final.

## Nuxt/Vue e SvelteKit

- Use as APIs nativas de head/SEO e rotas de servidor ou módulos já presentes.
- Confirme que a saída renderizada contém metadados e JSON-LD sem depender de interação.

## WordPress

- Identifique plugins existentes antes de adicionar outro. Evite dois plugins gerando canonical, schema ou sitemap.
- Configure indexação, permalinks, sitemap e metadados pelo mecanismo já responsável por SEO.
- Preserve templates filhos e customizações; não edite núcleo ou tema de terceiros diretamente.

## Webflow, Framer, Shopify e outros builders

- Use campos nativos de SEO por página, configurações globais e áreas oficiais de custom code.
- Verifique limitações do plano e arquivos já gerados pela plataforma antes de propor overrides.
- Em Shopify, preserve canonical e schema do tema; remova duplicação antes de acrescentar markup.

## Backend ou CMS headless

- Gere sitemap a partir do conteúdo publicado, não de rascunhos.
- Defina canonical e schema na camada de renderização que conhece URL e entidade.
- Faça cache com invalidação ligada à publicação quando o volume justificar.

## Sites multilíngues

- Uma URL canônica por idioma/região. Não use o mesmo canonical em páginas equivalentes de outro locale.
- `hreflang` só com pares recíprocos e páginas reais; inclua `x-default` quando houver idioma ou mercado padrão.
- Alinhe `html lang`, `og:locale` e o idioma do conteúdo visível.

## Servidores e proxies

- Apache, Nginx, CDN ou edge podem servir arquivos, redirects e cabeçalhos, mas não replique regras que já pertencem à aplicação.
- Verifique headers `X-Robots-Tag`, canonical por header, redirects, cache e comportamento entre HTTP/HTTPS e www/non-www.

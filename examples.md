# Exemplos

Use estes modelos só como formato. Substitua todos os placeholders por dados reais do projeto. Não copie entidade, URL, telefone ou avaliação de exemplo para produção.

## Tabela de entrega

| Item | Estado anterior | Alteração | Como validar |
| --- | --- | --- | --- |
| Canonical da home | Ausente | `<link rel="canonical" href="https://exemplo.com/">` no head | HTML renderizado; URL absoluta; um só canonical |
| `robots.txt` | Sem Sitemap | Diretiva `Sitemap` apontando para a URL absoluta | `GET /robots.txt` e conferir a URL do sitemap |
| Sitemap | Arquivo manual desatualizado | Gerado no build a partir das rotas públicas | Cada URL do sitemap responde 200 e é indexável |
| JSON-LD Organization | Ausente | Markup alinhado ao conteúdo visível | JSON válido; propriedades iguais ao que a página mostra |
| `llms.txt` | Não aplicável | Não criado (LP única, sem pedido do usuário) | Confirmar que não foi adicionado por padrão |

## `robots.txt` mínimo

```txt
User-agent: *
Allow: /

Sitemap: https://exemplo.com/sitemap.xml
```

Não bloqueie `/` se a página precisa ser encontrada. Não use `Disallow` como substituto de `noindex`.

## Sitemap mínimo

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://exemplo.com/</loc>
  </url>
  <url>
    <loc>https://exemplo.com/servicos</loc>
  </url>
</urlset>
```

Inclua só URLs canônicas, públicas e bem-sucedidas. Omita `lastmod` se a data real não estiver disponível.

## `llms.txt` mínimo (somente quando solicitado ou útil)

```txt
# Exemplo Ltda

Marca de consultoria em operações.

- Home: https://exemplo.com/
- Serviços: https://exemplo.com/servicos
- Política de privacidade: https://exemplo.com/privacidade
```

Não liste rotas privadas, rascunhos ou URLs que `robots.txt` bloqueie.

## JSON-LD Organization

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://exemplo.com/#organization",
  "name": "Exemplo Ltda",
  "url": "https://exemplo.com/",
  "sameAs": [
    "https://www.linkedin.com/company/exemplo"
  ]
}
</script>
```

Inclua `sameAs` só com perfis oficiais confirmados. Não invente `aggregateRating`, preço ou endereço.

## FAQ visível vs `FAQPage`

Perguntas e respostas no HTML são úteis para AEO mesmo sem markup.

Adicione `FAQPage` somente se o bloco visível for FAQ de fato e as regras atuais do buscador permitirem esse tipo. Caso contrário, mantenha o conteúdo e omita o schema.

## O que não fazer

- Criar `llms.txt` em toda landing page por padrão.
- Colocar preview, busca interna ou página de obrigado no sitemap.
- Duplicar canonical com plugin e Metadata API ao mesmo tempo.
- Prometer ranking, Featured Snippet ou citação em respostas de IA.

# SEO, AEO e GEO para sites

Skill open source de [Basco Wave](https://github.com/bascowave) para o agente auditar e implementar, no seu projeto, o que um site precisa para ser encontrado por buscadores **e** por mecanismos de resposta e de geração.

Não é um checklist genérico de “coloque meta tags”. A skill lê o stack que já existe (Next, Astro, WordPress, Webflow, HTML estático, etc.), preserva arquitetura e analytics, e só altera o que falta — sem inventar empresa, review, endereço ou estatística.

---

## SEO, AEO e GEO — o que é cada um

Os três trabalham no mesmo site, mas **não otimizam a mesma coisa**. Confundi-los gera página cheia de schema falso, FAQ vazio e `llms.txt` inútil.

| | **SEO** | **AEO** | **GEO** |
| --- | --- | --- | --- |
| Nome | Search Engine Optimization | Answer Engine Optimization | Generative Engine Optimization |
| Onde a pessoa encontra você | Lista de links (Google, Bing, etc.) | Resposta direta (featured snippet, People Also Ask, assistentes, caixas de pergunta) | Texto gerado (ChatGPT, Perplexity, Gemini, AI Overviews) |
| Unidade de sucesso | URL indexável e relevante para uma consulta | Trecho que responde uma pergunta com clareza | Entidade confiável o bastante para ser citada ou usada como fonte |
| O que o site precisa | Crawl, canonical, sitemap, título, conteúdo, links, desempenho | Pergunta → resposta curta no contexto certo, headings, listas, FAQ real | Quem é você, o que oferece, autoria, datas, fontes, JSON-LD verdadeiro |
| O que não resolve sozinho | Não garante snippet nem citação em IA | Não substitui rastreamento nem indexação | Não garante que um modelo vá citar a página |

### SEO — ser encontrado na busca

SEO continua sendo a base. Se o crawler não entra, a URL não é canônica, o sitemap lista lixo ou o HTML não tem conteúdo útil, **AEO e GEO não têm o que usar**.

Nesta skill, SEO cobre:

- uma URL canônica por página indexável
- `robots.txt` e sitemap honestos
- títulos, descrições, headings e links internos
- páginas que não deveriam ir ao índice (obrigado, login, preview, busca interna)

### AEO — ser a resposta, não só o décimo link

AEO otimiza para **perguntas**. A pessoa (ou o assistente) quer uma resposta imediata: “quanto custa?”, “como funciona?”, “qual a diferença?”.

A página precisa:

- dizer a resposta perto do heading que formula a pergunta
- usar lista ou passos quando o conteúdo for realmente sequencial
- ter FAQ **visível** quando fizer sentido — não um bloco escondido só para markup

`FAQPage` e `HowTo` só entram se o conteúdo visível for isso de verdade e as regras atuais do buscador justificarem. FAQ de fachada não é AEO.

### GEO — ser uma fonte que a IA consegue identificar

GEO otimiza para **modelos generativos**. Eles não “rankeiam” como o Google clássico: extraem entidades, cruzam fontes e às vezes citam.

O site precisa deixar inequívoco:

- quem é a organização ou a pessoa
- o que vende ou publica
- quem assina, quando atualizou, de onde veio a evidência

JSON-LD (`Organization`, `LocalBusiness`, `Article`…) só com dados que a página já mostra. `sameAs` só com perfil oficial confirmado. `llms.txt` é opcional e experimental — não é mágica de citação, e esta skill **não cria esse arquivo por padrão** em landing page pequena.

### Como as três se encaixam

```text
SEO  →  o site existe, é rastreável e tem uma URL canônica
AEO  →  cada pergunta importante tem resposta clara no HTML
GEO  →  a entidade por trás da página é identificável e verificável
```

Sem SEO, AEO e GEO não decolam. Sem AEO, o conteúdo pode ranquear e ainda assim não ser extraído como resposta. Sem GEO, o modelo pode ler a página e não saber se confia nela o bastante para usar.

Nenhuma das três é garantia de tráfego, featured snippet ou citação em ChatGPT.

---

## Como instalar

A skill segue o padrão [Agent Skills](https://agentskills.io): uma pasta com `SKILL.md`. Depois de instalada, o agente carrega o nome e a descrição e usa o resto quando o pedido for SEO, indexação, AEO, GEO ou preparação para busca e IA.

### Opção 1 — Skills CLI (recomendado)

Com Node.js instalado:

```bash
npx skills add bascowave/seo-aeo-geo-site -g -y
```

- `-g` instala no seu usuário (vale em todos os projetos)
- `-y` confirma sem prompt

Para um repositório específico, omita `-g` e rode o comando na raiz do projeto.

Atualizar depois:

```bash
npx skills update
```

### Opção 2 — Cursor

1. Clone ou baixe este repositório.
2. Copie a pasta inteira para um destes lugares:

| Escopo | Caminho |
| --- | --- |
| Todos os projetos (macOS/Linux) | `~/.cursor/skills/seo-aeo-geo-site/` |
| Todos os projetos (Windows) | `%USERPROFILE%\.cursor\skills\seo-aeo-geo-site\` |
| Só este repositório | `.cursor/skills/seo-aeo-geo-site/` |

A pasta copiada precisa conter `SKILL.md` na raiz, não um nível acima.

Reinicie o Cursor ou abra um chat novo. Peça para auditar o site; a skill deve ser descoberta pela description.

### Opção 3 — Codex, Claude Code, Gemini CLI e outros que leem `.agents/skills`

| Escopo | Caminho |
| --- | --- |
| Global (macOS/Linux) | `~/.agents/skills/seo-aeo-geo-site/` |
| Global (Windows) | `%USERPROFILE%\.agents\skills\seo-aeo-geo-site\` |
| Só o repositório | `.agents/skills/seo-aeo-geo-site/` |

No Codex você também pode chamar de forma explícita:

```text
$seo-aeo-geo-site audite e implemente SEO, AEO e GEO neste site
```

### Conferir se instalou

A pasta da skill deve ter pelo menos:

```text
seo-aeo-geo-site/
├── SKILL.md
├── examples.md
├── agents/openai.yaml
└── references/
    ├── implementacao-por-stack.md
    └── validacao.md
```

Se o `SKILL.md` não estiver nesse nível, o agente não carrega a skill.

---

## Como usar

Abra o projeto do site (não esta pasta da skill) e peça, por exemplo:

- “Audita SEO, AEO e GEO desta landing e implementa o que estiver faltando.”
- “Prepara esta página para buscadores e para respostas de IA, sem inventar dados.”
- “Revisa `robots.txt`, sitemap, canonical e JSON-LD no stack atual.”

O agente deve:

1. inspecionar o projeto e o stack
2. inventariar o que já existe
3. separar bloqueadores, melhorias e opcionais
4. implementar no mecanismo nativo (Metadata API, plugin já instalado, campos do builder…)
5. devolver uma tabela: item, estado anterior, alteração, como validar

Se faltar domínio, telefone, autor ou avaliação real, a skill manda deixar placeholder explícito — não fabricar.

---

## Princípios

- Não inventar domínio, empresa, avaliações, autores ou estatísticas
- Preferir API nativa do framework a plugin duplicado
- `llms.txt` só quando você pedir ou quando for claramente útil
- Otimizar ≠ ranquear, aparecer no snippet ou ser citado por um modelo

## Autor e licença

Feita por **Basco Wave** ([@bascowave](https://github.com/bascowave)).

[MIT](LICENSE) © 2026 — use, copie e adapte.

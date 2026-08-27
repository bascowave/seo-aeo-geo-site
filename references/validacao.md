# Validação

## Antes de concluir

- Execute lint, testes e build disponíveis sem apagar alterações do usuário.
- Inspecione a saída HTML renderizada de páginas representativas.
- Confirme apenas um `title`, canonical e conjunto coerente de diretivas por página.
- Resolva URLs absolutas contra o domínio de produção confirmado.
- Confirme que canonical, Open Graph, sitemap e redirects concordam sobre protocolo, host, caminho e trailing slash.
- Garanta que páginas do sitemap retornem sucesso, sejam indexáveis e não redirecionem.
- Garanta que páginas privadas, duplicadas, parametrizadas ou `noindex` não estejam no sitemap.
- Analise sintaxe e conteúdo de `robots.txt`; confirme a diretiva `Sitemap`.
- Se `llms.txt` existir, abra-o como texto simples e teste todos os links publicados nele. Se não existir, não o crie só para passar nesta lista.
- Valide JSON-LD como JSON e confronte cada propriedade com conteúdo visível e dados reais.
- Confira headings, links, textos alternativos e imagens sociais (arquivo existente, URL absoluta).
- Em sites multilíngues, confira `html lang`, `hreflang` recíproco e ausência de canonical cruzado entre locales.
- Teste mobile, navegação por teclado e ausência de regressões visíveis.

## Evidência externa

Quando houver acesso à URL publicada, verifique respostas HTTP e arquivos na origem. Ferramentas de buscadores podem confirmar descoberta e elegibilidade, mas não devem ser tratadas como garantia de indexação. Não publique, envie sitemap ou altere ferramentas de webmaster sem autorização explícita.

## Relato

Classifique pendências como:

- **Bloqueador:** impede crawl, renderização, indexação pretendida ou publicação correta.
- **Recomendado:** melhora clareza, descoberta, confiabilidade ou manutenção.
- **Opcional/experimental:** inclui `llms.txt` e controles específicos de bots quando não há requisito confirmado.

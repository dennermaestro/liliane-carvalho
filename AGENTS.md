# Portfólio de Liliane Carvalho

Site estático de uma página com o portfólio profissional de Liliane Carvalho, advogada corporativa. Publicado no Vercel.

## Comandos

```bash
python3 -m http.server 8000   # http://localhost:8000
```

Não há build, dependências nem testes automatizados. O site são três arquivos: `index.html`, `styles.css` e `script.js`.

## Conteúdo

- É o perfil de uma pessoa real. Cargos, datas, indicadores, formação e descrições de projetos só mudam com texto confirmado por ela. Não invente nem arredonde.
- Não publique informação confidencial de casos ou empresas, nem novos dados de contato, sem confirmação.
- Textos em português do Brasil, em tom formal e sóbrio.
- Ao mudar o título ou a descrição, atualize também as metatags `og:`.

## Visual e código

- HTML, CSS e JavaScript puros. Não adicione framework nem etapa de build.
- Cores e fontes são as variáveis no topo de `styles.css` (azul-marinho, dourado, Playfair Display e DM Sans).
- O conteúdo precisa funcionar sem JavaScript. O `<head>` remove a classe `js` se `script.js` não definir `window.portfolioReady`: mantenha essa linha.
- Itens do menu apontam para o `id` de cada seção; ao renomear uma seção, atualize o menu.

## Antes de abrir PR

- De 320 a 1440 px, sem rolagem horizontal.
- Menu do celular: abre, fecha com Esc e com clique fora, e mantém `aria-expanded` correto.
- Foco visível, contraste WCAG AA, `prefers-reduced-motion` e impressão continuam funcionando.
- O PR gera um link de preview. O merge na `main` publica o site.

# O Brasil Explicado no Mapa — página de vendas

Projeto estático pronto para deploy (GitHub + Vercel), no mesmo padrão da página do Mapas que Prendem.

## Estrutura
- `index.html` — página completa (CSS embutido no próprio arquivo)
- `img/` — imagens das páginas reais do almanaque (caminhos relativos)

## Deploy
1. Crie um repositório no GitHub (ex.: `brasil-explicado-no-mapa`) e suba o conteúdo desta pasta.
2. Na Vercel, importe o repositório. Framework preset: **Other**. Sem build command e sem output directory (site estático na raiz).
3. Deploy. A página abre em `https://<projeto>.vercel.app`.

## Antes de divulgar: trocar os links de compra
Os botões de compra apontam para placeholders. No `index.html`, procure e substitua:
- `#checkout-digital` → link do checkout da Edição Digital (R$ 27) na Kiwify
- `#checkout-completa` → link do checkout da Edição Completa (R$ 37) na Kiwify

Cada placeholder aparece uma vez, com um comentário `<!-- PLACEHOLDER: ... -->` logo acima.

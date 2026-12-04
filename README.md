# Vitrine Cacau Show Taquaral I

Página pública de estoque para as clientes, publicada na Cloudflare.

- `public/index.html`: a página. O estoque fica no bloco `<script id="dados">`.
- `public/fotos/`: logo, banner e fotos dos produtos.
- `wrangler.jsonc`: configuração da Cloudflare (Worker só com arquivos estáticos).

Cada alteração na branch `main` é publicada sozinha pela Cloudflare.
Custos, lucros e repasses NÃO ficam aqui: eles ficam no painel privado no Claude.

# Versões do site Groove Lab 3D

O site tem duas versões no mesmo arquivo (`index.html`). Para trocar, mude uma linha no começo do arquivo:

```js
const TEMA="natal";   // versão natalina: vermelho, neve, faixa natalina e duende mágico nas abas
const TEMA="oficial"; // versão oficial: azul da marca, sem duende
```

Produtos, preços, avaliações e Pix são os mesmos nas duas versões. Qualquer alteração vale para ambas.

Histórico no Git:
- commit `0526cb0`: último site oficial antes das mudanças de Natal
- commit `ccaa669`: primeira publicação da versão natalina
- revisão de 19/12/2026: catálogo atualizado, aba "Peças entregues", Shokin de Papai Noel no topo e versão natalina toda em preto/azul/branco

## Fotos (site leve, abre no 4G)
Desde 19/12/2026 as fotos ficam em arquivos na pasta `img/` (não mais dentro do `index.html`).
O `index.html` caiu de 4,7 MB para ~170 KB e cada foto só baixa quando aparece na tela.
Para foto nova: salve a imagem em `img/NOME-xxxx.webp` (webp, até 700 px) e use `const IMG_NOME = "img/NOME-xxxx.webp";`.
Não cole foto em base64 no `index.html`: isso volta a deixar o site pesado.

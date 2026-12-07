# fio · objetos impressos em 3D

Site da fio (Imbituba, SC). Página estática: HTML, CSS e JavaScript num arquivo só, sem build.

## Estrutura
- `index.html`: o site inteiro (textos, estilos e animações)
- `img/`: fotos dos produtos em WebP
- `vercel.json`: configuração da Vercel (cache das imagens)

## Como editar
Abra `index.html` e procure:
- `CONFIG`: número do WhatsApp e @ do Instagram
- `PRODUTOS`: lista de produtos (nome, categoria, descrição, preço, cores, foto)

Para adicionar um produto, coloque a foto em `img/` e acrescente um item na lista `PRODUTOS`.

## Ver no computador
Abra o `index.html` no navegador, ou no VS Code use a extensão Live Server.

## Publicar
O projeto está ligado à Vercel: cada `git push` na branch `main` publica uma nova versão.

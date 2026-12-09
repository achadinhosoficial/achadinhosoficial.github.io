# Achadinhos da Shopee: página de links da bio

No ar em **https://achadinhosoficial.github.io** (organização GitHub achadinhosoficial).

Página estática (GitHub Pages) com os produtos dos posts do @achadosshopeermo e os links de afiliado.

## Como adicionar um produto

1. Coloque a foto em `img/` (JPG, de preferência com 560 px de largura, formato 4:5).
2. Adicione uma linha no **começo** de `produtos.json`:

```json
{"nome": "Nome do produto", "preco": "29,90", "categoria": "Casa", "link": "https://s.shopee.com.br/XXXX", "imagem": "img/arquivo.jpg", "data": "2026-12-09"}
```

- `categoria`: Casa, Quarto, Cozinha, Natal, Presentes ou uma categoria nova (ela vira um filtro automaticamente).
- `data`: o dia em que o produto foi postado. Produtos dos últimos 3 dias aparecem com o selo **NOVO**.
- `preco` é opcional.

3. Faça commit e push. O site atualiza sozinho em cerca de 1 minuto.

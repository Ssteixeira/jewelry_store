# Semijoias Store

Site de loja de semijoias com catálogo, carrinho e checkout via WhatsApp.
Feito em HTML, CSS e JavaScript puro (sem frameworks).

## Funcionalidades

- Catálogo de produtos filtrável por categoria (anéis, colares, brincos, pulseiras)
- Carrinho de compras (adicionar, remover, ajustar quantidade)
- Checkout que monta o pedido e abre o WhatsApp automaticamente
- Layout responsivo (funciona em celular, tablet e desktop)


## Como rodar

Não precisa instalar nada. Duas opções:

**Opção 1 — direto no navegador**
Baixe o repositório e dê duplo clique no arquivo `index.html`.

**Opção 2 — servidor local (recomendado)**
```bash
# com Python instalado
python3 -m http.server 8000
```
Depois acesse `http://localhost:8000` no navegador.

## Configuração

Antes de publicar, edite em `script.js` o número de WhatsApp usado no checkout (variável de link `wa.me`).

## Licença

Projeto de uso livre para fins de estudo/portfólio.

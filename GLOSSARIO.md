# Glossário — Marketplace de NFTs (Semana 5)

Todos os termos saem do enunciado (`docs/CHALLENGE.md`, referenciado no `README.md` como
"o enunciado original"). Ao lado de cada termo, a seção onde ele aparece.

## Contexto 1 — Carrinho

**Pasta onde mora:** `src/modules/cart/`
**Responsabilidade:** guardar o que o colecionador quer comprar, enquanto ele ainda está
decidindo.

| Termo | Definição neste contexto | Onde aparece no enunciado |
|---|---|---|
| Item | Um NFT + uma edição + uma quantidade inteira que o colecionador colocou no carrinho | §3 "Carrinho": "Adicionar, alterar e remover itens" |
| Disponibilidade | Quantas unidades da edição ainda podem ser compradas agora; limita a quantidade do item | §3 "Carrinho": "respeitando a disponibilidade por NFT e edição" |
| Cupom | Código de desconto aplicado ao carrinho; pode ser inválido ou expirado | §3 "Carrinho": "Aplicar e remover cupom, com tratamento de código inválido ou expirado" |

## Contexto 2 — Pagamento e pedidos

**Pasta onde mora:** `src/modules/checkout/`
**Responsabilidade:** transformar o carrinho numa compra que não pode ser feita duas vezes
nem com valores velhos.

| Termo | Definição neste contexto | Onde aparece no enunciado |
|---|---|---|
| Cotação | A resposta da API com subtotal, desconto, taxa de rede e total; é a referência para finalizar | §3 "Carrinho": "A cotação da API é a referência para finalizar o pedido"; §5 "Cotação" |
| Pedido | A compra criada a partir de uma cotação; fica pendente, confirmado ou recusado | §3 "Pagamento e confirmação": "Representar pedido pendente, confirmado e recusado" |
| Recibo | Retrato fixo do pedido confirmado; não muda se o catálogo mudar depois | §3 "Pagamento e confirmação": "O recibo deve reproduzir o snapshot do pedido" |

## A palavra que muda de sentido: **preço**

- **No Carrinho**, preço é o valor **atual** da edição. Ele muda enquanto o carrinho está
  aberto: §3 "Refletir alterações de preço e disponibilidade recebidas enquanto o carrinho
  estiver aberto" e §7 `nft.updated` "Atualizar preço e disponibilidade no catálogo,
  detalhe e carrinho".
- **Em Pagamento e pedidos**, preço é o valor **congelado** na cotação que o colecionador
  aceitou e, depois, no recibo: §3 "Alterações posteriores no catálogo não podem modificar
  seus valores" e §7 "O checkout impede a confirmação com uma cotação desatualizada".

Por isso os dois contextos não podem compartilhar o mesmo campo "preço": o carrinho
**deve** mudar quando chega um evento; o pedido e o recibo **não podem** mudar.

## Termos que eu não usei (e por quê)

Nenhum termo é `Manager`, `Handler`, `Service` ou `Util`. "Taxa de rede" e "Carteira"
existem no enunciado, mas ficam para outro contexto (Carteiras) e não entraram aqui.

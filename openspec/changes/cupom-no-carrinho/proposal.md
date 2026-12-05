# Cupom no carrinho

## Why

O enunciado exige "Aplicar e remover cupom, com tratamento de código inválido ou expirado"
e "Exibir subtotal, desconto, taxa de rede e total coerentes com a resposta da API"
(docs/CHALLENGE.md §3, "Carrinho"). Hoje o módulo `src/modules/cart/` só tem a interface
reservada: o colecionador não tem como usar um código de desconto.

## What Changes

- O colecionador pode digitar um cupom no carrinho e aplicar.
- Cupom válido: o resumo passa a mostrar o desconto devolvido pela cotação da API.
- Cupom inválido ou expirado: mensagem específica junto ao campo, resumo sem desconto.
- O colecionador pode remover o cupom aplicado.
- Mexe só no contexto **Carrinho** (`src/modules/cart/`). A cotação é lida, não alterada.

## Impact

- Contexto afetado: Carrinho.
- Capacidade nova: `carrinho` (requisitos de cupom).
- Fora de escopo: criar cupons, cupom por usuário, mais de um cupom ao mesmo tempo,
  revalidação do cupom no pagamento (é do contexto Pagamento e pedidos).

# Carrinho — cupom

## ADDED Requirements

### Requirement: Aplicar cupom válido
O sistema SHALL (DEVE) aplicar um cupom válido ao carrinho e exibir o desconto exatamente como devolvido pela cotação da API.

#### Scenario: Colecionador aplica cupom válido
- **GIVEN** o carrinho tem 1 item da edição Standard de 0.5 ETH
- **WHEN** o colecionador aplica o cupom "PDA10"
- **THEN** o resumo mostra desconto de 0.05 ETH, igual ao devolvido pela cotação
- **AND** o total exibido é o total da cotação

### Requirement: Recusar cupom inválido ou expirado
O sistema SHALL (DEVE) recusar um cupom inválido ou expirado com uma mensagem específica associada ao campo, sem aplicar desconto.

#### Scenario: Colecionador aplica cupom expirado
- **GIVEN** o carrinho tem 1 item da edição Standard de 0.5 ETH
- **WHEN** o colecionador aplica o cupom "NATAL2024", que está expirado
- **THEN** o campo mostra a mensagem "Cupom expirado"
- **AND** o resumo continua com desconto 0 ETH e total 0.5 ETH mais a taxa de rede

### Requirement: Remover cupom
O sistema SHALL (DEVE) permitir remover o cupom aplicado, voltando o resumo para a cotação sem desconto.

#### Scenario: Colecionador remove o cupom
- **GIVEN** o cupom "PDA10" está aplicado e o desconto é 0.05 ETH
- **WHEN** o colecionador remove o cupom
- **THEN** o resumo mostra desconto 0 ETH
- **AND** o total volta a ser o da cotação sem cupom

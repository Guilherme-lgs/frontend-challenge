# Cenários escritos à mão (antes do agente)

```gherkin
Cenário: aplicar cupom que vale
  Dado que tenho um NFT Standard de 0.5 ETH no carrinho
  Quando aplico o cupom PDA10
  Então vejo um desconto de 10%

Cenário: cupom vencido
  Dado que tenho um NFT Standard de 0.5 ETH no carrinho
  Quando aplico o cupom NATAL2024
  Então aparece "Cupom expirado" e o total não muda

Cenário: tirar o cupom
  Dado que apliquei o cupom PDA10
  Quando removo o cupom
  Então o desconto some
```

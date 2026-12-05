# Confirmar só com cotação atual — spec

**Bounded context (semana 5):** Pagamento e pedidos (`src/modules/checkout/`), lendo do Carrinho
**ADR relacionada:** [`docs/adr/0008-confirmar-so-com-cotacao-aceita-atual.md`](adr/0008-confirmar-so-com-cotacao-aceita-atual.md)
**Escala:** M — cruza dois contextos e envolve dinheiro, mas é reversível e não muda contrato de dado sensível.

## Contexto

O colecionador coloca um NFT no carrinho e leva minutos até confirmar. Nesse tempo, o
preço ou a disponibilidade podem mudar. Hoje nada impede que ele confirme com o valor
velho e descubra a diferença só no recibo: "Eu vi 0,5 no carrinho, confirmei, e no recibo
veio 0,6. Ninguém me avisou." (`RESEARCH.md`).

## Decisão

Antes de confirmar, o checkout compara a cotação aceita com uma cotação nova da API. Se
houver diferença, bloqueia o envio, mostra o que mudou e pede nova confirmação. O recibo
sempre reproduz a cotação que foi efetivamente confirmada.

## Fora de escopo

- Tolerância de diferença "pequena" (não existe; qualquer diferença exige reconfirmação).
- Pedidos duplicados por clique repetido ou timeout (outro problema da §3, outra spec).
- Expiração de sessão no meio do checkout.

## Critérios (EARS)

| # | Padrão | Critério | Origem no `RESEARCH.md` | Seção do enunciado |
|---|---|---|---|---|
| 1 | Ubíquo | O checkout deve enviar o pedido sempre junto com a versão da cotação que o colecionador aceitou. | "Ninguém me avisou." | §3 "A cotação da API é a referência para finalizar o pedido" |
| 2 | Evento | Quando o colecionador clicar em confirmar, o checkout deve pedir uma cotação nova à API antes de criar o pedido. | "Em que momento ela aparece": o intervalo de minutos até confirmar | §3 "Revalidar preço, disponibilidade, cupom e taxas antes de confirmar a compra" |
| 3 | Indesejado | Se a cotação nova tiver preço, disponibilidade, cupom ou taxa diferentes da aceita, então o checkout deve bloquear o envio e mostrar a diferença item a item. | "Eu vi 0,5 no carrinho [...] no recibo veio 0,6" | §3 "Mudanças devem exigir nova confirmação do usuário"; §7 passo 4 |
| 4 | Estado | Enquanto existir uma diferença não aceita, o botão de confirmar deve ficar desabilitado e o aviso deve ser anunciado a leitores de tela. | "Paguei por 3 e só tinha 2" | §7 passo 3 "A interface informa a alteração"; §8 "feedback acessível para [...] alterações em tempo real" |
| 5 | Opcional | Onde o colecionador estiver com o carrinho aberto, o carrinho deve atualizar o resumo assim que receber a mudança de preço ou disponibilidade, sem esperar a confirmação. | "Ninguém me avisou." | §3 "Refletir alterações de preço e disponibilidade recebidas enquanto o carrinho estiver aberto" |

## Cenários (BDD)

```gherkin
Funcionalidade: Confirmar compra só com cotação atual

  Cenário: Preço muda no meio do checkout e a confirmação é bloqueada
    Dado que o colecionador aceitou uma cotação com 1 NFT "nft-001" Standard a 0.5 ETH
    E está na tela de revisão do pagamento
    Quando o preço da edição muda para 0.6 ETH
    E o colecionador clica em "Confirmar compra"
    Então nenhum pedido é criado
    E a tela mostra "O preço de nft-001 mudou de 0.5 ETH para 0.6 ETH"
    E o botão "Confirmar compra" fica desabilitado até ele aceitar a nova cotação

  Cenário: Colecionador aceita a nova cotação e o recibo mostra o valor aceito
    Dado que a confirmação foi bloqueada porque o preço mudou de 0.5 para 0.6 ETH
    Quando o colecionador clica em "Aceitar novo valor" e depois em "Confirmar compra"
    Então o pedido é criado com a cotação de 0.6 ETH
    E o recibo mostra 0.6 ETH, mesmo que o preço mude de novo depois

  Cenário (limite): Edição esgota no meio do checkout
    Dado que o colecionador aceitou uma cotação com 3 unidades de "nft-002" Limited
    Quando a disponibilidade da edição cai para 2
    E o colecionador clica em "Confirmar compra"
    Então nenhum pedido é criado
    E a tela mostra "Só restam 2 unidades de nft-002"
    E o item continua no carrinho com a quantidade ajustável até 2
```

## Como eu vou saber que funcionou

`pnpm test:e2e` roda os 3 cenários acima (Playwright, cenário de mock com
`PATCH /__mock/nfts/:nftId` para mudar preço e estoque) e todos passam.

## Linguagem ubíqua usada aqui

| Termo | O que significa neste projeto |
|---|---|
| Cotação | Resposta da API com subtotal, desconto, taxa de rede e total; referência para fechar o pedido |
| Preço (Carrinho) | Valor atual da edição; muda enquanto o carrinho está aberto |
| Preço (Pagamento) | Valor congelado na cotação aceita e no recibo |
| Disponibilidade | Quantas unidades da edição ainda podem ser compradas |
| Pedido | Compra criada a partir de uma cotação: pendente, confirmado ou recusado |
| Recibo | Retrato fixo do pedido confirmado |

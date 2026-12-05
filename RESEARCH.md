# RESEARCH — Comprar com um preço que já mudou

## Quem sente a dor

O **colecionador** que está comprando: alguém que escolheu um NFT, colocou no carrinho e
foi para o pagamento. Do outro lado, o **dono do marketplace**, que responde pela
reclamação quando a cobrança não bate com o que a pessoa viu.

## Em que momento ela aparece

Entre colocar o NFT no carrinho e apertar o botão de confirmar a compra. Esse intervalo
pode levar minutos: a pessoa preenche os dados, escolhe a carteira e a rede, revisa. Nesse
tempo, o preço da edição ou a quantidade disponível podem mudar (outra pessoa comprou, o
criador mudou o preço). O enunciado descreve exatamente esse caso: "Um NFT está no
carrinho. Seu preço ou disponibilidade muda durante a navegação." (§7).

## O que essa pessoa diria, com as próprias palavras

> "Eu vi 0,5 no carrinho, confirmei, e no recibo veio 0,6. Ninguém me avisou."

*(reconstrução, não é citação de uma pessoa real)*

> "Paguei por 3 e só tinha 2. E agora, eu perdi o dinheiro da terceira?"

*(reconstrução)*

## O que isso custa hoje

- **Para o colecionador:** pagar um valor diferente do que aceitou, ou pagar por algo que
  já tinha acabado. Em NFT, uma diferença de 0,1 ETH pode ser o valor de uma compra
  inteira de outra edição.
- **Para o marketplace:** cada caso vira reclamação, pedido de estorno e perda de
  confiança. O enunciado trata isso como inaceitável: "O checkout impede a confirmação
  com uma cotação desatualizada" (§7) e "Mudanças devem exigir nova confirmação do
  usuário" (§3, "Pagamento e confirmação").
- **Na avaliação do desafio:** "compra confirmada sem resposta da simulação" é critério
  **eliminatório** (§11). Confirmar com valor velho é o mesmo tipo de erro.

## O que já foi tentado (se algo foi)

No repositório, o carrinho e o pagamento ainda são só a estrutura reservada (o README diz
"As demais telas existem como rotas reservadas e são entregues por fatias"). Nada foi
tentado ainda — o risco é a primeira versão confiar no valor que estava na tela.

## Ligação com a semana 5

Mora no contexto **Pagamento e pedidos** (`src/modules/checkout/`), e toca o contexto
**Carrinho** só para ler o que mudou. É exatamente a palavra que muda de sentido no
`GLOSSARIO.md`: **preço** atual (Carrinho) × **preço** aceito na cotação (Pagamento).

---

## Checklist de saída da sessão de Research

- [x] Nenhuma palavra de solução técnica (nome de biblioteca, de endpoint ou de evento).
- [x] Uma pessoa que não conhece o projeto entende o problema.
- [x] O colecionador diria "é isso mesmo".

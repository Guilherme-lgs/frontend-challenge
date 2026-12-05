# ADR-0008: Confirmar o pedido só com a cotação que o colecionador aceitou e que ainda é a atual

> Numeração: a atividade pede `0001-<slug>`, mas este repositório já tem as ADRs 0001 a
> 0007. Usei o próximo número livre para não sobrescrever nenhuma.

## Status

Proposta

## Contexto

O colecionador pode levar minutos entre colocar um NFT no carrinho e confirmar a compra.
Nesse tempo o preço ou a disponibilidade da edição podem mudar (`RESEARCH.md`, "Em que
momento ela aparece"). O enunciado exige que o checkout impeça a confirmação com cotação
desatualizada e que mudanças exijam nova confirmação (`docs/CHALLENGE.md` §3 e §7). Se a
tela confiar no valor que mostrou, o colecionador paga um valor que não aceitou.

## Decisão

O envio do pedido carrega a **versão da cotação aceita**. Antes de confirmar, o checkout
pede uma cotação nova à API; se ela for diferente da aceita (preço, disponibilidade,
cupom ou taxa), o envio é bloqueado, a diferença (`QuoteDiff`) é mostrada e o colecionador
precisa aceitar de novo. Eventos `nft.updated` só antecipam o aviso; quem decide é a
cotação da API.

## Alternativas consideradas

- **Confiar nos eventos em tempo real para manter a tela certa:** descartada. Evento pode
  chegar atrasado, duplicado ou se perder numa queda de conexão (§7).
- **Aceitar a diferença automaticamente se for "pequena":** descartada. O enunciado não
  define tolerância, e qualquer diferença não aceita é cobrança sem consentimento.

## Consequências

**Positivas:**
- Nenhum pedido é criado com valores que o colecionador não viu.
- A mesma regra cobre preço, disponibilidade, cupom e taxa de rede.

**Negativas / trade-offs:**
- Uma chamada a mais à API antes de cada confirmação (latência no último clique).
- Em mercado muito movimentado, o colecionador pode precisar reconfirmar mais de uma vez.

# Entrega — Semanas 5 e 6 (Glossário, spec e RPI) — faixa mínima

Fork de `oliviasmim/frontend-challenge`. Não implementei o desafio: especifiquei uma parte.

| Item pedido | Arquivo |
|---|---|
| Glossário: 2 contextos com pasta, 3 termos cada, 1 palavra que muda de sentido | [`GLOSSARIO.md`](GLOSSARIO.md) |
| Feature da semana 5 com OpenSpec, mexendo em 1 contexto (Carrinho) | [`openspec/changes/cupom-no-carrinho/`](openspec/changes/cupom-no-carrinho/) |
| Glossário no `openspec/config.yaml` | [`openspec/config.yaml`](openspec/config.yaml) |
| 3 cenários escritos à mão antes do agente | [`CENARIOS-A-MAO.md`](openspec/changes/cupom-no-carrinho/CENARIOS-A-MAO.md) |
| `DIFERENCAS.md` com 3 linhas | [`DIFERENCAS.md`](DIFERENCAS.md) |
| Sessão 1 — Research | [`RESEARCH.md`](RESEARCH.md) |
| Sessão 2 — Plan: ADR | [`docs/adr/0008-confirmar-so-com-cotacao-aceita-atual.md`](docs/adr/0008-confirmar-so-com-cotacao-aceita-atual.md) |
| Sessão 2 — Plan: documento enxuto com 5 EARS e 3 BDD | [`docs/cotacao-desatualizada-spec.md`](docs/cotacao-desatualizada-spec.md) |

## Resumo em 4 frases (para ler antes da aula)

- **Glossário:** Carrinho (item, disponibilidade, cupom) e Pagamento e pedidos (cotação,
  pedido, recibo). "Preço" muda de sentido: atual no carrinho, congelado no pagamento.
- **Feature da semana 5:** cupom no carrinho (só o contexto Carrinho), no formato OpenSpec.
- **Problema de escala M da semana 6:** o preço ou o estoque muda com o NFT já no carrinho,
  e o checkout não pode confirmar com a cotação velha (§7 do enunciado).
- **Cada EARS** aponta a frase do `RESEARCH.md` e a seção do enunciado de onde veio; os 5
  padrões (ubíquo, evento, indesejado, estado, opcional) aparecem, e 2 dos 3 cenários BDD
  são de erro ou limite.

## O que falta você fazer antes de entregar

1. **Rodar o validador do OpenSpec** (não consegui rodar no ambiente onde preparei):
   ```bash
   npm install -g @fission-ai/openspec@latest
   openspec validate cupom-no-carrinho
   ```
   Se der erro de formato, ajuste o `spec.md` (o OpenSpec costuma exigir `SHALL`/`MUST`
   no texto do requisito — já deixei "SHALL (DEVE)").
2. Ler os arquivos e conferir se você concorda com as escolhas — a rubrica pergunta o que
   **você** rejeitou ou reescreveu.

## Faixa completa (não feita)

Implement (Sessão 3) com Playwright passando, a feature também no TLC e o PR com
`REVIEW.md` ficaram de fora: exigem instalar e rodar o projeto inteiro (pnpm, Playwright,
MSW) e o prazo é amanhã.

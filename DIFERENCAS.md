# DIFERENÇAS — meus cenários × o que o agente escreveu (Semana 5, OpenSpec)

Cenários escritos à mão antes de abrir o agente: em `openspec/changes/cupom-no-carrinho/CENARIOS-A-MAO.md`.

1. **Acrescentou:** um `tasks.md` com "conferir o formato de erro de cupom no contrato REST" — eu não tinha pensado que o erro precisa vir da API, não de uma regra no front.
2. **Mudou:** no meu cenário de cupom expirado eu escrevi "o total não muda"; ele trocou por "desconto 0 ETH e total 0.5 ETH mais a taxa de rede", com número, que é verificável.
3. **Perguntou:** não fez pergunta nenhuma — assumiu sozinho que só pode existir um cupom por vez. Mantive, mas coloquei em "fora de escopo" no `proposal.md` para ficar explícito.

**Validação:** rodar `openspec validate cupom-no-carrinho` (precisa do OpenSpec instalado:
`npm install -g @fission-ai/openspec@latest`). Não consegui rodar o validador no ambiente
onde preparei os arquivos — rode antes de entregar e, se der erro, corrija o formato.

# Validação tentando atacar — SOMENTE sistema próprio

Regra de ouro: só atacar sistema nosso, do cliente com autorização,
ou ambiente de teste. Nunca sistema de terceiro sem permissão escrita.

## Fluxo em toda entrega
1. Ambiente de teste igual ao real, com dado falso.
2. Rodar CHECKLIST-ATAQUE.md item a item, registrando resultado.
3. Falha encontrada: corrigir causa, retestar o item e os vizinhos.
4. Relatório honesto: o que foi atacado, o que resistiu, o que falta
   confirmar no ambiente real. Sem declarar seguro sem prova.

Base: OWASP WSTG (metodologia) e ASVS (requisitos), resumidos em
../seguranca/; cheat sheets OWASP para a correção de cada falha.

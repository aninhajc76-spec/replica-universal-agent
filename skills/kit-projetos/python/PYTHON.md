# Python — guia rápido nosso

Fontes oficiais: docs.python.org (tutorial, biblioteca padrão, venv),
peps.python.org (PEP 8 estilo, PEP 257 docstrings).
- Ambiente virtual por projeto; requirements com versão; nunca segredo no código
  (variável de ambiente), nunca eval/exec com entrada externa.
- Entrada validada, caminho de arquivo conferido, subprocess sem shell=True
  com dado externo, timeout em rede, log sem dado sensível.
- Testes com unittest/pytest; formatação consistente; tipos quando ajudar.
- Automação que mexe em arquivo: dry-run, backup, confirmação antes de apagar.

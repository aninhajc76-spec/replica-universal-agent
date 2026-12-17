# Claude BugHunter — manual de ataques para testar a própria aplicação

Fonte: Reel @cadusouza.ia (17/12/2026) → repositório oficial
https://github.com/elementalsouls/Claude-BugHunter
Autor: Sachin Sharma. Licença: código MIT, conteúdo das skills CC BY 4.0
(creditar autor e link ao reutilizar). Revisado em 17/12/2026, commit 884d372.

## O que é

Pacote de 87 skills de segurança ofensiva para agente de IA, montado a partir
de 681 relatórios reais de vulnerabilidades divulgados no HackerOne, em dezenas
de classes: IDOR (acessar pedido de outro usuário trocando o número na URL),
login sem senha, upload de arquivo perigoso, XSS, SQLi, SSRF, CSRF, JWT,
OAuth, sessão, força bruta, lógica de negócio, API, nuvem e mais. Fluxo:
reconhecer a superfície, mapear e ranquear, atacar, validar com um portão de
7 perguntas (descarta achado fraco) e gerar relatório do que estava aberto e
do que fechou depois da correção.

## Regra de ouro

Só testar sistema próprio ou com autorização por escrito. Testar aplicativo
dos outros sem autorização é crime. Nos nossos projetos: painel e apps do
BR PRO (com o Bruno ciente), sites que criamos, e a base futura de parceiros
antes de entregar.

## Revisão de segurança do repositório

- Baixado e lido sem executar instalador nem código de terceiro.
- Conteúdo majoritário é texto (skills em Markdown); há scripts Python de
  apoio (engine/CLI) e integração opcional com HackerOne que pede usuário e
  token — deixar em branco, não precisamos.
- Nada de telemetria escondida encontrada na leitura; mesmo assim, usar as
  skills como conhecimento/checklist, não instalar cegamente.
- Licença permite uso comercial com crédito (MIT + CC BY 4.0).

## Como vamos usar

1. Antes de entregar painel/app/site: rodar a bateria de ataques pertinentes
   (autenticação, sessão, IDOR, upload, SSRF, CSRF, força bruta, lógica)
   contra ambiente local/simulação, nunca contra produção sem combinar.
2. Relatório aberto/fechado acompanha a entrega, igual ao que já fazemos.
3. Skills mais úteis para nós: hunt-auth-bypass, hunt-session, hunt-idor,
   hunt-ssrf, hunt-csrf, hunt-xss, hunt-sqli, hunt-file-upload,
   hunt-brute-force, hunt-business-logic, hunt-api-misconfig,
   hunt-source-leak, triage-validation.
4. Complementa o kit: OWASP/ASVS/WSTG dizem o que é certo; BugHunter mostra
   como o atacante tenta de verdade.

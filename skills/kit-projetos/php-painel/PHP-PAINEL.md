# PHP e painel do dono

Fontes oficiais: php.net/manual (password_hash, PDO prepared statements,
sessões), OWASP Cheat Sheets em ../seguranca/owasp/.
- Senha só com password_hash/password_verify; login com limite de tentativas.
- PDO com prepared statement sempre; saída escapada (htmlspecialchars).
- Sessão: cookie HttpOnly/Secure/SameSite, regenerar ID no login, expiração.
- CSRF token em todo formulário que muda estado; upload só imagem validada
  por tipo real, tamanho, nome novo, fora da pasta executável.
- Admin trancado, auditoria de ações, backup antes de atualizar,
  autodiagnóstico com correção só após autorização confirmada.
- Erro em produção sem detalhe interno; log no servidor.

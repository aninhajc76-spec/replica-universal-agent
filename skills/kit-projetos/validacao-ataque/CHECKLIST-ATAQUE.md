# Checklist de ataque ao próprio sistema

## Autenticação e sessão
- [ ] Senha errada repetida: limite/bloqueio funciona e avisa sem vazar usuário válido
- [ ] Sessão expira, logout invalida, cookie HttpOnly/Secure/SameSite
- [ ] Trocar ID na URL não acessa dado de outro usuário (IDOR)
## Entrada e saída
- [ ] XSS: script em campo aparece escapado, não executa
- [ ] SQLi: aspas/comentário em login e busca não alteram a consulta
- [ ] CSRF: formulário sem token é recusado
- [ ] Upload: arquivo disfarçado, gigante e executável são recusados
## Sistema
- [ ] Rate limit em login e API; erro sem detalhe interno
- [ ] Segredo fora do código, do histórico Git e do app
- [ ] Headers: HTTPS, HSTS, X-Content-Type-Options, frame-ancestors/CSP
- [ ] Dependências atualizadas, sem vulnerabilidade conhecida aberta
- [ ] Backup existe e restauração foi testada
Registrar: data, ambiente, item, resultado, correção, reteste.

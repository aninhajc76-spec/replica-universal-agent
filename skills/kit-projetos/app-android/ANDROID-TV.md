# App Android / TV

Fontes oficiais: developer.android.com (segurança, rede, publicação),
kotlinlang.org. OWASP MASVS como referência de segurança mobile.
- Segredo nunca dentro do app; login conferido no servidor, token com expiração.
- HTTPS sempre; validar resposta do servidor; timeout e retry com limite.
- Permissão mínima; dado sensível fora de log; armazenamento privado do app.
- TV: navegação por controle (foco visível), texto legível de longe,
  desempenho em aparelho fraco, vídeo sem travar a interface.
- Publicação: chave de assinatura guardada com backup, versão e changelog claros.

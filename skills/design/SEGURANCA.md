# Segurança em site, painel e aplicativo (17/12/2026)

Lição do Reel: sistema todo feito por IA sem segurança foi invadido.
Bonito vende, seguro mantém o cliente. Checklist nosso antes de entregar:

## Site de loja
- HTTPS sempre, cabeçalhos de segurança, sem chave nem senha no código da página.
- Formulário/WhatsApp sem expor dado do dono além do público autorizado.
- Atualização com backup antes; hospedagem com acesso forte e 2FA.

## Painel do dono
- Senha com hash forte, nunca texto puro; limite de tentativas e bloqueio temporário.
- Sessão com expiração, cookie seguro, proteção contra CSRF e XSS.
- Toda entrada conferida no servidor; upload só de imagem, com tipo e tamanho validados.
- Registro de auditoria: quem entrou, o que mudou, tentativa barrada explicada.
- Autodiagnóstico com correção só após autorização confirmada no painel.

## Aplicativo
- Login conferido no servidor, token com expiração, nada de segredo dentro do app.
- Comunicação HTTPS, resposta do servidor validada, limite de uso para não derrubar a hospedagem.
- Histórico de código varrido atrás de chave vazada antes de publicar.

## Antes de entregar
- Tentar invadir o próprio sistema em ambiente de teste e registrar o relatório.
- Declarar o que foi testado e o que só o ambiente real confirma.

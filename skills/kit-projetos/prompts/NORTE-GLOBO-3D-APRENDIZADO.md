# Norte — globo 3D ao vivo (aprendizado guardado em 17/12/2026)

Prompt trazido pelo Oh para guardar e aprender. Não é ordem de construir agora.
O pacote original de arquivos (arquivos/, CLAUDE.md, conceito) não veio junto;
sem ele, a demo exata não se monta — o valor aqui é o método.

## O que aprender dele
- Perguntar antes de codar: demo como é, site da marca ou só algumas peças.
- Uma ideia por página: "uma noite só, do topo ao rodapé".
- Movimento assinatura: globo 3D que gira com a mão (arrasto com inércia),
  pontos acesos por região, ponto que se solta do globo e pousa no ".com"
  da busca de domínio — a cena conta a história do produto.
- Scroll dirige só imagem; texto entra uma vez por tempo, pela máscara.
  Nada de pin, trava de rolagem ou seção presa. Lenis só na roda do mouse,
  toque nativo. CSS + IntersectionObserver + um requestAnimationFrame.
- Tokens em papéis com valores exatos; um acento só, sempre como luz,
  nunca fundo de bloco; tema trocável por parâmetro.
- Tipografia de uma família variável com eixo de largura; palavra gigante
  atrás do objeto 3D, conteúdo na frente, camadas sem contexto de empilhamento.
- Planos em tipografia sem cards, mensal/anual rolando algarismos.
- Números enormes entrando desfocados; relógio de quem visita; nome gigante
  cortado no rodapé. Pouco texto, muito ar, nenhuma grade de cards.
- Celular pensado: globo mais largo que a tela, frases empilhadas, alvos de
  toque de 44px, hover desligado enquanto rola, reduced-motion completo.
- Honestidade de demo: preço, número e CNPJ inventados marcados para trocar;
  foto de banco declarada; globo com dados públicos.
- Conferência de verdade: build limpo, console limpo, subpasta em servidor
  estático sem 404, 390px sem rolagem lateral, Tab com foco visível e
  declarar o que ficou sem conferir.

## Como usar nos nossos projetos
- Site de serviço digital/tecnologia: globo vira "onde atendemos/servidores".
- Peças reaproveitáveis: globo arrastável, ponto que voa até um campo,
  planos em tipografia, linha de formulário, números desfocados, relógio,
  nome gigante do rodapé.
- Aplicar junto do PROMPT-SITE-PREMIUM.md e do checklist de segurança.

# Código limpo — método untangle-codebase

Origem: Reel "Código bagunçado nunca mais" do @nikolassfaria, comentário
fixado apontando a skill `untangle-codebase` do repositório
github.com/caldoai/skills, licença MIT. O repositório tem duas skills:
`untangle-codebase` (desembaraçar a base de código) e `prune-tests`
(podar testes que não protegem comportamento nenhum). Nada foi instalado
nem executado; método resumido aqui com nossas palavras.

## O que a skill faz

Reorganiza um projeto inteiro numa passada, para quem trabalha nele ler
menos a cada mudança, quebrar menos sem perceber e achar a causa de erro
mais rápido. Código bem estruturado gera código melhor, mudança mais
barata e menos quebra silenciosa.

## A pergunta central

"Estas peças devem mudar juntas?" Só há três jeitos de errar:

- **Ligação escondida:** peças que precisam mudar juntas, mas o código não
  mostra. Lógica ou valor copiado em vários lugares, módulo lendo global
  que outro define, função espalhada por pastas, ordem de chamada que só
  quem conhece sabe.
- **Ligação desnecessária:** peças amarradas que mudam por motivos
  diferentes. Quem usa dependendo do miolo interno, código estável
  importando código que muda toda hora, função geral com parâmetro que só
  um fluxo entende.
- **Excesso:** peça sem motivo próprio para existir. Invólucro que só
  repassa, configuração para o que nunca varia, código morto.

E todo **caso especial** conta como sinal: um `if` para um valor só,
parâmetro para um chamador específico, erro engolido, espera/retry,
teste desligado. Caso especial é requisito que o desenho não previu.

## Passos

1. Perguntar antes: além de desembaraçar, limpar comentários que só
   repetem o código e podar testes que não pegam erro real são opções
   separadas. Fazer só o que for aprovado.
2. Listar todos os problemas sem mudar nada, com registro de decisão:
   cada problema com arquivo e linha.
3. Redesenhar do princípio: como seria se o sistema tivesse nascido
   sabendo os requisitos de hoje. Procurar a correção única atrás de
   vários problemas, não consertar caso especial um por um.
4. Corrigir tudo da lista, removendo os casos especiais que o novo
   desenho torna desnecessários. Teste se poda por último, porque teste
   é a rede de segurança: teste bom falha quando o comportamento quebra,
   e só então.
5. Conferir e repetir até não sobrar nada que valha corrigir. Pronto
   quando: quase nenhum caso especial, mudança típica cai num lugar só,
   nada importa o que muda mais que ele mesmo e o comportamento continua
   o mesmo de quando começou, provado por teste.

Dicas: olhar primeiro o esqueleto do projeto, resumir partes para enxergar
o todo, conferir quem importa quem, começar onde o ganho é maior, manter
registro de decisão e usar o Git como evidência do que muda junto.

## Quando usar nos nossos projetos

- **Site de cliente:** antes de entregar e a cada rodada grande. Preço,
  mensagem do WhatsApp e foto num lugar só, sem cópia espalhada; seção
  que muda por motivo próprio não amarrada na outra.
- **Painel:** regra de cobrança, grupo e plataforma definidas uma vez;
  tela não dependendo do miolo da API; caso especial virando regra geral.
- **Aplicativo:** login, vencimento e player com uma fonte de verdade por
  plataforma, sem cópia divergente entre Samsung, Android e Roku.

## Regra nossa

Código organizado sem quebrar o que funciona: listar antes de mexer,
mexer só no que foi pedido sobre a base aprovada, comportamento igual no
fim provado por teste, e entrega limpa só com o necessário. Desembaraçar
é rodada própria combinada, nunca escondida dentro de correção pequena.

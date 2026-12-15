# Bingo Fortal

Bingo completo da Fortal Apps: globo de sorteio que você mexe com o dedo,
chamada de pedras 75 e 90, modo automático, chamada por voz e cartelas de
papel para os jogadores marcarem no próprio celular. Ferramenta recreativa
para brincar com amigos e família: sem prêmios, sem apostas e sem dinheiro
no app.

Esta página é a versão web do Bingo Fortal e também a página das cartelas
compartilhadas: quem organiza gera as cartelas e envia o link de cada uma;
quem recebe abre o link, vê somente a própria cartela de papel e marca
tocando nos números anunciados.

O rastreio das cartelas (quem está perto de fazer linha ou cartela cheia)
fica apenas no aparelho de quem chama as pedras. Quem recebe uma cartela
não vê outras cartelas, códigos alheios nem o rastreio.

## Privacidade

- O sorteio acontece no aparelho de quem organiza. Não há servidor do app,
  conta nem banco de dados.
- No link da cartela, os números viajam no fragmento da URL (a parte depois
  do `#`). Por regra dos navegadores, o fragmento **não é enviado ao
  servidor** que hospeda esta página: ele só existe no aparelho de quem abre
  o link.
- Cada link contém somente a cartela daquela pessoa, com um código de
  conferência que detecta link alterado ou incompleto.
- Marcações, histórico e configurações ficam no aparelho (localStorage),
  nunca aqui.

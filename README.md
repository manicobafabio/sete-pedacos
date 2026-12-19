# Sete Pedaços

Gincana de redes para jogar no celular. São sete desafios curtos, um por dia, que revisam o conteúdo do início de um curso técnico em Redes de Computadores. A cada desafio resolvido, um personagem misterioso se lembra de um trecho da própria história.

**Jogar:** https://manicobafabio.github.io/sete-pedacos (é preciso um código de participante)

> A história e as respostas não estão neste repositório. Se você vai jogar, pode ler sem medo.

<p align="center">
  <img src="docs/tela-desafio.png" alt="Tela de um desafio do Sete Pedaços no computador" width="900">
</p>

## Por que existe

A turma entrou de férias, e eu queria que todos voltassem com a matéria fresca. Em vez de uma lista de exercícios, cada desafio é um chamado de suporte: algo parou de funcionar, e o jogador investiga, dá o diagnóstico e escolhe o conserto.

## O que é revisado

| Desafio | Assunto |
| --- | --- |
| 1 | Cabeamento e caminho físico até o switch |
| 2 | Padrão de nomes e identificação de pontos |
| 3 | Endereçamento IPv4, máscara, gateway e broadcast |
| 4 | DHCP |
| 5 | Instalação do Windows Server |
| 6 | Leitura de erros no PowerShell |
| 7 | Descoberta de rede e compartilhamento de pastas |

Os defeitos são sorteados entre 22 versões, para que cada pessoa precise investigar por conta própria. As máquinas e os endereços são fictícios.

## Como funciona

```mermaid
flowchart LR
    A[Celular<br>index.html] -- "POST com JSON" --> B[Google Apps Script<br>regras e gabarito]
    B -- "próxima tela" --> A
    B <--> C[(Google Planilhas<br>partidas e pontos)]
```

- **Página:** um único arquivo HTML, com CSS e JavaScript, sem framework nem etapa de build.
- **Servidor:** Google Apps Script. Confere as respostas, marca o tempo e calcula os pontos.
- **Dados:** uma planilha guarda o andamento de cada partida.

### Decisões de projeto

- **O gabarito fica no servidor.** O navegador recebe só as opções, embaralhadas. Olhar o código da página não revela a resposta.
- **Uma partida valendo por desafio.** A trava é por código de participante e fica no servidor, então trocar de aparelho ou usar aba anônima não abre outra chance. Depois, o desafio vira treino.
- **O tempo é medido pelo servidor.** Mudar o relógio do celular não altera a pontuação.
- **Repetir um pedido não pune duas vezes.** Se a conexão cair, a página reenvia a resposta sem contar outro erro.

### Pontuação

Cada desafio vale até 100 pontos:

- 60 por terminar
- até 25 pela precisão, com 5 a menos por erro ou dica
- até 15 pelo tempo

## O que fiz e o que a IA fez

**Eu:** a ideia e o formato da gincana, as regras, a direção da história e o conteúdo técnico, baseado na rede que documentei no laboratório do curso. Também criei um dos cenários de diagnóstico, com o defeito, as pistas e o conserto.

**IA (Claude, da Anthropic):** a escrita do código, dos textos do jogo e dos testes automáticos, seguindo as minhas decisões.

## Limites conhecidos

- O código de participante é a única identificação. Quem souber o código de outra pessoa pode jogar no lugar dela.
- Nada impede que alguém conte a resposta a um colega. O sorteio só dificulta.

## Próximos passos

- [ ] Aplicar a gincana com a turma
- [ ] Publicar os resultados: participação, erros mais comuns e o que eu mudaria
- [ ] Publicar o código do servidor, sem os códigos dos participantes

## Autor

Fabio Maniçoba de Morais, estudante do curso técnico em Redes de Computadores.

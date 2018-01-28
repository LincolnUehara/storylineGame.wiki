Os jogadores serão divididos em dois ou mais grupos. O mestre pode definir alguns itens aleatórios que irão aparecer na história, mas alguns itens podem ser definidos entre grupos. Por exemplo, o grupo A definir para o grupo B e vice-e-versa.

A estória deve ser a respeito de um único personagem, e deve ser escrita em um único arquivo txt ou markdown.

Todos de um grupo devem fazer _pull request_ com a sua própria frase, e o outro grupo escolherá com qual commit será feito o merge com o _master_. (Consequently each group will submit only one sentence.)

### Exemplo

O mestre definirá os itens e começará a estória.
```markdown
[ITENS GRUPO A]
PIZZA
ASILO

[ITENS GRUPO B]
"EU PRECISO ASSISTIR ANIME NO NETFLIX."
ROXO

[ESTÓRIA]
João acordou em sua cama.
```

Cada um do grupo A submete uma frase:
- Jogador 1: "O cheiro da **pizza** incomoda-o logo pela manhã."
- Jogador 2: "Levantando da cama, ele acidentalmente pisa descalço na **pizza**."
- Jogador 3: "Ele encara o despertador, tentando lembrar o que fez na noite passada."
- Jogador 4: "O cheiro da **pizza** era incômoda, então ele decide levantar da cama rapidamente."

Como não há referência à pizza no _pull request_ do jogador 3, o grupo B decide escolher esta frase para continuar a estória:
```markdown
[ITENS GRUPO A]
PIZZA
ASILO

[ITENS GRUPO B]
"EU PRECISO ASSISTIR ANIME NO NETFLIX."
ROXO

[ESTÓRIA]
João acordou em sua cama. Ele encara o despertador, tentando lembrar o que fez na noite passada.
```
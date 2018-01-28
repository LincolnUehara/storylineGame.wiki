O mestre irá definir alguns itens aleatórios, e o grupo irá escrever uma estória na qual todos esses itens devem aparecer.

Cada jogador é permitido a escrever somente uma única sentença em sua rodada.

A estória será contada em um único arquivo txt ou markdown. Os jogadores deverão realizar _git pull_ do repositório, criar um branch e incluir a sua linha, realizar o _commit_ e fazer um _pull request_ para o repositório. O pull request será feito um por um em ordem. (a cada rodada).

### Exemplo

O mestre definirá os itens e começará a estória.
```markdown
[ITENS]
PIZZA
ASILO
"EU PRECISO ASSISTIR ANIME NO NETFLIX."
ROXO

[ESTÓRIA]
João acordou em sua cama.
```

Commit do jogador A:
```markdown
[ITENS]
PIZZA
ASILO
"EU PRECISO ASSISTIR ANIME NO NETFLIX."
ROXO [OK]

[ESTÓRIA]
João acordou em sua cama. Ele saiu de seu cobertor roxo e sentou na beirada.
```

Commit do jogador B:
```markdown
[ITENS]
PIZZA
ASILO
"EU PRECISO ASSISTIR ANIME NO NETFLIX."
ROXO [OK]

[ESTÓRIA]
João acordou em sua cama. Ele saiu de seu cobertor roxo e sentou na beirada.
Ele sente uma forte dor de cabeça por ter assistido anime por 16 horas seguidas.
```

Commit do jogador C:
```markdown
[ITENS]
PIZZA
ASILO
"EU PRECISO ASSISTIR ANIME NO NETFLIX." [OK]
ROXO [OK]

[ESTÓRIA]
João acordou em sua cama. Ele saiu de seu cobertor roxo e sentou na beirada.
Ele sente uma forte dor de cabeça por ter assistido anime por 16 horas seguidas.
“Eu preciso continuar a assistir o anime na Netflix”, murmurou o João.
```
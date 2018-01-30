# Primeiros passos

Vamos praticar um pouco para ter uma noção geral de como funciona.

1 - Faça o _fork_ do repositório que o mestre vai passar para a sua conta no GitHub.

![Image1-1.png](https://github.com/LincolnUehara/storylineGame/blob/master/fig/Image1-1.png)

2 - Em sua máquina, vá para o diretório aonde você quer deixar o repositório. Utilize o _git clone_ para copiar o repositório da sua conta.
```
cd Desktop/
git clone [link_do_repositório_NA_SUA_CONTA_GITHUB]
```

3 - Crie uma branch com o seu nome e dê um _checkout_ para trabalhar nela.
```
git branch [seu_nome]
git checkout [seu_nome]
```

4 - Crie um arquivo com o seu nome e sobrenome. Salve as alterações utilizando _git add_ e _git commit_. Mande as alterações para o seu repositório através do _git push_.
```
touch nome_sobrenome.txt
git add nome_sobrenome.txt
git commit -m "Mensagem qualquer."
git push -u origin [seu_nome]
```

5 - No site do GitHub, confira em seu repositório se o seu novo _branch_ está aparecendo. Faça um _pull request_ e realize o `merge`.

![Image1-2.png](https://github.com/LincolnUehara/storylineGame/blob/master/fig/Image1-2.png)

6 - Em sua máquina, volte para a branch master e delete a branch com o seu nome. Realize o `git pull` para atualizar branch master na sua máquina 
```
git checkout master
git branch -d  [seu_nome]
git pull origin master
```

Você verá que em seu repositório na da sua conta GitHub aparecerá um arquivo com o seu nome na branch master, e o mesmo ocorrerá no repositório em sua máquina. no repositório do mestre haverá o seu arquivo e de todos os participantes. Visualmente, o fluxo do que aconteceu fica assim:

![Image1-3.png](https://github.com/LincolnUehara/storylineGame/blob/master/fig/Image1-3.png)

# Começando a jogar!!!

O processo é praticamente o mesmo do "Primeiros passos", a diferença aqui é que vamos trabalhar num mesmo arquivo.

**Para não haver conflito entre as versões do arquivo, em cada rodada uma única pessoa (ou grupo, no caso de ["Storyline Game (com muitos jogadores)"](https://github.com/LincolnUehara/storylineGame/wiki/Storyline-Game-(com-muitos-jogadores))) deverá realizar os passos seguintes.**

1 - Em sua máquina, vá para o diretório aonde você quer deixar o repositório. Utilize o _git clone_ para copiar o repositório da sua conta.
```
cd Desktop/
git clone [link_do_repositório_NA_SUA_CONTA_GITHUB]
```

2 - Crie uma branch com o seu nome e dê um _checkout_ para trabalhar nela.
```
git branch [seu_nome]
git checkout [seu_nome]
```

3 - Edite o texto aonde contém a estória (pode ser usando `nano`, `vi`, `gedit`, etc.). Salve as alterações utilizando _git add_ e _git commit_. Mande as alterações para o seu repositório através do _git push_.
```
nano estoria.txt
git add estoria.txt
git commit -m "Mensagem qualquer."
git push -u origin [seu_nome]
```
4 - No site do GitHub, faça um pull request, como mostrado no "Primeiros Passos".

No site do GitHub, faça um _pull request_. Não se esqueça de fazer _pull request_ do branch do seu nome!

![Image1-2.png](https://github.com/LincolnUehara/storylineGame/blob/master/fig/Image1-2.png)

5 - Em sua máquina, volte para a branch master e delete a branch com o seu nome.
```
git checkout master
git branch -d  [seu_nome]
```

6 - Após aceitarem as suas alterações no GitHub, faça um _git pull_ para atualizar as alterações. 
```
git pull origin master
```

7 - Continue a realizar o passo 5 nas rodadas seguintes, para ver como a estória se desenvolve, quando chegar na sua vez, continue a partir do passo 2.

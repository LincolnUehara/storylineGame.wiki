# Primeiros passos

Vamos praticar um pouco para ter uma noção geral de como funciona.

1 - Faça o _fork_ do repositório que o mestre vai passar para a sua conta no GitHub.

![Image1-1.png](https://github.com/LincolnUehara/storylineGame/blob/master/fig/Image1-1.png)

2 - Em sua máquina, vá para o diretório aonde você quer deixar o repositório. Utilize o `git clone` para copiar o repositório da sua conta.
```
cd Desktop/
git clone [link_do_repositório_NA_SUA_CONTA_GITHUB]
cd [nome_do_repositório]
```

3 - Crie uma `branch` com o seu nome e dê um `checkout` para trabalhar nela.
```
git branch [seu_nome]
git checkout [seu_nome]
```

4 - Crie um arquivo com o seu nome e sobrenome. Salve as alterações utilizando `git add` e `git commit`. Mande as alterações para o seu repositório através do `git push`.
```
touch nome_sobrenome.txt
git add nome_sobrenome.txt
git commit -m "Mensagem qualquer."
git push -u origin [seu_nome]
```

5 - No site do GitHub, confira em seu repositório se o seu novo _branch_ está aparecendo. Faça um _pull request_ e realize o `merge` **para o seu próprio repositório**. 

![Image1-2.png](https://github.com/LincolnUehara/storylineGame/blob/master/fig/Image1-2.png)

6 - Em sua máquina, volte para a _branch **master**_ e delete a branch com o seu nome. Realize o `git pull` para atualizar branch master na sua máquina.
```
git checkout master
git branch -d [seu_nome]
git pull origin master
```

Você verá que em seu repositório na da sua conta GitHub aparecerá um arquivo com o seu nome na branch master, e o mesmo ocorrerá no repositório em sua máquina. Porém o repositório do mestre continuará intacto. Visualmente, o fluxo do que aconteceu fica assim:

![Image1-3.png](https://github.com/LincolnUehara/storylineGame/blob/master/fig/Image1-3.png)

# Começando a jogar!!!

O processo é praticamente o mesmo do "Primeiros passos", a diferença aqui é que vamos trabalhar **no mesmo repositório** e num **único arquivo**. O mestre colocará todos os jogadores como colaboradores no repositório dele. 

**Para não haver conflito entre as versões do arquivo, em cada rodada uma única pessoa (ou grupo, no caso de ["Storyline Game (com muitos jogadores)"](https://github.com/LincolnUehara/storylineGame/wiki/Storyline-Game-(com-muitos-jogadores))) deverá realizar os passos seguintes.**

1 - Em sua máquina, vá para o diretório aonde você quer deixar o novo repositório. Utilize o `git clone` para copiar o repositório da sua conta.
```
cd Desktop/
git clone [link_do_repositório_NA_CONTA_GITHUB_DO_MESTRE]
```

2 - Crie uma `branch` com o seu nome e dê um `checkout` para trabalhar nela.
```
git branch [seu_nome]
git checkout [seu_nome]
```

3 - Edite o texto aonde contém a estória (pode ser usando `nano`, `vi`, `gedit`, etc.). Salve as alterações utilizando `git add` e `git commit`. Mande as alterações para o seu repositório através do `git push`.
```
nano estoria.txt
git add estoria.txt
git commit -m "Mensagem qualquer."
git push -u origin [seu_nome]
```
4 - No site do GitHub, faça um _pull request_ e um `merge` para o repositório, como mostrado no "Primeiros Passos".

**Não se esqueça de fazer pull request do branch do seu nome!**

5 - Em sua máquina, volte para a _branch **master**_ e delete a branch com o seu nome. Realize o `git pull` para atualizar branch master na sua máquina.
```
git checkout master
git branch -d [seu_nome]
git pull origin master
```

Continue a realizar `git pull origin master` nas rodadas seguintes, para ver como a estória se desenvolve, quando chegar na sua vez, continue a partir do passo 2.
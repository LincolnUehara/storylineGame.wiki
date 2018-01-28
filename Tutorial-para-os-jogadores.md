# Primeiros passos

Vamos praticar um pouco para ter uma noção geral de como funciona.

1 - Faça o _fork_ do repositório em questão para a sua conta no GitHub.
![image1.png]()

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

3 - Crie um arquivo com o seu nome e sobrenome. Salve as alterações e dê um _commit_ com uma mensagem qualquer. Mande as alterações para o seu repositório através do _git push_.
```
touch nome_sobrenome.txt
git commit -m "Mensagem qualquer."
git push -u origin [seu_nome]
```
4 - No site do GitHub, faça um pull request. Não se esqueça de fazer _pull request_ do branch do seu nome!
[image1.png]()
[image2.png]()

5 - Em sua máquina, volte para a branch master e delete a branch com o seu nome.
```
git checkout master
git branch -d  [seu_nome]
```

6 - Após aceitarem as suas alterações no GitHub, faça um _git pull_ para atualizar as alterações. 
```
git pull origin master
```

Você verá que aparecerão em seu repositório arquivos com os nomes dos participantes.

# Começando a jogar!!!

O processo é praticamente o mesmo do "Primeiros passos", a diferença aqui é que vamos trabalhar num mesmo arquivo.

**Para não haver conflito entre as versões do arquivo, em cada rodada uma única pessoa (ou grupo, no caso de ["Storyline Game (com muitos jogadores)"](https://github.com/LincolnUehara/storylineGame/wiki/Storyline-Game-(com-muitos-jogadores))) deverá realizar os passos seguintes.**

1 - Vá para o diretório aonde você quer deixar texto. Utilize o _git clone_ para clonar o repositório.
```
cd Desktop/
git clone [link_do_repositório]
```

2 - Crie uma branch com o seu nome e dê um _checkout_ para trabalhar nela.
```
git branch [seu_nome]
git checkout [seu_nome]
```

3 - Edite o texto utilizando um editor de texto (pode ser nano, vi, gedit, etc.), salve as alterações e dê um _commit_ com uma mensagem qualquer. Dê um _push_  da sua branch 
```
nano texto.txt
git commit -m "Mensagem qualquer."
git push -u origin [seu_nome]
```
4 - No site do GitHub, faça um pull request.
[image1.png]()
[image2.png]()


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

Visualmente, o fluxo em uma rodada fica assim:

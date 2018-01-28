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

5 - Após aceitarem as suas alterações no GitHub, faça um _pull_ para atualizar as alterações. 
```
git pull origin master
```
6 - Continue a partir do passo 2 na sua próxima rodada.

Visualmente, o fluxo em uma rodada fica assim:

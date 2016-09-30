For all developers to start to help with the Plantare:

### How to use the MAP:
with multiple developers we need to authorize your SHA-1 to run the plantare MAP key (if you run the app and the MAP is not showing)

1- Follow the steps on the link below until you create the new app
http://stackoverflow.com/questions/29878593/android-studio-using-google-maps-apis-key-by-multiple-developers

2- Copy the generated link and send to Gabriel (gabeira@gmail.com)



### Comandos Git mais utilizados:

Baixa o código do repositorio
`git pull`

Verifica se tem algum arquivo modificado
`git status`

Lista o Branch atual
`git branch`

Muda para o Branch especificado, neste caso o master
`git checkout master`

Cria e ja muda para um novo Branch, neste caso com o usuario do Gabriel criando o Branch gabeira/exemplo
`git checkout -b gabeira/exemplo`

##Dicas para um bom Pull Request 

Verifica o arquivo que você modificadou
`git status`

Adiciona todos os arquivos para serem enviados ao repositório
`git add .`

Envia os arquivos para o repositório local, Commit (defina exatamente o que voce fez) 
`git commit -m "Mensagem descrevendo o que foi feito ou alterado"`

Envia os commits realizados para o servidor do github no Branch gabeira/exemplo
`git push -u origin gabeira/exemplo`


Rebase - Caso alguem faça um Merge com o Branch master apos o seu push, possivelmente precisara fazer um Rebase
`git pull;git rebase origin/master gabeira/exemplo`

Rebase - Caso tenha algum conflito, resolva e depois rode o Rebase continue
`git rebase --continue`

Rebase - Após ter feito um Rebase será necessário fazer um push forçado
`git push -f origin gabeira/exemplo`

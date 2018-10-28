Comandos GIT

git config --global user.name "DevMastgerTeam"

git config --global user.email "devmasterteam@gmail.com"

git init //cria a pasta .git

git status //ve o status

git log //mostra o historico. com numero dos commits

git log --stat //com mais detalhes. linhas incluidas e excluidas

git diff numeroDoCommit numeroDoOutroCommit //compara os 2 commits

git checkout numeroDoCommit //vai pra um commit anterior. primeiro usa o log pra mostrar o numero deles.

git checkout index.html //usando o nome do arquivo específico, ele volta pro ultimo commit salvo daquele arquivo.

git reset --hard //volta todos os arquivos pro ultimo commit. Porém, se você tiver arquivos que não foram rastreados pelo comando add, eles vão continuar lá.

git clean -n //o clean apaga arquivos não rastreados. comando -n lista os arquivos que seriam apagados.

git clean -f //apaga os arquivos listados lá no -name

git clean -i //lista os arquivos não rastreados com opções do que fazer com cada um.

arquivo .gitignore // não tem nome, só extenção. escreve .gitignore. pra criar

git rm -r --cached . //desrastreia todos os arquivos que estão rastreados

git add --all ou git add . //rastreia todos os arquivos da pasta


git clone endereçoLocalOuURL //copia e cola a pasta inteira, incluindo commits. arquivos ignorados são ignorados.

git push //os commits são saves locais. o push manda todos pro servidor

git pull /baixa a versão atual do servidor. sobreescreve

git branch develop //cria uma branch, no caso, a develop

git branch //lista todas as branchs locais. -r lista as remotas. -a lista locais e remotas

git checkout develop //troca de branch, no caso, pra develop

git push -u origin develop //cria a branch no servidor (develop), que já criei localmente

git checkout -b novaBranch // cria a nova branch e já troca pra ela

git branch -m novoNome // troca o nome da branch se estiver nela. Se não tiver, então git branch -m velhoNome novoNome. isso só localmente

git push origin --delete nomeDaBranch //apaga uma branch. pra renomear no servidor, só trocando o nome, apagando a antiga e subindo uma nova.

git branch -d develop //apaga a branch develop

git merge develop //puxa as alteração da develop pra tua branch atual local. Se quiser mandar as atualizações, tem que fazer um push

Quando há conflito de merge, ele bota a tag <<<<<<<<<<<<<HEAD>>>>>>>>>codigo do commit, na parte do código que tá conflitante. Então tem que abrir o arquivo, apagar as tags, deixar o certo

git config --global --add mergetool.kdiff3 //uma ferramenta gráfica de comparação de commit

git tag release1 //cria uma tag com o nome ali. isso serve pra marcar um commit como uma release. sem nada ele vai pegar o commit atual, se botar o numero do commit depois, vai ser a partir daquele.

git tag -d release1 // apaga a tag localmente

git push origin --delete release1 //apaga a tag no servidor

git push origin --tags //envia as tags pro servidor

git checkout -b branch0 release0 //cria uma branch0 com o commit da tag release0

git stash //save game

git stash list //óbvio

git stash apply //load game

git stash drop //apaga

git stash pop //dá um apply e apaga o save

git fetch //baixa atualização mas não altera nada

git reset HEAD~1 //volta um commit pra trás, mas mantém o que tava pendurado

git reset --hard HEAD~1 // volta um commit e apaga o que tava pendurado

git config --global alias.st status //git status vira git st. é um apelido (ALIAS)
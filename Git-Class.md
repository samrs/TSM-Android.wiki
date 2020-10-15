**git** Version Control System

**github** Collaborative Web Platform

**issue** Discussion, communication

**Pull Request** Communication with changes

**git config --global --list** Review the config list

![Git config](https://i.stack.imgur.com/UBDBf.jpg)

Lets change our settings


![TWO_STAGE_COMMIT](https://static.packt-cdn.com/products/9781782168454/graphics/8454OS_01_4.jpg)

**Working Directory** System Directory where git init is located

**git init** Init a repository, lets say to git "track this folder sub folders and files"

![Settings](https://dmnv44fd3imdv.cloudfront.net/www.pushmon.com/files/sites/23/2018/06/30053358/windows-git-config-files-location.jpeg)
## Two Stage Commit

**git add [file]** lets add this "file" to the Stage Area

**git commit** Checkpoint! Save the directory, Take a photo

**git log** Review the history

**git checkout** Move the HEAD to another commit

## Branch

**git branch [name]** Begin a branch where you are located

**git checkout -b** Create a branch and move to that one

**git branch --all** Review all the branches in the repository


git add

git commit

git commit -m "cambios commit" //commit con mensaje

git commit -a //agregar todos los archivos (git add)

git commit -a -m "cambios del commit" //commit con add 
y con mensaje

git checkout // mover entre branch
git checkout -b // generar un branch y moverme a el

git merge [branch] // junta dos branch (donde estoy parado llamo
los cambios del branch)

git branch -d [branch] // borra un branch

git branch //muestra todos los branch del repositorio local
git branch --all //muestra los branch locales y del remoto

git log //historial de cambios repositorio

git log --oneline --graph --decorate --all

git config --global alias.[alias] // shortcut 
para commandos

git clone [url.git] //clonar repositorio

git push // manda los cambios de local al repositorio de github
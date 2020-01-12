# Reminder :


## - Créer un repo :

1. Créer un nouveau repo avec le nom du projet
* git remote add origin  ...adresse à copier du nouveau repo....
* git status
* git add -A
* git commit -m "created project and added files for homepage"
* git push origin master

## - Copier un repo :

* git clone ...adresse à copier du repo.... mon-nouveau-repo
1. aller dans le dossier qui porte le nom du nouveau repo
1. installer npm ou yarn en tapant : 
* npm install

## pour conserver ce repo et le mettre sur un autre :

* git remote remove origin
1. Aller sur Git puis créer un repo avec le même nom
* git remote add origin ...adresse du nouveau repo créé... 
1. puis pousser ce code dans le nouveau repo
* git push origin master

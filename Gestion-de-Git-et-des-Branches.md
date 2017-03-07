# ...Ou comment fonctionner correctement en équipe
## Principle: Never work on Master branch!
### Je veux créer une nouvelle branche...
1. git branch -a
`Je consulte les branches existantes en local et en remote`
2. git checkout -b nom-nouvelle-branche
`Je crée ma nouvelle branche`

### Je veux soumettre les modifications sur Git...
3. git add _fichiers-modifiés_
`J'ajoute en queue les fichiers modifiés uniquement`
4. git commit -m "_commentaires_"
`Je commit les fichiers modifiés`
5. git push origin _nom-nouvelle-branche_
`J'envoye sur GitHub`

### Je veux remettre à niveau ma branche avec la dernière version du master...

1. git stash
`Je mets de côté mes fichiers pour remettre à jour avec ceux du master`
2. git pull origin master
`Je télécharge les mises à jour du Master de GitHub`
3. git stash pop
`Je remets mes fichiers suite à l'importation du master`

`si pas de conflit, tout se passe bien`

`si conflit, on les voit dans la console, à gérer`

### Je veux merger ma branche qui est terminée et le master...

`Prérequis : Soumettre les modifications sur Git`

1. (sous Github) je fais une pull request avec le push sur Github réalisé dans le prérequis
2. (sous Github) Un collègue vérifie le code envoyé par la pull request
3. (sous Github) Un collègue valide la modification ou demande des modifications supplémentaires
4. (sous Github) Un collègue merge la branche avec le master
5. git checkout master
`Je sors de la branche et je retourne sur le Master`
5. git pull origin master
`Je télécharge les mises à jour du Master de GitHub`
6. rails db:migrate
`Je mets à jour la Base de données en local`
7. bundle install
`J'installe les Gem qui ne sont pas installées en local`

` /!\ Je dois mettre à jour Heroku car je suis en déploiement continu`

8. heroku run rails db:migrate
`Je mets à jour la Base de données en local`
9. heroku run rails db:seed
`Je charge les seeds sur Heroku`

### Je veux mettre à jour ma branche ou mon master en local
1. git pull origin master
`Je télécharge les mises à jour du Master de GitHub`
2. rails db:migrate
`Je mets à jour la Base de données en local`
3. bundle install
`J'installe les Gem qui ne sont pas installées en local`

### Je veux effacer les fichiers en local pour forcer la mise à jour avec les fichiers sur origin/master
` /!\ Uniquement si vous n'arrivez pas à recharger les fichiers depuis origin/master`

1. git fetch --all
2. git reset --hard origin/master

### Je veux supprimer ma branche locale qui est terminée suite à un merge réussi
1. git branch -a
`Je consulte les branches existantes`
2. git sweep
`Je supprime en local ma branche qui est terminée`
3. git branch -a
`Je consulte les branches existantes`

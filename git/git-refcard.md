# Carte de référence pour `git`

## Obtenir de l'aide

* [Site officiel](https://git-scm.com/)
* [Pro Git en français](https://git-scm.com/book/fr/v2)
* [Table des matières du guide de référence](https://git-scm.com/docs)
* `git help commit` affiche le manuel de la commande `commit`.

## Créer un dépôt

* `git init` initialise un dépôt dans le répertoire courant.
* `git clone https://github.com/svialuvsq/LSMET26.git` copie le dépôt et son historique dans un nouveau dossier `LSMET26`.

## Enregistrer les modifications pour la validation

* `git add git-refcard.md` place la version actuelle du fichier dans l’index. Après une nouvelle modification, relancer la commande pour l’inclure.
* `git restore --staged git-refcard.md` retire les changements de l’index en conservant les modifications locales.

## Consulter l'état des fichiers

* `git status` indique la branche courante et distingue les changements indexés, les changements non indexés et les fichiers non suivis.
* `git status --short` affiche un résumé. Pour un fichier suivi, la première colonne décrit l’index et la seconde la copie de travail.

## Examiner les changements

## Créer une nouvelle version

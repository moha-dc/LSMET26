# Carte de référence pour `git`

## Obtenir de l'aide

* [Site officiel](https://git-scm.com/)
* [Pro Git en français](https://git-scm.com/book/fr/v2)
* [Table des matières du guide de référence](https://git-scm.com/docs)
* `git help commit` affiche le manuel de la commande `commit`.
* bertone

## Créer un dépôt

* `git init` initialise un dépôt dans le répertoire courant.
* `git clone https://github.com/svialuvsq/LSMET26.git` copie le dépôt et son historique dans un nouveau dossier `LSMET26`.

## Enregistrer les modifications pour la validation

* `git add git-refcard.md` place la version actuelle du fichier dans l’index. Après une nouvelle modification, relancer la commande pour l’inclure.
* `git restore --staged git-refcard.md` retire les changements de l’index en conservant les modifications locales.

## Consulter l'état des fichiers

* `git status` indique la branche courante et distingue les changements indexés, les changements non indexés et les fichiers non suivis.
* `git status --short` affiche un résumé. Pour un fichier suivi, la première colonne décrit l’index et la seconde la copie de travail.

## Examiner les changements

* `git diff` compare la copie de travail à l’index.
* `git diff --cached` compare l’index au dernier commit.
* Ajouter `-- git-refcard.md` à chaque commande pour limiter la comparaison à ce fichier.

## Créer une nouvelle version

* `git commit -m "Ajoute les commandes de comparaison"` enregistre les changements indexés avec un message descriptif.
* `git log --oneline` affiche l’identifiant abrégé et le titre de chaque commit.

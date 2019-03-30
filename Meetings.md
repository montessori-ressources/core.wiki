Cette page rassemble les minutes des réunions pour le projet ainsi que les questions ouvertes / ordre du jour pour les prochaines réunions.

## Questions ouvertes a discuter
- JB: sur les nomenclatures, on a des images qui font 14cmx14cm, mais une page A4 c'est 21cmx29.7cm. Comment peut-on placer 4 images + texte sur 1 page A4 ? cf [[But du projet]] Ou alors j'ai mal compris et une nomenclature c'est un ensemble de page A4 / Letter ? Cf detail sur 4 images par feuille.
- JB: front-end / back-end : veut-on partir directement sur une v1 pour cet été avec un vrai front-end type [React](https://reactjs.org) ou bien on imagine une v1 avec back-end principalement + interaction limités en JS ? Si front-end/back-end souhaité a terme, je pense qu'il faut repenser le choix de langage du back (le front-end sera très certainement en JS, c'est potentiellement pertinent d'avoir alors un back-end en JS pour ne pas avoir besoin de développeurs multi-langages ? je pense bien sur a [Express](https://expressjs.com)) Ou sinon moins couteux en temps, on oublie le vrai front-end et on part que sur une app pure back-end ?
- JB: au sujet de la version de Symfony a utiliser: la [roadmap](https://symfony.com/roadmap) nous donne plein d'info, la version actuelle *LTS* est la 3.4 sortie en nov. 2017. Elle est maintenu jusqu'en nov 2021. La prochaine LTS sera la 4.4 qui sort en nov. 2019, maintenue jusqu'en nov. 2023. Du coup je propose plutôt de partir sur la version 4.2 (ou 4.3 à partir de mai) qui sera assez facile a migrer en 4.4 dès que c'est dispo. On gagnera du coup 2 ans de support, avec le sur-cout de gérer 1 ou 2 petites mises a jours, mais pendant la période *active* du projet (j'entends que ca n'implique pas une MAJ en 2021 ou on sera moins sur des ressources disponibles). 
- JB: veut-on utiliser un 'framework' CSS a la bootstrap ou autre ? Ca facilite la vie des gars nul en design comme moi :) J'aime bien dans ce style [Bulma](https://bulma.io) car il vient sans dépendance JS (du coup plus facile a intégrer dans du React par exemple). Sinon en pure react il y a material-ui aussi. Depend de si on met en place un FE.
- JB: Discuter des mockups [[Maquettes]]

## 2019-03-23

### Présents
MS / JB / AN

### Ordre du jour
- **Discussion sur framework ou pas framework**: on part sur l'utilisation d'un FW PHP pour formater / accélérer le développement. Symfony vu comme candidat idéal (JB connait déjà)
- **Objectif** Présentation et validation rapide du contenu dans [[But du projet]]

### Actions
  - Commencer mockups MS JB
  - Monter en compétence sur Symfony
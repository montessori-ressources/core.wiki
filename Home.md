## But du projet
- [[https://github.com/montessori-ressources/core/blob/master/README.md]]

## Choix Techniques
- [[PHP-Framework-Comparison]]

Choix d'utiliser un framework pour cadrer et accélérer le développement. Choix d'utiliser Symfony (français et Julien a deja de l'XP dessus).

Ressources pour démarrer sur Symfony:
- le tutoriel de l'éditeur austère mais qui fait la job https://symfony.com/doc/master/setup.html
- le tutoriel très complet sur le siteduzero / OpenClassrooms : https://openclassrooms.com/fr/courses/3619856-developpez-votre-site-web-avec-le-framework-symfony

## Mock-up

Les maquettes du project sont accesible depuis [cette page du wiki](https://github.com/montessori-ressources/core/wiki/Maquettes).

## Planning
Un draft du planning en PDF est disponible dans [le répository core](https://github.com/montessori-ressources/core/blob/master/assets/Project%20plan/Montessori%20Ressources.pdf). Les source du projet (accessible dans le même dossier) ont été créée avec le logiciel open source [Project libre](https://sourceforge.net/projects/projectlibre/)

## Modèle de donnée
- ClassifiedCard *la nomenclature qui comporte plusieurs images avec texte*
  - Category(one or many?)
  - Images (faut il pouvoir ordonner les images ?)

- Image *une image*
  - File (maybe easier if hosted on dedicated location, S3 for ex)
  - Category ?

- ImageTranslation *les différentes traduction du label de l'image*
  - label

## Ref
- Translation Symfony https://phraseapp.com/blog/posts/symfony-4-i18n/
- Admin https://afsy.fr/avent/2017/01-easyadminbundle-l-arriere-guichet-easy-peasy
- S3 upload the easy way https://blog.theodo.fr/2018/06/upload-symfony-aws-s3/
- file upload abstraction layer https://github.com/KnpLabs/KnpGaufretteBundle
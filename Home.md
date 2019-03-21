## But du projet
- [[https://github.com/montessori-ressources/core/blob/master/README.md]]

## Choix Techniques
- [[PHP-Framework-Comparison]]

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
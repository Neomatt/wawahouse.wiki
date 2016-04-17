#Guide d'utilisation Symfony 3.


Depuis Symfony 3, le cache, les logs et le bootstrap cache seront disposés dans le dossier var/. La console est présente depuis le dossier bin/.

Récapitulatif d’arborescence de base :

app - les configurations, vues et les assets globales (jquery, boostrap,...);
bin - les scripts de gestion symfony 3;
src - les bundles de votre projet;
var - les logs et le dossier de cache;
vendor - les bundles (vendors) externes;
web - les fichiers "publics" de votre projet.

Nos bundles "essentiels" :+1: 
Paginator (pagination) : knplabs/knp-paginator-bundle
Breadcrumb (file d'Ariane) : whiteoctober/breadcrumbs-bundle
Doctrine extensions : stof/doctrine-extensions-bundle
Fixtures (données d'initialisation) : doctrine/doctrine-fixtures-bundle
Les recommandés :

Seo : sonata-project/seo-bundle
Thumbnails : liip/imagine-bundle
API Rest: friendsofbundle/rest-bundle
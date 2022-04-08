# Requierments
* PHP => 8.0.2
* Composer 
* PostgreSQL
* Symfony CLI `brew install symfony-cli/tap/symfony-cli` pour mac OS ou `scoop install symfony-cli` sur Windows avec Scoop

# Installation
1. Récuperer le git 
1. Ouvrir le terminal et lancer la commande :
`composer install`
1. Ouvrir le fichier .env et modifier : `DATABASE_URL=` retirer l'hastag et y insérer son DB_USER, DB_PASSWORD et le lien vers sa BDD locale 
1. Retourner sur le terminal et lancer les commandes :`php bin/console doctrine:database:create` puis `php bin/console doctrine:migrations:migrate`
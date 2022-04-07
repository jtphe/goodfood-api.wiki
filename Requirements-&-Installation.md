# Requierments
* PHP => 8.0.2
* Composer 
* PostgreSQL

# Installation
1. Récuperer le git 
1. Ouvrir le terminal et lancer la commande :
`composer install`
1. Ouvrir le fichier .env et modifier : `DATABASE_URL=` retirer l'hastag et y insérer son DB_USER, DB_PASSWORD et le lien vers sa BDD locale 
1. Retourner sur le terminal et lancer la commande : `php bin/console doctrine:migrations:migrate`
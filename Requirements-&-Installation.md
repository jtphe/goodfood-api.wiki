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
1. Générer les clés SSH pour la création de token en réalisant cette commande sur le terminal : `php bin/console lexik:jwt:generate-keypair`
1. modifier le fichier .env afin d'insérer les crédentials pour le mailing, dans la partie `symfony/mailer` retirer le `#` et insérer `MAILER_DSN=mailjet+smtp://40ff9e492b5364be652e5def29c66e18:9e0977186efb85c142b682d57baf3d4f@default`
1. Pour lancer le serveur : symfony server:start
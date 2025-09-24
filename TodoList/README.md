# Todo List - Guide d'installation et d'utilisation

Ce projet est une application Todo List avec un backend Laravel et un frontend AngularJS.

## Prérequis
- PHP (>= 8.0)
- Composer
- Node.js (pour le frontend, optionnel)
- PostgreSQL (ou adapter la base de données dans `.env` qui se trouve dans le dossier Backend)

## Installation

1. **Dézippez le dossier** sur votre ordinateur.
2. Ouvrez un terminal et placez-vous dans le dossier `Backend` :
   ```sh
   cd Backend
   ```
3. Installez les dépendances PHP :
   ```sh
   composer install
   ```
4. Copiez le fichier `.env.example` en `.env` si besoin, puis configurez la base de données dans `.env`.
5. Générez la clé d'application Laravel :
   ```sh
   php artisan key:generate
   ```
6. Lancez les migrations pour créer les tables :
   ```sh
   php artisan migrate
   ```
7. Démarrez le serveur Laravel :
   ```sh
   php artisan serve
   ```
   L'API sera disponible sur http://localhost:8000

8. Ouvrez un autre terminal, placez-vous dans le dossier `Frontend` :
   ```sh
   cd Frontend
   ```
9. Ouvrez le fichier `index.html` dans votre navigateur (double-cliquez ou faites clic droit ouvrir avec).

## Utilisation
- Ajoutez, complétez ou supprimez vos tâches depuis l'interface.
- Les tâches sont sauvegardées dans la base de données via l'API Laravel.

---

# Plateforme de gestion de projets collaboratifs — instantané antérieur

Prototype de plateforme collaborative en **PHP, MySQL/MariaDB, HTML, CSS et JavaScript**. Ce dépôt conserve une étape antérieure du même projet : comptes utilisateurs, groupes, projets, tâches, messages et interface de ressources.

> **Pour découvrir le projet, commencer par [Projet-web-Partie-2](https://github.com/AyaLaghnam12/Projet-web-Partie-2)** : ce dépôt de référence contient le dump SQL et un traitement des tâches plus ciblé. Aucune des deux copies n’est une version de production. Usage privé, local uniquement ; aucune démonstration hébergée n’est proposée.

## Place dans le portfolio

| Dépôt | Rôle |
| --- | --- |
| **Plateforme-de-Gestion-des-projet-collaboratif.** — ici | Instantané antérieur, conservé sans renommage ni suppression de son historique. **Le point final fait partie du nom du dépôt.** |
| [Projet-web-Partie-2](https://github.com/AyaLaghnam12/Projet-web-Partie-2) | Référence pour les essais locaux : sources liées, fichier `utilisateurs.sql`, filtrage des tâches par groupe et projet, modification ciblée d’une tâche. |

Cette copie **ne contient pas de fichier SQL** et n’est donc pas autonome pour initialiser MySQL. Les différences ne se limitent pas au nom : dans cette version, les tâches sont principalement affichées par groupe et certains changements d’état mettent à jour **toutes les tâches du groupe**, au lieu d’une seule. Ne pas utiliser cette copie pour démontrer une modification sûre des tâches.

## Fonctionnalités présentes, sans promesse de finalisation

| Source | Fonctionnement visible dans le code |
| --- | --- |
| [Login.php](myphp/Login.php), [home.php](myphp/home.php), [tah.php](myphp/tah.php) | Connexion par e-mail/mot de passe, inscription, sessions, hachage et vérification des mots de passe. Les boutons sociaux et la récupération de mot de passe ne sont pas implémentés. |
| [SB.php](myphp/SB.php) | Accueil après connexion et navigation entre les pages. |
| [amis.php](myphp/amis.php) | Création de groupes, liste des membres, ajout direct d’un compte existant par nom. Pas d’envoi d’invitation par e-mail. |
| [projects.php](myphp/projects.php) | Création et liste de projets par groupe. L’état affiché sur les cartes n’est pas un calcul d’avancement fiable. |
| [tasks.php](myphp/tasks.php) | Ajout avec titre, projet, échéance et état ; tableau à trois colonnes. Les mises à jour d’état sont trop larges dans cet instantané. |
| [messages.php](myphp/messages.php) | Lecture et insertion de messages d’un groupe côté serveur ; client [scri.js](myphp/scri.js) incompatible avec le format HTML renvoyé. Ce n’est pas une messagerie temps réel validée. |
| [resources.php](myphp/resources.php), [upload.php](myphp/upload.php) | Interface de dépôt et liste des fichiers de l’utilisateur ; chemins Windows absolus et traitements d’envoi incohérents. Pas de partage de fichiers portable prêt à l’emploi. |
| [admin.php](myphp/admin.php) | Retrait de membres, modification des rôles et code de suppression de groupes, sans contrôle d’autorisation suffisant. |
| [dashboard.php](myphp/dashboard.php) | Maquette de statistiques : valeurs et séries Chart.js écrites en dur, pas des métriques issues de MySQL. |

## Stack et organisation

PHP procédural avec sessions et `mysqli` ; mysqlnd est nécessaire pour `get_result()`. Le schéma associé utilise MySQL/MariaDB, InnoDB et `utf8mb4`. Le dump de la partie 2 indique MariaDB **10.4.32** et PHP **8.2.12** à l’export : ce ne sont pas des versions testées ici.

Le navigateur charge, selon les pages, Boxicons, Google Fonts, Chart.js et jQuery depuis des CDN ; l’affichage peut donc dépendre d’Internet. Aucun framework PHP, processus npm ou installation Composer n’est défini par les sources.

```text
.
├── README.md
└── myphp/
    ├── Login.php           # Entrée exacte : L majuscule
    ├── home.php / tah.php  # Connexion / inscription
    ├── SB.php              # Menu après authentification
    ├── amis.php / projects.php / tasks.php
    ├── messages.php / resources.php / admin.php
    ├── upload.php / logout.php
    ├── dashboard.php       # Statistiques de maquette
    ├── fecth_projects.php  # Auxiliaire incomplet, nom conservé
    ├── style.css / *.js
    └── save (1).html        # Document auxiliaire, pas une démo autonome
```

## Installation locale de cet instantané

**Préférer les [instructions de la version de référence](https://github.com/AyaLaghnam12/Projet-web-Partie-2#installation-locale)** pour une première découverte. Pour comparer cette copie, utiliser une base locale jetable distincte de toute installation à préserver, jamais une base de production.

### 1. Récupérer le schéma associé

Installer PHP avec `mysqli` et mysqlnd, MySQL/MariaDB et son client (ou phpMyAdmin). Le dump n’étant pas inclus ici, cloner le dépôt associé dans un dossier voisin :

```sh
# Depuis la racine de cette copie, si le dossier voisin n’existe pas encore :
git clone https://github.com/AyaLaghnam12/Projet-web-Partie-2.git ../Projet-web-Partie-2
```

Le fichier est alors disponible à `../Projet-web-Partie-2/utilisateurs.sql` ; il est aussi consultable [dans le dépôt de référence](https://github.com/AyaLaghnam12/Projet-web-Partie-2/blob/main/utilisateurs.sql). Il contient le schéma **et des données historiques personnelles**, dont des adresses e-mail et des hachages de mots de passe. Ne pas les copier dans la documentation, les capturer ou les réutiliser comme comptes de démonstration.

### 2. Initialiser MySQL

Le dump ne crée ni ne sélectionne la base. Depuis la racine de cet instantané, importer dans une base **vide** nommée `utilisateurs` :

```sh
# Remplacer VOTRE_COMPTE_LOCAL ; -p demande son mot de passe sans l’afficher.
mysqladmin -u VOTRE_COMPTE_LOCAL -p create utilisateurs
mysql --default-character-set=utf8mb4 -u VOTRE_COMPTE_LOCAL -p utilisateurs < ../Projet-web-Partie-2/utilisateurs.sql
```

Si une base `utilisateurs` existe déjà, ne pas importer par-dessus : choisir un serveur local isolé pour cette comparaison. Avec phpMyAdmin, créer/sélectionner la base vide `utilisateurs`, puis importer le dump associé. Garder toute base contenant ces données strictement locale et privée. Pour une présentation partageable, il faut une base assainie séparée ; aucun jeu de données anonymisé n’est fourni.

Le schéma contient **sept tables** : `users` (comptes), `groupes` (groupes et créateur), `membres_groupes` (adhésions/rôles), `projects` (projets), `taches` (titre, état, groupe/projet, auteur, échéance), `messages` (texte/auteur/groupe), `ressources` (métadonnées des fichiers).

**Limites schéma/code à connaître :**

- `projects.tach_id` est obligatoire sans défaut dans le dump, mais `projects.php` n’alimente pas cette colonne : la création d’un projet peut échouer en mode SQL strict. Le `SQL_MODE` du dump n’est pas transmis aux futures connexions PHP. Ne pas désactiver globalement le mode strict pour dissimuler cette divergence.
- Les clés étrangères de `taches` n’ont pas de suppression en cascade ; une suppression de groupe/projet peut être refusée.
- [fecth_projects.php](myphp/fecth_projects.php) contient une requête mal formée et suppose `groupes.project_id`, colonne inexistante. Ce fichier n’est pas une API fonctionnelle.

### 3. Configurer chaque connexion

Le code ne lit pas de `.env` et n’a pas de configuration partagée. Modifier les paramètres locaux dans **tous** les fichiers qui ouvrent une connexion :

- [home.php](myphp/home.php), [tah.php](myphp/tah.php) ;
- [amis.php](myphp/amis.php), [projects.php](myphp/projects.php), [tasks.php](myphp/tasks.php) ;
- [messages.php](myphp/messages.php), [resources.php](myphp/resources.php), [admin.php](myphp/admin.php), [dashboard.php](myphp/dashboard.php) ;
- [fecth_projects.php](myphp/fecth_projects.php), [upload.php](myphp/upload.php).

Les variables sont `$server`, `$db_user`, `$db_pass`, `$db_name`. **`amis.php` les redéfinit trois fois** : harmoniser les trois blocs. Dans `upload.php`, les noms sont `$localhost`, `$dbusername`, `$dbpassword`, `$dbname`. Garder `utilisateurs` comme base pour suivre les commandes ci-dessus, utiliser un compte applicatif limité à cette base et ne pas committer les identifiants locaux.

### 4. Ouvrir l’application

Depuis la racine de ce dépôt :

```sh
php -S 127.0.0.1:8000 -t myphp
```

Aller à **<http://127.0.0.1:8000/Login.php>**. Ne pas servir la racine d’un dossier contenant des exports SQL ; utiliser `myphp` comme racine web. Aucune page `index.php` n’est fournie. Le serveur intégré de PHP doit rester sur la boucle locale, sans tunnel public.

## Parcours local de lecture / démonstration

Ce scénario est **proposé, pas validé à l’exécution**. Ne faire aucune capture des données importées, et ne diffuser aucun écran avant assainissement.

1. Ouvrir `Login.php`, basculer sur **Register**, créer un compte entièrement fictif avec une adresse telle que `demo@example.test` et un mot de passe choisi localement. Le code redirige vers `SB.php` après inscription.
2. Dans **Membres**, créer un groupe fictif, recharger la page puis ajouter son propre nom de compte au groupe. Le créateur n’est pas ajouté automatiquement dans la table des membres ; plusieurs listes dépendent de cette adhésion.
3. Consulter **Projects** et tenter un projet fictif seulement dans la base jetable. Si la contrainte `tach_id` bloque l’ajout, arrêter cette partie du scénario : ne pas contourner avec des données historiques pour présenter une réussite.
4. Ouvrir **Tasks** pour observer les colonnes et le formulaire. **Ne pas démontrer les liens de changement d’état dans cette version** : leur requête peut modifier tout le groupe. Utiliser la partie 2 pour étudier le traitement ciblé, sous réserve de ses propres limites.
5. Dans **Messages**, distinguer la bulle ajoutée par JavaScript d’une donnée réellement sauvegardée. Le client attend du JSON mais reçoit du HTML ; un rechargement est nécessaire pour examiner la persistance, et aucune réussite n’est garantie.
6. Montrer **Resources** comme interface incomplète uniquement : la destination d’envoi et les liens de lecture sont liés à une ancienne machine Windows, et le glisser-déposer n’utilise pas correctement le traitement PHP. **Dashboard** contient des chiffres fictifs fixes.
7. Fermer le contexte de navigation privé pour terminer la session : [logout.php](myphp/logout.php) ne fait qu’une redirection et n’invalide pas la session.

## Sécurité et présentation publique

- **Pas de déploiement public ou de connexion à des données réelles.** Les pages ne contrôlent pas systématiquement l’authentification ni l’autorisation sur les groupes/projets. Un menu « Admin » ne prouve pas une protection serveur.
- Mutations par URL sans jeton CSRF, requêtes SQL partiellement interpolées et échappement HTML inégal : le hachage des mots de passe ne suffit pas à sécuriser cet ensemble.
- La session n’est pas renouvelée à la connexion ni détruite à la déconnexion. Plusieurs redirections utilisent `login.php`, alors que le fichier réel est `Login.php` : attention à la casse sous Linux. Un mauvais mot de passe peut laisser une réponse vide.
- Les fichiers envoyés ne sont pas suffisamment contrôlés côté applicatif (type, taille, nom). Ne pas téléverser de fichier sensible ou exécutable et ne pas considérer les liens de fichiers comme fonctionnels.
- Certains libellés hérités de l’interface sont inadaptés à une présentation professionnelle. Les sources de cet instantané sont préservées ; privilégier la partie 2 et examiner les écrans avant toute présentation.
- Le dump du dépôt associé contient déjà des informations personnelles : cet avertissement ne les retire ni du fichier ni de son historique. Assainir les données avant toute nouvelle diffusion ; ne pas republier le dump, des identifiants ou des captures des comptes/messages historiques.

**Validation disponible :** documentation fondée sur la lecture et la comparaison statiques des deux copies et du SQL associé. PHP était absent de l’environnement de préparation : aucun import MySQL, serveur PHP, parcours authentifié, envoi de fichiers ou capture d’écran n’a été exécuté ou validé.

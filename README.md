# ESNL-CAD
ESNL-CAD (Container Administration & Deployment) est une application web qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker.

Application web pédagogique qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker. Elle ne lance rien sur la machine de l'utilisateur : elle produit un texte (une commande, un diagnostic) que l'on copie ensuite pour l'utiliser avec Docker sur son poste.

L'application contient trois outils.

| Outil | Page | Rôle |
|---|---|---|
| Générateur de commande `docker run` | `docker-run.html` | Construit la commande en direct à partir des options choisies (image, ports, volumes, variables, redémarrage, réseau) et explique chaque élément. |
| Décodeur de nom d'image | `nom-image.html` | Décompose un nom d'image en registre, espace de noms, dépôt, étiquette et empreinte, en montrant les valeurs que Docker ajoute implicitement. |
| Vérificateur de Dockerfile | `dockerfile.html` | Signale les erreurs et les mauvaises pratiques courantes d'un Dockerfile, ligne par ligne. |

Les couleurs du bandeau et du pied de page (bleu `#254061`, orange `#eb6a07`) reprennent celles des modèles de présentation de l'ESNL. Elles sont définies au début de `src/css/style.css`.

C'est un site statique : du HTML, du CSS et du JavaScript, sans framework ni étape de compilation. En production, il est servi par un serveur Nginx dans un conteneur.

---
# Prérequis
---

| Outil | Version | Utilité |
|---|---|---|
| Docker (Docker Desktop sous Windows 11, ou Docker Engine sous WSL2/Ubuntu/Debian) | avec Docker Compose v2 (commande `docker compose`) | Construire l'image et lancer l'application. |
| Node.js | 22.13 ou plus récente (24 recommandée) | Lancer le lint et les tests automatisés. Facultatif : les tests peuvent aussi être lancés dans un conteneur (voir plus bas). |
| Un navigateur web | version récente | Utiliser l'application. |

---
# Structure du projet
---

```
esnl-cad/
├── .github/
│   └── workflows/
│       └── ci-cd.yml             pipeline CI/CD (GitHub Actions) : lint, tests, image, analyse, publication, déploiement
├── src/                          code de l'application (seul dossier copié dans l'image finale)
│   ├── index.html                page d'accueil
│   ├── docker-run.html           page de l'outil 1
│   ├── nom-image.html            page de l'outil 2
│   ├── dockerfile.html           page de l'outil 3
│   ├── favicon.svg               icône de l'onglet
│   ├── img/
│   │   ├── logo-esnl.png         logo de l'école (bandeau)
│   │   └── logo-trentindev.png   logo trentinDev (pied de page)
│   ├── css/
│   │   └── style.css             mise en page commune
│   └── js/
│       ├── outils/               logique de chaque outil, sans affichage (testée automatiquement)
│       │   ├── docker-run.js
│       │   ├── nom-image.js
│       │   └── dockerfile.js
│       └── pages/                lien entre la logique et la page HTML (lecture des champs, affichage)
│           ├── docker-run-page.js
│           ├── nom-image-page.js
│           └── dockerfile-page.js
├── tests/                        tests automatisés, un fichier par outil
│   ├── docker-run.test.js
│   ├── nom-image.test.js
│   └── dockerfile.test.js
├── Dockerfile                    recette de l'image, en deux étapes : tests, puis serveur Nginx
├── compose.yaml                  lancement de l'application, avec des valeurs lues dans .env
├── .env.example                  modèle documenté des variables de lancement (à copier en .env)
├── deploy.sh                     déploiement : téléchargement de l'image, lancement, contrôle de santé
├── eslint.config.js              configuration de l'outil de lint ESLint
├── .dockerignore                 fichiers exclus de la construction de l'image
├── .gitignore                    fichiers exclus du dépôt Git (dont .env et les archives)
├── package.json                  nom, version, commandes test et lint, dépendances de développement
├── package-lock.json             versions exactes des dépendances, utilisées par npm ci
└── README.md
```

La séparation entre `js/outils/` et `js/pages/` est volontaire. Les fichiers de `js/outils/` ne contiennent que des calculs : ils reçoivent des données et renvoient un résultat, sans toucher à la page. C'est ce qui permet de les tester automatiquement, sans navigateur.

---
# Lancer l'application
---

## Avec Docker (méthode de production)

▶️ Se placer dans le dossier du projet, puis créer le fichier de configuration (une seule fois) :

```bash
cp .env.example .env
```

Le fichier `.env` contient les valeurs propres à la machine. Il n'est jamais versionné : seul `.env.example`, qui documente les variables, est dans le dépôt. Sans fichier `.env`, `compose.yaml` utilise les valeurs par défaut.

| Variable | Valeur par défaut | Rôle |
|---|---|---|
| `ESNL_CAD_PORT` | `8080` | Port de la machine sur lequel l'application est publiée. |
| `ESNL_CAD_IMAGE` | `esnl-cad` | Nom de l'image Docker. |
| `ESNL_CAD_TAG` | `local` | Étiquette (version) de l'image. |

▶️ Construire l'image et démarrer le conteneur :

```bash
docker compose up -d --build
```

▶️ Vérifier l'état du conteneur :

```bash
docker compose ps
```

La colonne `STATUS` doit afficher `healthy` au bout de quelques secondes : cela signifie que le contrôle de santé défini dans le `Dockerfile` a vérifié que la page répond.

▶️ Ouvrir http://localhost:8080 dans un navigateur (ou le port choisi dans `.env`).

▶️ Afficher la configuration utilisée, une fois les variables remplacées :

```bash
docker compose config
```

▶️ Arrêter et supprimer le conteneur :

```bash
docker compose down
```

## Sans Docker (pour un essai rapide)

▶️ Ouvrir le fichier `src/index.html` directement dans un navigateur, par un double-clic.

Toutes les fonctions sont disponibles, mais le bouton de copie utilise une méthode de repli, car les navigateurs limitent l'accès au presse-papiers pour les pages ouvertes depuis un fichier.

---
# Lancer les tests
---

Les tests vérifient la logique des trois outils (35 tests au total). Ils doivent tous réussir avant toute mise en production. Le lint (ESLint) vérifie le code sans l'exécuter.

▶️ Avec Node.js installé sur la machine :

```bash
npm ci
npm run lint
npm test
```

▶️ Sans Node.js, dans un conteneur temporaire :

```bash
docker run --rm -v "$PWD":/app -w /app node:24-alpine npm test
```

Le résumé final contient notamment les lignes suivantes. Les tests ont réussi quand la ligne `fail` vaut 0 :

```
ℹ tests 35
ℹ pass 35
ℹ fail 0
```

Les tests sont aussi exécutés à chaque construction de l'image, dans la première étape du `Dockerfile` : une image ne peut pas être construite si un test échoue. Pour voir leur sortie pendant la construction :

```bash
docker compose build --progress=plain
```

Le fichier `tests/dockerfile.test.js` contient un test particulier : il applique le vérificateur au `Dockerfile` du projet lui-même. Si une modification du `Dockerfile` introduit une mauvaise pratique, ce test échoue.

---
# Image de production
---

Le `Dockerfile` est multistage : il contient deux étapes, et seule la dernière forme l'image finale.

| Étape | Image de départ | Rôle | Dans l'image finale |
|---|---|---|---|
| `tests` | `node:24-alpine` | Installe les dépendances (`npm ci`) et exécute les tests (`npm test`). | Non : Node.js, les dépendances et les tests sont abandonnés. |
| finale | `nginxinc/nginx-unprivileged:1.30-alpine` | Reçoit le dossier `src/` depuis l'étape `tests` (`COPY --from=tests`) et le sert avec Nginx. | Oui. |

L'instruction `COPY --from=tests` relie les deux étapes : l'étape finale a besoin du résultat de l'étape `tests`, qui doit donc réussir pour que l'image existe. L'image finale est environ trois fois plus légère que l'étape de tests, et elle ne contient ni Node.js ni les tests, ce qui réduit la surface d'attaque.

| Élément | Valeur | Raison |
|---|---|---|
| Image de base | `nginxinc/nginx-unprivileged:1.30-alpine` | Version précise de Nginx, variante légère (Alpine). |
| Contenu copié | dossier `src/` uniquement, depuis l'étape `tests` | Les tests, les dépendances et la documentation ne vont pas en production. |
| Utilisateur | `101` (utilisateur `nginx`) | Le conteneur ne tourne pas en root. |
| Port exposé | `8080` | Port d'écoute configuré par l'image de base, à la place du port 80 habituel de Nginx. |
| Contrôle de santé | requête sur `http://127.0.0.1:8080/` toutes les 30 secondes | Docker sait si l'application répond, et pas seulement si le conteneur tourne. |

## Pourquoi ces protections

**L'instruction `USER 101`.** Sans elle, les processus d'un conteneur tournent en général en `root`, et l'utilisateur 0 du conteneur est aussi l'utilisateur 0 de la machine hôte. Avec `USER 101`, la commande `docker exec esnl-cad id` affiche `uid=101(nginx)` et tous les processus du conteneur, y compris le processus principal, appartiennent à `nginx`. Un attaquant qui prendrait la main sur le serveur web ne pourrait pas modifier le site : la commande `touch /usr/share/nginx/html/pirate.html` échoue avec `Permission denied`, car les fichiers appartiennent à `root` et ne sont qu'en lecture pour l'utilisateur 101. Le même essai lancé avec `--user 0` réussit (`fichier créé`) : sans cette instruction, l'attaquant pourrait modifier le site, et une faille d'isolement lui donnerait les droits d'administrateur sur la machine.

**Le fichier `.dockerignore`.** Il exclut du contexte de construction `.git`, `node_modules`, `*.md` et `.env`. Un fichier exclu ne peut pas arriver dans l'image, même si une instruction le copie par erreur. C'est indispensable depuis que l'étape `tests` copie tout le projet avec `COPY . .` : sans ce fichier, l'image recevrait l'historique Git (qui peut contenir d'anciennes versions de fichiers sensibles), le dossier `node_modules` de la machine (qui écraserait celui installé par `npm ci`) et le fichier `.env`. Il doit cependant rester adapté : quand il excluait le dossier `tests`, la construction réussissait avec `tests 0`, sans vérifier quoi que ce soit. Il faut toujours lire le nombre de tests exécutés, pas seulement le résultat.

## Construire et lancer l'image

▶️ Construire l'image seule, sans la lancer :

```bash
docker build -t esnl-cad:1.0.0 .
```

Cette commande exécute les tests dans l'étape `tests` : la construction échoue, et aucune image n'est produite, si l'un d'eux échoue.

▶️ Lancer l'image sans Docker Compose :

```bash
docker run -d --name esnl-cad -p 8080:8080 esnl-cad:1.0.0
```

---
# Ajouter un outil
---

Chaque outil suit la même organisation en quatre fichiers. Pour ajouter un outil nommé par exemple `mon-outil` :

| Fichier | Rôle |
|---|---|
| `src/js/outils/mon-outil.js` | La logique, sur le modèle de `nom-image.js` : une fonction qui reçoit la saisie et renvoie un résultat. |
| `tests/mon-outil.test.js` | Les tests de cette logique, sur le modèle de `nom-image.test.js`. |
| `src/mon-outil.html` | La page, sur le modèle de `nom-image.html`, qui charge les deux scripts ci-dessous. |
| `src/js/pages/mon-outil-page.js` | La lecture des champs de la page et l'affichage du résultat. |

Il faut ensuite ajouter le lien vers la nouvelle page dans le menu de chaque fichier HTML, et une carte sur la page d'accueil `src/index.html`.

---
# Pipeline CI/CD
---

Le pipeline est décrit dans `.github/workflows/ci-cd.yml` et s'exécute avec GitHub Actions.

## Déclenchement

| Événement | Jobs exécutés |
|---|---|
| Push sur `main` | Intégration, Image (avec publication), Déploiement |
| Pull request vers `main` | Intégration, Image (sans publication) |

## Jobs

| Job | Étapes | Condition |
|---|---|---|
| Intégration | installation des dépendances (`npm ci`), lint (`npm run lint`), tests (`npm test`) | toujours |
| Image | construction de l'image multistage, analyse des vulnérabilités avec Trivy (rapport non bloquant sur les niveaux CRITICAL et HIGH), publication sur GitHub Container Registry | après la réussite d'Intégration ; publication sur push uniquement |
| Déploiement | exécution de `deploy.sh` : téléchargement de l'image, lancement du conteneur, attente de l'état `healthy`, vérification de la page d'accueil | après la réussite d'Image, sur push uniquement |

Chaque job ne démarre que si le précédent a réussi : une erreur de lint, un test en échec ou une image qui ne se construit pas empêchent la publication et le déploiement. Les actions utilisées sont épinglées par l'empreinte (SHA) de leur commit, qui ne peut pas être déplacée vers un autre code.

## Image publiée

L'image est publiée sous le nom `ghcr.io/dolon-svg/esnl-cad`, avec l'étiquette `sha-` suivie des 7 premiers caractères du commit qui l'a produite (par exemple `sha-f5b2d39`). Les versions publiées sont visibles dans la rubrique « Packages » du dépôt.

## Secrets nécessaires

| Secret | Contenu | Utilisé par |
|---|---|---|
| `GHCR_TOKEN` | jeton personnel GitHub (classic) avec la seule portée `read:packages` | `deploy.sh`, pour télécharger l'image |

Le job Image publie avec le jeton automatique `GITHUB_TOKEN`, qui ne demande aucune configuration.

## Déployer à la main

▶️ Depuis le dossier du projet, avec Docker et le jeton :

```bash
export GHCR_USER=dolon-svg
read -rs GHCR_TOKEN
export GHCR_TOKEN
bash deploy.sh ghcr.io/dolon-svg/esnl-cad sha-f5b2d39
```

Le script s'arrête avec un code d'erreur si le conteneur n'atteint pas l'état `healthy` ou si la page d'accueil ne répond pas.

▶️ Après usage, fermer la connexion au registre et effacer le jeton du terminal :

```bash
docker compose down
docker logout ghcr.io
unset GHCR_TOKEN
```

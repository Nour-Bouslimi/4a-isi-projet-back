# 4a-isi-projet-back — Pol-eat-heck

API back-end de l'application **Pol-eat-heck** : menus à la semaine et système de réservation.
Développée en **Python / FastAPI**, avec une base **SQLite**.

## Collaborateurs
- Meina EL Khattat — Base de données
- Nour EL Houda Bouslimi — Back-end
- Jude HOUANSOU — Front-end

## Projets liés
- Base de données : https://github.com/Nour-Bouslimi/4a-isi-projet-db
- Front-end : https://github.com/Nour-Bouslimi/4a-isi-projet-front

## Installation (Windows, cmd)
```cmd
git clone --recurse-submodules https://github.com/Nour-Bouslimi/4a-isi-projet-back.git
cd 4a-isi-projet-back
python -m venv .venv
.venv\Scripts\activate.bat
pip install -r requirements.txt
python init_db.py
```

## Lancer le serveur
```cmd
fastapi dev app/main.py
```
- Front : http://127.0.0.1:8000/
- API : http://127.0.0.1:8000/api/
- Documentation interactive (Swagger) : http://127.0.0.1:8000/docs

## Créer un administrateur
Uniquement en ligne de commande (aucune route API ne permet de créer un admin) :
```cmd
python create_admin.py <nom_utilisateur> <mot_de_passe>
```

## Dépendances
| Paquet | Rôle |
|---|---|
| `fastapi[standard]` | Framework web, serveur uvicorn, doc `/docs` |
| `sqlmodel` | ORM : classes Python ↔ tables SQLite |
| `pyjwt` | Tokens d'authentification JWT |
| `pwdlib[argon2]` | Hachage des mots de passe |
| `pytest` | Tests automatiques |

## Conception

### Architecture
```mermaid
flowchart LR
  F["Front<br/>HTML/CSS/JS"] -- "fetch JSON + token" --> A["API FastAPI<br/>/api/..."]
  A --> S["Sécurité<br/>argon2 + JWT"]
  A -- "SQLModel" --> DB[("SQLite")]
```

### Structure du projet
```
4a-isi-projet-back/
├── app/
│   ├── main.py              # point d'entrée, CORS, branchement des routers, front statique
│   ├── config.py            # paramètres (URL base, clé secrète JWT)
│   ├── database.py          # connexion SQLite, session par requête
│   ├── models.py            # les 7 tables, miroir de db/schema.sql
│   ├── schemas.py           # données de l'API quand elles diffèrent des tables
│   ├── security.py          # hachage argon2, génération de mot de passe, tokens JWT
│   ├── dependances.py       # contrôle d'accès : connecté / actif (non bloqué) / admin
│   └── routers/
│       ├── auth.py          # inscription, connexion
│       ├── utilisateurs.py  # profil, mot de passe, liste et blocage (admin)
│       ├── produits.py      # CRUD produits, stock
│       ├── fermetures.py    # jours de fermeture
│       ├── menus.py         # menus (produits N-N), disponibilité par dates
│       └── commandes.py     # commandes + règles métier, total calculé
├── db/                      # submodule : dépôt 4a-isi-projet-db (schema.sql)
├── front/                   # submodule : dépôt 4a-isi-projet-front
├── create_admin.py          # création d'un admin en ligne de commande
├── init_db.py               # crée poleatheck.db depuis db/schema.sql
├── requirements.txt
└── README.md
```

### Routes (préfixe `/api`)
| Méthode | Route | Accès | Description |
|---|---|---|---|
| GET | `/` | public | Version de l'API |
| POST | `/auth/inscription` | public | Créer un compte (mot de passe généré, renvoyé une fois) |
| POST | `/auth/connexion` | public | Formulaire username/password -> token JWT |
| GET | `/utilisateurs/me` | connecté | Mon profil |
| PATCH | `/utilisateurs/me/mot-de-passe` | connecté | Changer mon mot de passe |
| GET | `/utilisateurs` | admin | Lister les utilisateurs |
| PATCH | `/utilisateurs/{id}/blocage` | admin | Bloquer / débloquer |
| GET | `/produits?disponibles_seulement=` | public | Lister les produits |
| GET | `/produits/{id}` | public | Détail d'un produit |
| POST | `/produits` | admin | Créer un produit |
| PUT | `/produits/{id}` | admin | Modifier un produit |
| PATCH | `/produits/{id}/stock` | admin | Modifier stock / disponibilité |
| DELETE | `/produits/{id}` | admin | Supprimer (refusé si déjà commandé) |
| GET | `/fermetures` | public | Lister les jours de fermeture |
| POST | `/fermetures` | admin | Ajouter un jour de fermeture |
| DELETE | `/fermetures/{id}` | admin | Supprimer un jour de fermeture |
| GET | `/menus?jour=AAAA-MM-JJ` | public | Lister les menus (filtre optionnel par jour) |
| GET | `/menus/{id}` | public | Détail d'un menu avec ses produits |
| POST | `/menus` | admin | Créer un menu (`produit_ids`) |
| PATCH | `/menus/{id}/disponibilite` | admin | Modifier les dates de disponibilité |
| DELETE | `/menus/{id}` | admin | Supprimer (refusé si déjà commandé) |
| POST | `/commandes` | connecté non bloqué | Passer une commande |
| GET | `/commandes/me` | connecté | Mes commandes (avec total) |
| GET | `/commandes?jour=AAAA-MM-JJ` | admin | Lister les commandes |
| PATCH | `/commandes/{id}/statut` | admin | Changer le statut |


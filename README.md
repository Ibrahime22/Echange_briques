# Échange de briques LEGO

**Français** · [English](README.en.md)

Application web qui permet aux membres d'échanger des pièces LEGO entre eux : chacun publie les briques dont il n'a plus besoin et propose des échanges pour obtenir celles qui lui manquent.

![Accueil](docs/captures/accueil.png)

## Fonctionnalités

- Catalogue de briques (couleur, forme, valeur) avec images
- Création d'un échange : choix des briques et des quantités
- Liste de tous les échanges et page de détail de chaque échange
- « Mes échanges » : suivi et suppression de ses propres échanges
- Sécurité des en-têtes HTTP (Helmet), compression et CORS
- Pages « À propos » et « Confidentialité »

| Échanges | Créer un échange |
|---|---|
| ![Échanges](docs/captures/echanges.png) | ![Créer un échange](docs/captures/creer-echange.png) |
| **Détail d'un échange** | **À propos** |
| ![Détail](docs/captures/voir-echange.png) | ![À propos](docs/captures/a-propos.png) |

## Technologies

| Partie | Technologies |
|---|---|
| Serveur | Node.js, Express |
| Vues | Handlebars (express-handlebars), CSS |
| Base de données | SQLite (sqlite, sqlite3) |
| Sécurité | Helmet, CORS |
| Divers | compression, dotenv, nodemon |

## Démarrer

```bash
npm install
cp .env.example .env
npm run dev        # ou : npm start
```

Puis ouvrir http://localhost:5000.

Au premier lancement, la base `lego_exchange_app.db` est créée automatiquement avec des briques et des utilisateurs de démonstration.

## Structure

```
config/db.js        Création de la base et données de démonstration
model/exchange.js   Accès aux données des échanges
server.js           Serveur Express et routes
validations.js      Validation des formulaires
views/              Pages Handlebars
public/             CSS et images des briques
```

## Licence

[MIT](LICENSE)

## Auteur

**Ibrahima Diallo** · [GitHub](https://github.com/Ibrahime22) · [LinkedIn](https://www.linkedin.com/in/ibrahima-diallo-31b52b160)

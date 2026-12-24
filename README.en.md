# LEGO Brick Exchange

[Français](README.md) · **English**

Web application that lets members trade LEGO pieces: each member lists the bricks they no longer need and proposes trades to get the ones they are missing.

![Home](docs/captures/accueil.png)

## Features

- Brick catalogue (colour, shape, value) with pictures
- Create a trade: pick bricks and quantities
- List of all trades and a detail page for each one
- "My trades": follow and delete your own trades
- HTTP header security (Helmet), compression and CORS
- "About" and "Privacy" pages

| Trades | Create a trade |
|---|---|
| ![Trades](docs/captures/echanges.png) | ![Create a trade](docs/captures/creer-echange.png) |
| **Trade details** | **About** |
| ![Details](docs/captures/voir-echange.png) | ![About](docs/captures/a-propos.png) |

## Technologies

| Part | Technologies |
|---|---|
| Server | Node.js, Express |
| Views | Handlebars (express-handlebars), CSS |
| Database | SQLite (sqlite, sqlite3) |
| Security | Helmet, CORS |
| Other | compression, dotenv, nodemon |

## Getting started

```bash
npm install
cp .env.example .env
npm run dev        # or: npm start
```

Then open http://localhost:5000.

On first launch, the `lego_exchange_app.db` database is created automatically with demo bricks and users.

## Structure

```
config/db.js        Database creation and demo data
model/exchange.js   Trade data access
server.js           Express server and routes
validations.js      Form validation
views/              Handlebars pages
public/             CSS and brick images
```

## License

[MIT](LICENSE)

## Author

**Ibrahima Diallo** · [GitHub](https://github.com/Ibrahime22) · [LinkedIn](https://www.linkedin.com/in/ibrahima-diallo-31b52b160)

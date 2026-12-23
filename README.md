# Node Farm

Node Farm is a small server-rendered farm shop built with Node.js core modules. It reads product records from a local JSON file and combines them with HTML templates to serve a product overview, individual product pages, and a JSON endpoint.

## Features

- Built-in `http`, `fs`, and `url` modules; no third-party packages are required.
- Product overview assembled from the records in `dev-data/data.json`.
- Individual product pages populated from reusable HTML templates.
- JSON API endpoint for the complete product catalog.
- Simple 404 response for unknown routes.

## Requirements

- Node.js (a recent LTS release is recommended)

## Run locally

From the project directory, start the server with:

```bash
node index.js
```

The server listens on `http://127.0.0.1:8000`. Open that address in a browser to view the catalog. Stop the server with `Ctrl+C`.

## Routes

| Method | Path | Description |
| --- | --- | --- |
| GET | `/` or `/overview` | Displays all products. |
| GET | `/product?id=<id>` | Displays the product whose array index matches `id` (for example, `/product?id=0`). |
| GET | `/api` | Returns the product catalog as JSON. |
| Any | Other paths | Returns a 404 page. |

## Project structure

```text
.
├── dev-data/
│   └── data.json              # Product catalog
├── modules/
│   └── replaceTemplate.js     # Replaces template placeholders with product values
├── templates/
│   ├── template-card.html     # Product card markup
│   ├── template-overview.html # Catalog page markup
│   └── template-product.html  # Product detail page markup
├── txt/                       # Files used by the file-system examples
└── index.js                   # HTTP server and route handling
```

## Product data

Each object in `dev-data/data.json` contains the fields used by the templates: `id`, `productName`, `image`, `from`, `nutrients`, `quantity`, `price`, `organic`, and `description`. The detail route currently selects a product by its position in the JSON array, so keep the `id` values aligned with array indexes when editing the sample catalog.

## Notes

The server reads the templates and product data when it starts. Restart it after changing those files. The app is intended as a learning project demonstrating Node.js HTTP handling, file reading, routing, and basic server-side HTML templating; it does not include persistence, input validation, or a production deployment setup.

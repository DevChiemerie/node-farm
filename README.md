# Node Farm

Node Farm is a small server-rendered farm shop built with Node.js. It reads product data from a local JSON file and combines it with HTML templates to serve a product overview, individual product pages, and a JSON endpoint.

## Features

- HTTP server built with Node.js core modules.
- Product overview and detail pages rendered from reusable HTML templates.
- JSON API endpoint for the product catalog.
- `slugify` used to create URL-friendly product names.
- 404 response for unknown routes.

## Requirements

- Node.js and npm

## Setup and run

Install the project dependencies:

```bash
npm install
```

Start the server:

```bash
npm start
```

The server listens at <http://127.0.0.1:8000>. Stop it with `Ctrl+C`.

## Routes

| Method | Path | Description |
| --- | --- | --- |
| GET | `/` or `/overview` | Displays all products. |
| GET | `/product?id=<index>` | Displays the product at the given array index, such as `/product?id=0`. |
| GET | `/api` | Returns the product catalog as JSON. |
| Any | Other paths | Returns a 404 page. |

## Project structure

```text
.
├── dev-data/
│   └── data.json              # Product catalog
├── modules/
│   └── replaceTemplate.js     # Fills template placeholders with product values
├── templates/
│   ├── template-card.html     # Product card markup
│   ├── template-overview.html # Catalog page markup
│   └── template-product.html  # Product detail page markup
├── txt/                       # Files used by the file-system examples
├── index.js                   # HTTP server and route handling
├── package.json
└── .gitignore
```

## Product data

Products are stored in `dev-data/data.json`. Each record includes fields used by the templates, such as `productName`, `image`, `price`, and `description`. The detail route uses the query parameter as an array index, so use a valid index from the catalog (for example, `0`).

The server loads the product data and templates at startup. Restart the server after editing those files. This project is a learning example for Node.js HTTP handling, file reading, routing, and server-side HTML templating.

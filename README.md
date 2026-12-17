# Audioverse API

The Audioverse storefront uses this Express service to load products, save carts and turn successful Stripe payments into orders. MongoDB stores the product and user records.

[Frontend](https://github.com/Aryan-Dahiya-23/ecommerce-frontend) · [Full-stack project](https://github.com/Aryan-Dahiya-23/Audioverse)

## Run the API

Use Node.js 22, npm, a development MongoDB database and Stripe test credentials. Create a local `.env` beside [index.js](index.js) and fill in the test key.

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/audioverse_dev
PORT=4000
STRIPE_KEY=
```

```sh
npm ci
node index.js
```

From a second terminal, run `curl -i http://localhost:4000/products`. An empty array is expected for a new database. See [Load the catalog and verify checkout](docs/catalog-and-checkout.md) for the sample catalog and payment checks.

## Connect a local browser

In your development copy of [index.js](index.js), set the CORS origin to `http://localhost:3000`. Update the Stripe success and cancellation URLs to that origin too, keeping the `/success` path for cart checkout. Restart the API. Set `REACT_APP_URL=http://localhost:4000` in the frontend.

The [authentication controller](controllers/authController.js) handles registration, login and session checks. The [models](models) define the stored data. Run `node --check index.js` for a syntax check. The package test script is a placeholder.

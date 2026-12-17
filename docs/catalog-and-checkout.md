# Load the catalog and verify checkout

## Seed a development database

The insert in [index.js](../index.js) is commented out. From the repository root, run this once against an empty development database. It imports [sample products](../data.js) through the [Product model](../models/Product.js) and skips a populated collection.

```sh
node --env-file=.env --input-type=module <<'JS'
import mongoose from 'mongoose'
import Product from './models/Product.js'
import products from './data.js'

await mongoose.connect(process.env.MONGO_URI)
try {
  if (await Product.countDocuments() === 0) {
    await Product.insertMany(products)
  }
  console.log('Catalog size:', await Product.countDocuments())
} finally {
  await mongoose.disconnect()
}
JS
```

## Trace a purchase

1. Read `GET /products`. Copy an `_id` and check that `GET /product/:id` returns the same item.
2. Register a test shopper with the frontend. After login, inspect `GET /user?email=…`. A missing account returns 404. A cart change posts `email` and `updatedUser` to `/updateuser`.
3. With Stripe in test mode, forward events using `stripe listen --events payment_intent.succeeded --forward-to localhost:4000/webhook`. Configure the local handler’s `webhookSecret` with the listener signing secret in your development copy. Keep it out of commits. Restart Node.
4. Check `POST /create-checkout-session`. The cart submits `userEmail` and `subtotal` in rupees. The API multiplies by 100 and returns a nested `session` object. The separate `POST /api/checkout` accepts `amount` and returns `sessionId`.
5. Complete test checkout and verify the order in the user record. The webhook reads payment metadata and calls `updateOrders`. If the browser returns before the order appears, inspect event delivery and server logs. Signature verification depends on the raw request body being preserved before JSON parsing.

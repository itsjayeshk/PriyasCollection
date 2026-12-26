# Priya’s Collection

A server-rendered product catalog built with Node.js, Express, EJS and MongoDB. Visitors can explore listings, create accounts and write reviews. The app uses Passport for authentication and Cloudinary for product images.

## Local setup

1. Install Node.js 24.11.1 and start MongoDB. Use a separate development database.
2. Run `npm ci` from the repository root.
3. Create a local `.env` file with the variables below. Use your own Cloudinary development account and a randomly generated session secret. Keep the file out of Git.

```dotenv
MONGO_URL=mongodb://127.0.0.1:27017/priyas_collection_dev
SESSION_SECRET=replace-with-a-long-random-value
CLOUD_NAME=
CLOUD_API_KEY=
CLOUD_API_SECRET=
PORT=8080
```

4. Start the app with `node app.js` and open [the catalog](http://localhost:8080/listings).

## Project layout

- `routes/` and `controllers/` handle listings, reviews and accounts.
- `models/` defines the MongoDB documents.
- `views/` contains EJS pages and shared templates.
- `public/` contains styles, images and browser scripts.

To check a local change, register a test user, create a listing with a test image, open the listing and submit a review. Use only a disposable database for seed scripts.

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="420" alt="truenavi api">
  </picture>
</h1>

<p align="center"><b>The map behind TrueNavi.</b><br>It keeps the places and paths, and finds the shortest way.</p>


[TrueNavi](https://github.com/dejesusbg/truenavi) is an app that guides blind people by voice. This is the part you don't see: it saves the map
that someone draws, and answers "how do I get from here to there?"

## What you can ask it

- "Which places are there?" `GET /api/nodes`
- "Which ones are near me?" `GET /api/nodes/radius/:lat/:lng/:distance`
- "What's the shortest way from A to B?" `GET /api/routes/:start/:end`
- "What language does this phone use?" `GET /api/preferences`
- "Add this place to the map." `POST /api/nodes`

[See everything it can do](docs/details.md)

## Get TrueNavi API

You need [Node.js](https://nodejs.org) and [MongoDB](https://www.mongodb.com/docs/manual/installation/).

1. Download it:

   ```sh
   git clone https://github.com/dejesusbg/truenavi-api.git && cd truenavi-api
   npm install
   npm install --no-save @types/express-serve-static-core@5.0.6
   ```

2. Create a file called `.env`. Use a long, random secret:

   ```sh
   MONGO_URI=mongodb://localhost:27017/truenavi
   JWT_SECRET=a-long-random-text
   JWT_EXPIRE=30d
   ```

3. Start it:

   ```sh
   npm run build && npm start
   ```

4. Open [localhost:5000](http://localhost:5000). It should say "TrueNavi API is running..."

## How to use it

1. **Create an admin:**

   ```sh
   curl -X POST localhost:5000/api/auth/register -H "Content-Type: application/json" \
     -d '{"name": "Your name", "email": "you@example.com", "password": "a-good-password"}'
   ```

2. **Draw the map** on the [TrueNavi website](https://github.com/dejesusbg/truenavi), signing in as that admin.
3. **Use the app.** It asks this API for the rest.

## Is it safe?

- Passwords are saved scrambled, never as you typed them.
- Only admins can change the map.
- **Anyone who can reach the API can create an admin.** Close `/api/auth/register` before you put it on the internet.
- It doesn't know who uses the app. Each phone is just a random number.

## Questions

**Why can't I sign in?** Check that `.env` has `JWT_SECRET` and `JWT_EXPIRE`. Without them it can't create your token.

**Why is port 5000 taken?** On a Mac, AirPlay uses it. Add `PORT=5001` to `.env`, and use that number in TrueNavi too.

**What is that second `npm install` for?** A newer version of that package is stricter, and the build stops with an error. This uses the one that works.

**Can I use Docker?** Not right now, for the same reason. If you add that package to `package.json` with version `5.0.6`, `docker compose up --build` can build it,
and it brings its own MongoDB.

**Why did my change not appear?** `npm run dev` watches the built files. Run `npm run build` after you change something.

## Want to help?

[Open an issue](https://github.com/dejesusbg/truenavi-api/issues) if something breaks, or look at [the app and the website](https://github.com/dejesusbg/truenavi).

[MIT license](LICENSE)

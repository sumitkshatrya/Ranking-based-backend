# Points Claim System — Backend

Express/MongoDB API with users, points, leaderboard, history and health routes. Dependencies include Helmet, rate limiting and JWT-related tooling.

## Project structure

- `src/` — Application source

## Run locally

Install Node.js and npm. Use the repository's existing lockfiles and configure any required services before starting.


```bash
git clone https://github.com/sumitkshatrya/Ranking-based-backend.git
cd Ranking-based-backend
```
### Application


```bash
npm install
npm start
```
### Configuration

Configure the local backend environment based on the service initialization and configuration modules. Use a development MongoDB database, a unique local signing secret where JWT is used, and sandbox credentials for third-party integrations. Do not copy production credentials into the project or commit local `.env` files.

## Technology

`express` · `mongoose` · `jsonwebtoken`

## Verification

Pair with [Ranking-based-frontend](https://github.com/sumitkshatrya/Ranking-based-frontend); verify the health endpoint, test a points claim and check the leaderboard/history with a development database.

The commands above are defined by the repository. Build and runtime results should be checked in the target environment before deployment.

## Maintenance

Keep changes focused, document configuration requirements, and follow the [commit and review conventions](https://github.com/sumitkshatrya/sumitkshatrya/blob/main/CONTRIBUTING.md). Report reproducible bugs through the repository's issue tracker without including credentials or personal data.

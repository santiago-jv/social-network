# Social network frontend

Angular application shell for a social network. `src/main.ts` bootstraps the client. `src/app/app.config.ts` configures providers and `src/app/app.routes.ts` defines navigation.

## Local development

Use the local Angular server to inspect the app. The deployment workflow targets Vercel production on pushes and pull requests to `main`. Review its triggers before opening a pull request.

```sh
npm ci
npm start
```

Run `npm run build` to check the production build locally.

# nodeapp-ts-vp-template

A minimal Node.js app template using TypeScript and [Vite Plus](https://viteplus.dev).

## Usage

```sh
vp create github:acrilique/nodeapp-ts-vp-template --directory my-app
cd my-app
vp run start
```

The `vp create` command is interactive and allows you to choose a package manager of your preference amongst other things.

## Scripts

| Command          | Description                          |
| ---------------- | ------------------------------------ |
| `vp check`       | Format, lint and typecheck           |
| `vp pack`        | Build to `dist/app.mjs`              |
| `vp run start`   | Pack and run the app                 |

## Project Structure

```
.
├── src/
│   └── app.ts          # Application entry point
├── dist/               # Build output (gitignored)
├── node_modules/       # Dependencies (gitignored)
├── package.json
├── tsconfig.json
├── vite.config.ts      # Vite Plus configuration
└── .gitignore
```

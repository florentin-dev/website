# Astro Starter Kit: Minimal

```sh
bun create astro@latest -- --template minimal
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

# florentin.dev Website

This is the source code for [florentin.dev](https://florentin.dev).

## Philosophy

This project is built for **high velocity** and **low maintenance**. It is designed to be managed by a **solo developer** with minimal overhead.

## Tech Stack

- **Runtime**: [Bun](https://bun.sh)
- **Framework**: [Astro](https://astro.build)
- **Platform**: [Cloudflare Workers](https://workers.cloudflare.com)
- **Styling**: [Tailwind CSS](https://tailwindcss.com)

## Development

### Prerequisites

- [Bun](https://bun.sh) installed.

### Commands

```sh
# Install dependencies
bun install

# Start development server
bun run dev

# Build for production
bun run build

# Deploy to Cloudflare
bun run deploy
```

## Project Structure

- `src/`: Source code
- `public/`: Static assets
- `wrangler.jsonc`: Cloudflare configuration
- `astro.config.mjs`: Astro configuration

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command               | Action                                           |
| :-------------------- | :----------------------------------------------- |
| `bun install`         | Installs dependencies                            |
| `bun dev`             | Starts local dev server at `localhost:4321`      |
| `bun build`           | Build your production site to `./dist/`          |
| `bun preview`         | Preview your build locally, before deploying     |
| `bun astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `bun astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).

# Turborepo with Biome

A minimal Turborepo starter with [Biome](https://biomejs.dev/) configured for linting and formatting.

## What's inside?

This Turborepo includes:

### Packages

- `typescript-config`: Shared TypeScript configurations for base, Next.js, and React library projects

### Utilities

This Turborepo has some additional tools already setup for you:

- [TypeScript](https://www.typescriptlang.org/) for static type checking
- [Biome](https://biomejs.dev/) for code linting, formatting, and import organization
- [Turborepo](https://turborepo.dev/) for build system and task management

## Development

### Install dependencies

```bash
pnpm install
```

### Lint and format

```bash
# Check code
pnpm lint

# Auto-fix issues
pnpm lint:fix
```

### Type checking

```bash
pnpm check-types
```

### Build

```bash
pnpm build
```

### Development

```bash
pnpm dev
```

## Useful Links

Learn more about the power of Turborepo:

- [Tasks](https://turborepo.dev/docs/crafting-your-repository/running-tasks)
- [Caching](https://turborepo.dev/docs/crafting-your-repository/caching)
- [Remote Caching](https://turborepo.dev/docs/core-concepts/remote-caching)
- [Filtering](https://turborepo.dev/docs/crafting-your-repository/running-tasks#using-filters)
- [Configuration Options](https://turborepo.dev/docs/reference/configuration)
- [CLI Usage](https://turborepo.dev/docs/reference/command-line-reference)

Learn more about Biome:

- [Getting Started](https://biomejs.dev/docs/getting-started)
- [Linting](https://biomejs.dev/docs/linter)
- [Formatting](https://biomejs.dev/docs/formatter)
- [Configuration](https://biomejs.dev/docs/reference/configuration)

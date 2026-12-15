<h1 align="center">typescript-eslint</h1>

<p align="center">Monorepo for typescript-eslint: powerful static analysis for JavaScript and TypeScript</p>

<p align="center">
    <img src="https://github.com/typescript-eslint/typescript-eslint/workflows/CI/badge.svg" alt="CI" />
    <a href="https://opencollective.com/typescript-eslint"><img src="https://opencollective.com/typescript-eslint/all/badge.svg?label=financial+contributors&style=flat-square" alt="Financial Contributors on Open Collective" /></a>
    <a href="https://www.npmjs.com/package/@typescript-eslint/typescript-estree"><img src="https://img.shields.io/npm/dm/@typescript-eslint/typescript-estree.svg?style=flat-square" alt="NPM Downloads" /></a>
    <a href="https://codecov.io/gh/typescript-eslint/typescript-eslint"><img alt="Codecov" src="https://img.shields.io/codecov/c/github/typescript-eslint/typescript-eslint.svg?style=flat-square"></a>
</p>

<!-- markdownlint-disable MD033 -->
<p align="center">
👇
</p>
<p align="center">
  See <strong><a href="https://typescript-eslint.io">typescript-eslint.io</a></strong> for documentation on the latest released version.
</p>
<p align="center">
<small>
  See <strong><a href="https://main--typescript-eslint.netlify.app">main--typescript-eslint.netlify.app</a></strong> for documentation on the latest <a href="https://main--typescript-eslint.netlify.app/users/versioning">canary release</a>.
</small>
</p>
<p align="center">
👆
</p>
<!-- markdownlint-enable MD033 -->

## Quickstart & Run Commands

Use Node.js 24 and Corepack. Corepack selects the pnpm version pinned in package.json. The existing root start script serves the docs at http://localhost:3000; the lint packages are libraries, not another server.

```bash
git clone https://github.com/rriyansh/typescript-eslint.git
cd typescript-eslint
corepack pnpm install --frozen-lockfile
corepack pnpm run start
```

## Code Contributors

This project exists thanks to the awesome people who contribute code and documentation:

<a href="https://github.com/typescript-eslint/typescript-eslint/graphs/contributors"><img alt="Gallery of all contributors' profile photos" src="https://opencollective.com/typescript-eslint/contributors.svg?width=890&button=false" /></a>

🙏 An extra special thanks goes out to the wonderful people listed in <https://github.com/typescript-eslint/typescript-eslint/graphs/contributors>.

## Financial Contributors

In addition to submitting code and documentation updates, you can help us sustain our community by becoming a financial contributor [[Click here to contribute - every little bit helps!](https://opencollective.com/typescript-eslint/contribute)]

<a href="https://www.netlify.com">
  <img src="https://www.netlify.com/img/global/badges/netlify-light.svg" alt="Deploys by Netlify" />
</a>

## Reviewing a lint rule in this fork

For changes under `packages/eslint-plugin/src/rules`, start with the plugin suite rather than running every workspace test. Use the root `package.json` to select the Node and pnpm versions before installing from the lockfile.

```sh
pnpm install --frozen-lockfile
pnpm exec nx test eslint-plugin
```

The corresponding fixtures live in `packages/eslint-plugin/tests/rules`. For a type-aware regression, keep the TypeScript version and parser options in the reproduction: the plugin's Vitest config handles some tests differently on TypeScript 4.8. The plugin target is a focused check, not a replacement for the root `pnpm test` suite. See the [upstream local development guide](https://typescript-eslint.io/contributing/local-development/) for workspace setup and broader verification.

## License

typescript-eslint inherits is licensed under a permissive MIT license.

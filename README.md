# Marty Blog

Marty Blog is the React package behind the Marty Identity Protocol blog and guides. It provides article, author, and foundations pages, the underlying content, and metadata for host applications. The host supplies routing, its Material UI theme, and the public image paths referenced by articles.

## Use in an application

Install the tarball from the [v0.1.9 GitHub release](https://github.com/ElevenID/marty-blog/releases/tag/v0.1.9) into a React application. The peer dependencies are listed in [package.json](package.json).

```sh
npm install https://github.com/ElevenID/marty-blog/releases/download/v0.1.9/elevenid-marty-blog-0.1.9.tgz
```

```js
import { BlogPage } from '@elevenid/marty-blog';
import BlogPostPage from '@elevenid/marty-blog/blog-post-page';
```

See [the public entry point](src/index.js) for the available components and content. Import individual pages from the package subpaths when the host needs to load them separately.

## Develop locally

Use Node.js 24. The [version file](.node-version) pins the local toolchain. CI uses Ubuntu 26.04 LTS on AMD64.

```sh
npm ci
npm run lint
npm run test:coverage
```

`npm run build` produces the package's ESM bundles in `dist/`. `npm run dev` rebuilds them when source files change. Render those bundles through a host application to preview the pages.

## License

[AGPL-3.0-only](LICENSE)

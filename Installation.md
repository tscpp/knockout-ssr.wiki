## Installation

The library runs in [Node.JS](https://nodejs.org/) which is required to be installed prior.

The library is shipped as a package on [npm](https://www.npmjs.com/package/knockout-ssr). You can add the library as a dev-dependency by running the below command.

```sh
npm install --save-dev knockout-ssr
```

## Usage

### Integration

`knockout-ssr` is pre-equipped with integrations for various build tools. See below for the complete list of supported build tools. For other tools or custom build processes, use either the [CLI](#cli) or [API](#api).

- [Rollup](https://rollupjs.org/) - `knockout-ssr/rollup`
- [Vite](https://vitejs.dev/) - `knockout-ssr/vite`
- [Webpack](https://webpack.js.org/) - `knockout-ssr/`

### CLI

The library comes with a command-line interface which can be used to render individual documents. The cli does not yet support rendering multiple documents in one go.

```sh
npx knockout-ssr --input view.html --outdir build
```

Run `knockout-ssr --help` to see all available flags.

### API

The API is written in node.js-flavoured javascript. The main module exports the function `render` which takes an input document and renders bindings into it.

```js
import { render } from 'knockout-ssr';

const document = `
  <!-- ko ssr: ./viewmodel.js -->
    <p data-bind="text: message"></p>
  <!-- /ko -->
`;

const generated = await render(document, {
  plugins: [...],
  filename: '...',
});

generated.document
// <p data-bind="text: message">Hello world!</p>
```
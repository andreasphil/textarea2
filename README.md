# Textarea2 🪼

**A better plain-text input web component**

- 🎈 Progressively enhances the textarea with tabs, lists, and more
- 🍦 Native web component that works with vanilla JS or any framework
- 🧑‍🔧 Highly customizable to support completions, syntax highlighting, and custom lists
- 👌 Fully typed and tested
- 🐛 Tiny (<7 kB min+gzip) footprint

## Installation

From a CDN:

```js
import { Textarea2 } from "https://esm.sh/gh/andreasphil/textarea2@<tag>";
```

With a package manager:

```sh
pnpm install github:andreasphil/textarea2#<tag>
```

## Usage

Import and define the custom element:

```ts
import { Textarea2 } from "@andreasphil/textarea2";

Textarea2.define();
```

In your HTML, wrap your `textarea` with a `textarea-2` element:

```html
<textarea-2 overscroll>
  <textarea></textarea>
</textarea-2>
```

Because Textarea2 _progressively enhances_ an existing textarea, you mostly keep working with the regular HTML textarea, for example to get and set the value or to manage readonly states. On top of that, Textarea2 offers a few tools to extend the textarea, explained below.

### Plugins

[Plugins](./src/plugins/) provide most of the functionality. Enable them _per instance:_

```js
import {
  FlipLinesPlugin,
  FullLineEditsPlugin,
  ListsPlugin,
  TabsPlugin,
} from "@andreasphil/textarea2";

const textarea2 = document.querySelector("textarea-2");

textarea2
  .use(new FlipLinesPlugin())
  .use(new FullLineEditsPlugin())
  .use(new ListsPlugin())
  .use(new TabsPlugin());
```

If you find yourself reusing the same set of plugins all the time, I recommend wrapping the Textarea2 component inside another custom element or whatever component system your framework offers.

### Autocomplete

Autocomplete is also a plugin, but needs a bit more configuration than the others:

```js
import { AutocompletePlugin } from "@andreasphil/textarea2";

const textarea2 = document.querySelector("textarea-2");

const completions = [
  {
    trigger: "/",
    id: "slash",
    commands: [
      {
        id: "example1",
        name: "Mention username",
        initial: true, // Shows the command immediately without searching
        value: "@username", // Can also be a function that returns a value
      },
    ],
  },
];

textarea2.use(new AutocompletePlugin(completions));
```

See [autocomplete.d.ts](./dist/src/plugins/autocomplete.d.ts).

`commands` can be either an array or a function returning an array. Use a function to return completions dynamically. Note that Textarea2 calls it frequently while the completion menu is open, and that it can't be async.

### Acting

Textarea2 instances expose an `act` method that gives you more powerful tools for updating the textarea content, managing selection, and more. Use it to extend a Textarea2 instance or to write your own plugins:

```js
const textarea2 = document.querySelector("textarea-2");

textarea2.act((context) => {
  // ...
});
```

See [textarea2.d.ts](./dist/src/textarea2.d.ts).

### Styling

The component only implements the minimum styling needed for layout and positioning. Everything else is left out on purpose, so it's easy to adapt to different applications and styles. There are two options:

- The component works and looks nice out of the box on pages with [@andreasphil/design-system](https://github.com/andreasphil/design-system).

- Alternatively, you can provide your own styles with a few lines of CSS. See [demo.css](./src/demo/demo.css) for an example.

Keep in mind that Textarea2 resets most of the textarea's own styles. It manages them rather strictly to support things like autosizing and [custom renderers](#customizing-how-text-looks). So define anything that affects text layout (such as fonts) or spacing (such as paddings, margins, and borders) on the `textarea-2` element instead of the `textarea`. Even better, define it on a container wrapping both.

### Customizing how text looks

Textarea2 separates text manipulation from how the value of the textarea is presented. This keeps the native textarea as a simple, reliable plaintext editor, while giving you flexibility in how the content looks. You can use this to implement syntax highlighting, formatting, and similar things.

Internally, Textarea2 makes the content of the textarea invisible. It then renders the value in an HTML container on top of the textarea, with the exact same spacing and formatting.

By default, Textarea2 uses a plaintext renderer without any special formatting. You can supply your own like this:

```js
textarea2.setRender(({ value, oldValue, out }) => {
  out.textContent = value;
});
```

`value` is the current value of the textarea that needs to be rendered. `out` is the HTML element to fill with the output you generate from the value. Check out the [plaintext renderer](./src/lib/render.js) for an example.

In simple cases, a full re-render every time might be enough. But keep in mind that Textarea2 calls the render function on every value change, which is quite frequent. You are responsible for keeping this performant. For example, you can use the `oldValue` to compare the new state with the previously rendered state and make more incremental updates to the DOM.

### Using a framework

If you're using a framework, you might want to let the framework take care of the rendering. That way, you can use framework components rather than generating HTML elements yourself, and most likely get all kinds of performance optimizations for free.

To do this, create the rendering element yourself and add the `custom` attribute. This tells Textarea2 not to render anything and to leave the output to you:

```html
<textarea-2>
  <textarea></textarea>
  <div class="t2-output" custom>
    <!-- Use your framework to render the output here based on the value. -->
  </div>
</textarea-2>
```

### API

See [textarea2.d.ts](./dist/src/textarea2.d.ts).

## Development

Tools: [Node](https://nodejs.org/) ∙ [pnpm](https://pnpm.io/) ∙ [Vitest](https://vitest.dev/) ∙ [Vite](https://vite.dev/)

```sh
node --run dev          # start the dev server
node --run test         # run tests
node --run test:watch   # run tests in watch mode
node --run build        # typecheck, emit declarations, and bundle
```

## Credits

- Open source packages listed in [package.json](./package.json)

Thanks 🙏

# Interactive engineering portfolio

A React and Vite portfolio companion to the GitHub profile. The blue FaultyTerminal visualization comes from React Bits (David Haz) and is integrated into the portfolio application with the original shader and CSS. See `public/react-bits-license.txt` for its license.

## Running locally

```sh
npm install
npm run dev
```

## Publishing

```sh
npm run build
```

The generated `dist` folder is published from the profile repository's `/docs` directory. Copy its built contents into `/docs` (retaining `.nojekyll`) and commit. The app uses relative build paths to support project-level GitHub Pages hosting.

The simulated terminal accepts only its predefined portfolio navigation commands; it never executes shell commands. The animation can be paused and respects reduced-motion preferences. If WebGL2 is unavailable, the CSS terminal backing and portfolio controls remain usable.

# XSquareCircle

React + Vite app that shows a blue circle centered inside a gold square.

## Run

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/
```

## How it works

- `div.square` holds `div.circle`; Flexbox centers the circle.
- The circle is round with `border-radius: 50%`, and both shapes scale down on small screens.

## Deploy (Vercel)

```bash
npx vercel --prod
```

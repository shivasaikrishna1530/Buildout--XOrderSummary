# Order Summary

A responsive order summary card for an annual music plan. It shows the selected plan, a link to change it, and actions to proceed to payment or cancel the order. The layout and background pattern adapt at a 450px breakpoint, and the payment and cancel actions change color on hover.

## Run locally

```bash
npm install
npm run dev
```

Open the local address printed by Vite.

## Build

```bash
npm run build
npm run preview
```

## Deploy

The public site is on Netlify. Publish a new production build with:

```bash
npm run build
npx netlify-cli deploy --dir=dist --no-build --prod
```

# Order Pad

A small point-of-sale order pad built with React. Pick an item from the menu,
choose a size and extras, the cart total updates live, then send the ticket to
the kitchen. Cart and tickets persist in `localStorage`, so a reload keeps the
open order.

## What it shows

- Function components with `useState`, `useMemo` and `useEffect`
- State lifted to one parent, passed down as props
- Derived totals (subtotal, 12% service, grand total) computed from cart lines
- Configurable items (size deltas and paid extras) merged into one cart line
- A modal item sheet, category filtering, ticket numbering and served state
- Phone layout with a bottom order bar and a slide-up cart

## Stack

React 18, Vite 5, plain CSS. No UI library, no state library.

## Run it

```bash
npm install
npm run dev      # local dev server
npm run build    # production build in dist/
```

Prices are demo data in Egyptian pounds. Nothing is charged.

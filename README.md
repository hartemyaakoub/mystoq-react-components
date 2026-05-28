# @mystoq/react

> React component library for Mystoq storefronts.

```bash
npm install @mystoq/react
```

```jsx
import { ProductCard } from "@mystoq/react";

<ProductCard
  product={{ id: "p_1", name: "حقيبة جلد", price: 349000, image_url: "/bag.jpg", stock: 5 }}
  onAdd={p => addToCart(p)}
/>
```

## Components

- `<ProductCard />` - drop-in product card with COD-friendly defaults
- More coming: `<CartDrawer />`, `<CheckoutForm />`, `<WilayaPicker />`

## Why?

Building a storefront from scratch is slow. These components match the
[Mystoq](https://mystoq.com) backend out of the box.

## License

MIT.

By [Hartem Yaakoub](https://hartem.tkawen.com).

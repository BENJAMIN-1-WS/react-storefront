<h1 align="center">React Storefront</h1>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-086989?style=flat-square">
  <img alt="React Router" src="https://img.shields.io/badge/React%20Router-343F50?style=flat-square">
  <img alt="webpack" src="https://img.shields.io/badge/webpack-485767?style=flat-square">
</p>

<p align="center"><strong>A storefront with 13 sample products, category filters, sortable columns and a cart that updates local stock.</strong></p>

<p align="center">
  <a href="https://github.com/BENJAMIN-1-WS/react-storefront/blob/master/src/pages/products.jsx">Catalog</a> ·
  <a href="https://github.com/BENJAMIN-1-WS/react-storefront/blob/master/src/pages/product.jsx">Product detail</a> ·
  <a href="https://github.com/BENJAMIN-1-WS/react-storefront/blob/master/src/pages/cart.jsx">Cart</a> ·
  <a href="https://github.com/BENJAMIN-1-WS/react-storefront/blob/master/src/store/fakeProductsService.js">Sample data</a>
</p>

## Try the storefront

From the project root, install the dependencies with Node.js and npm, then start the development server.

```sh
npm install
npm start
```

Open [localhost on port 9000](http://localhost:9000/). The [webpack configuration](https://github.com/BENJAMIN-1-WS/react-storefront/blob/master/webpack.config.js) serves the HTML from `dist` and falls back to the app for product URLs. This project uses React 17, React Router 5 and webpack-dev-server 3.

## A two-minute walkthrough

| Page | Try this | What to look for |
| --- | --- | --- |
| `/` | Filter by **Computer hardware** and sort by price | The selected category changes the rows available to the paginator |
| `/product/1` | Inspect the GeForce product | The URL parameter identifies an entry in the local catalog |
| `/cart` | Add two units of the $9 item from the catalog | The total for those two units is **$18.00** |
| `/` | Return to the catalog after checkout | The purchased quantity has been deducted from the original stock of six |

## How checkout works

[App.jsx](https://github.com/BENJAMIN-1-WS/react-storefront/blob/master/src/App.jsx) owns the cart and product list. Adding a product records its ID, quantity and price. The [cart page](https://github.com/BENJAMIN-1-WS/react-storefront/blob/master/src/pages/cart.jsx) calculates the total from these entries. Checkout updates the inventory in memory and clears the cart.

This is a front-end demonstration. Checkout does not process payments. Reload the page to return to the sample data.

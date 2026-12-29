# Maestro checkout demo

Maestro flows for the open-source [Sauce Labs My Demo App](https://github.com/saucelabs/my-demo-app-android), reported to [TestDino](https://testdino.com).

## Run locally

Start an Android emulator, install the app, then:

```sh
export TESTDINO_TOKEN=<your TestDino API key>
npx @testdino/maestro test .maestro --retries 2
```

CI runs the same command on two emulator versions (`.github/workflows/maestro.yml`).

## Flows

| Flow | What it checks | Tag |
|---|---|---|
| `about-version.yaml` | About shows the app version | menu |
| `add-two-products.yaml` | Cart holds two different products | cart |
| `cart-quantity.yaml` | Cart total updates with quantity | cart |
| `checkout.yaml` | Checkout a backpack | checkout |
| `debug-crash.yaml` | Debug menu stays open | menu |
| `empty-cart.yaml` | Empty cart sends you back to shopping | cart |
| `locked-user.yaml` | Locked-out user cannot log in | login |
| `login-required.yaml` | Login asks for a username | login |
| `logout.yaml` | Log out after logging in | login |
| `open-catalog.yaml` | Fresh install opens the catalog | smoke |
| `product-rating.yaml` | Rate a product | catalog |
| `remove-from-cart.yaml` | Remove the only item from the cart | cart |
| `reset-app-state.yaml` | Reset app state clears the cart | menu |
| `shipping-required.yaml` | Shipping form asks for a full name | checkout |
| `sort-name-z-a.yaml` | Sort by name, Z to A | catalog |
| `sort-price-high-low.yaml` | Sort by price, high to low | catalog |
| `sort-price-low-high.yaml` | Sort by price, low to high | catalog |
| `webview-invalid-url.yaml` | WebView rejects a non-HTTPS address | menu |

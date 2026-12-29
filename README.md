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

| Flow | What it checks |
|---|---|
| `checkout.yaml` | Product → cart → login → shipping → payment screen |
| `cart-quantity.yaml` | Cart total for two items |
| `locked-user.yaml` | Locked-out user sees the error |
| `open-catalog.yaml` | Fresh install opens the catalog |
| `debug-crash.yaml` | Menu after tapping "Crash app (debug)" |

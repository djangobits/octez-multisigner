# octez-multisigner

A single-page web interface for signing Tezos multisig payloads with a Beacon-compatible wallet.

**Open it here:** https://djangobits.github.io/octez-multisigner/

## Usage

1. Choose the network (mainnet or ghostnet) and connect your wallet.
2. Paste the hex payload, with or without `0x`. The signing type is detected from the prefix (`05` Micheline, `03` operation) or can be set manually.
3. Click **Request signature** and confirm in your wallet.
4. Copy the signature, or a JSON with the address, public key, signing type, payload and signature.

You can also pre-fill the payload with a link: `https://djangobits.github.io/octez-multisigner/#payload=<hex>`

## Good to know

- This is only a signing interface. It does not create, check or submit payloads. Verify what you are signing with whoever created the payload.
- The last payload is saved in your browser's local storage. Use **Clear** to empty it.
- The [Beacon SDK](https://github.com/airgap-it/beacon-sdk) is loaded from the jsDelivr CDN.

## Run locally

There is no build step. Serve the folder and open http://localhost:8000:

```sh
python3 -m http.server 8000
```

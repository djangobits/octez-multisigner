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

## Verify the published page

The published page should be byte-for-byte identical to `index.html` in this repository. To check it on macOS or Linux:

```sh
git clone https://github.com/djangobits/octez-multisigner.git
cd octez-multisigner
curl -fsSL https://djangobits.github.io/octez-multisigner/ -o live.html
cmp live.html index.html && echo "identical"
```

If it prints `identical`, the files match. Otherwise `cmp` reports the first difference.

To compare fingerprints instead, for example with someone else, run this. Both lines must show the same hash:

```sh
shasum -a 256 live.html index.html
```

Things to keep in mind:

- Download the page with `curl` as shown. A browser's "Save page as" can alter the file, so the comparison may fail even when nothing is wrong.
- Right after an update, GitHub Pages can serve the previous version for a few minutes.
- This proves that the page matches the repository, not that the code is safe. Read `index.html` to judge that.
- It does not cover the Beacon SDK, which the page loads separately from the jsDelivr CDN.
- To avoid relying on the published page, use your checked copy and follow the steps below.

## Run locally

There is no build step. Serve the folder and open http://localhost:8000:

```sh
python3 -m http.server 8000
```

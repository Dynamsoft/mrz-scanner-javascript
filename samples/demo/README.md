# MRZ Scanner — Online Demo

A self-contained plain TypeScript + HTML + CSS sample of the [Dynamsoft MRZ Scanner SDK](https://www.dynamsoft.com/use-cases/mrz-scanner/), deployed at <https://demo.dynamsoft.com/mrz-scanner/>. The demo has three phases — a landing screen, the MRZ Scanner, and a result view. This is intended as the public demo for the SDK, a ready-to-fork template for integrators who want a similar end-to-end flow, and an end-to-end development guide for MRZ JS integration.

## Overview

1. **Landing**: on narrow viewports, a "Continue" button that starts the camera scan. On wide viewports, "Scan from camera" / "Scan from image file" buttons, and a QR code that opens the demo on a phone, which usually has the better camera.
2. **Scanner**: launch the MRZ Scanner. The demo sets the license, the engine resource paths, and the returned images. All other configurations are left as default.
3. **Result**: Summary card with name / portrait, Processed/Original image tabs, Personal Info + Document Info field tables, the raw MRZ text, and Re-scan / Return-home actions.

## File layout

```
samples/demo/
├── index.html               # markup for all three phases
├── css/
│   ├── index.css            # shared stylesheet — palette in :root tokens
│   ├── landing.css          # landing page, for mobile and desktop
│   └── result.css           # result view, matches default style of MRZ Scanner
├── tsconfig.json            # IDE/LSP project config (Vite handles build)
├── vite.config.ts           # demo-build config: bundles src/ + mirrors DCV into public/
├── assets/                  # static assets (logos, QR code, landing photo)
└── src/                     # TypeScript source
    ├── dom.ts               # $<T>(id) helper, CaptureConfig type
    ├── view.ts              # body[data-view] state, info menu
    ├── scanner.ts           # MRZScanner instance + camera/file/rescan entry points
    ├── results.ts           # displayResults(result, config)
    └── index.ts             # entry — wires DOM events to the exports above
```

The build output lands in `samples/demo/dist/` (gitignored).

## Running locally

Install [Node.js](https://nodejs.org/) 24, the version that the `dynamsoft-mrz-scanner` package requires. Then replace `YOUR_LICENSE_KEY_HERE` in `src/scanner.ts` with your license key.

From the `samples/demo` directory:

```shell
npm install
npm run dev
```

Open the link in your browser as shown by Vite in the shell output (default `https://localhost:5173/`). Accept the self-signed cert.

This serves your source files directly, and Vite updates the page in the browser when you save a change. See below for running bundled files locally that you would deploy in production.

## Preview build

Once satisfied with the application, you can serve the production build files (from `dist/`) by running

```shell
npm run build
npm run preview
```

and opening the link to the Vite server (default `https://localhost:4173/`). Because `npm run build` is responsible for the build, `npm run preview` does not offer live reloads like `npm run dev`.

## Distributables

`vite build` reads `samples/demo/index.html`, bundles `src/*.ts` into `assets/index-<hash>.js` with all SDK imports resolved, and emits a self-contained `samples/demo/dist/` whose top level mirrors `public/`, which you can then deploy:

```
samples/demo/dist/
├── index.html
├── assets/                               # bundled demo + SDK ESM, images
│   ├── index-<hash>.js
│   ├── index-<hash>.css
│   └── <image>-<hash>.{svg,png,jpg}
├── dynamsoft-capture-vision-bundle/      # WASM, parser data
└── dynamsoft-capture-vision-data/        # OCR data files
```

`vite.config.ts` sets `base: "./"` so all paths in `dist/index.html` are relative — the same output works under any deploy base URL.

## How the SDK is loaded

The TypeScript imports the SDK as an ES module:

```ts
import { MRZScanner, EnumDocumentSide } from "dynamsoft-mrz-scanner";
```

DCV is self-hosted rather than fetched from jsDelivr (the SDK's default). `vite.config.ts` copies the `dynamsoft-capture-vision-bundle` and `dynamsoft-capture-vision-data` packages from `node_modules` into `public/`, and `src/scanner.ts` passes `engineResourcePaths` to the `MRZScanner` constructor pointing at those copies under `import.meta.env.BASE_URL`. Vite copies `public/` into `dist/` on build, so the deployed demo serves DCV from its own origin.

## SDK API reference

- [User guide](https://www.dynamsoft.com/mrz-scanner/docs/web/guides/mrz-scanner.html)
- [Customization guide](https://www.dynamsoft.com/mrz-scanner/docs/web/guides/mrz-scanner-customization.html)
- [`MRZScanner`](https://www.dynamsoft.com/mrz-scanner/docs/web/api/mrz-scanner.html#mrzscanner) /
  [`MRZScannerConfig`](https://www.dynamsoft.com/mrz-scanner/docs/web/api/mrz-scanner.html#mrzscannerconfig) /
  [`MRZResult`](https://www.dynamsoft.com/mrz-scanner/docs/web/api/mrz-scanner.html#mrzresult)

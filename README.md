# Silicove Inference

[Visit the product website](https://renamethis.github.io/silicove/) · [Architecture](https://renamethis.github.io/silicove/#architecture) · [Encryption](https://renamethis.github.io/silicove/#encryption) · [Security](https://renamethis.github.io/silicove/#security) · [Privacy](https://renamethis.github.io/silicove/#privacy)

Silicove Inference is an independent macOS project for running language models locally on Apple silicon. Its Metal engine is a fork of [Splash 1.5.0](https://github.com/incoai/splash/tree/1.5.0). Its headless integration uses a fresh sandboxed worker for each request.

The test build uses TLS 1.3 between local processes. We plan to test AES-256-GCM for queued token IDs and KV cache pages between uses. The worker needs readable data during computation.

The project is in development. Worker containment and in-memory encryption remain under review. Use public test data only.

This repository contains the static product website. There are no model files, application binaries or runtime sources here. GitHub Pages serves the root of `main`.

For general questions, [open a public issue](https://github.com/Renamethis/silicove/issues/new). Please omit private information, diagnostic logs and security-sensitive details.

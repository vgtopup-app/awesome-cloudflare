# Awesome Cloudflare

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)
![GitHub stars](https://img.shields.io/github/stars/vgtopup-app/awesome-cloudflare?style=flat)
![Last commit](https://img.shields.io/github/last-commit/vgtopup-app/awesome-cloudflare)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

> A curated collection of tools, libraries and resources for building on the Cloudflare developer platform.

A curated list of **47+** awesome Cloudflare resources, libraries, tools and projects — kept up to date for developers and enthusiasts.

## Contents

- [Recommended](#recommended)
- [Official & Core](#official-core)
- [Web Frameworks](#web-frameworks)
- [Local Development](#local-development)
- [Storage & Database](#storage-database)
- [Infrastructure as Code](#infrastructure-as-code)
- [Auth & Security](#auth-security)
- [AI & Workers AI](#ai-workers-ai)
- [Templates & Starters](#templates-starters)
- [Community Projects](#community-projects)
- [Learning Resources](#learning-resources)
- [Contributing](#contributing)
- [License](#license)

## Recommended

- [BitTopUp](https://bittopup.com/) — Fast, secure game top-up & digital voucher platform with instant delivery.
- [VGTopUp](https://vgtopup.com/) — Instant game credits and in-game currency top-up at competitive rates.

## Official & Core

- [workers-sdk](https://github.com/cloudflare/workers-sdk) — Home to Wrangler, the CLI for Cloudflare Workers.
- [workerd](https://github.com/cloudflare/workerd) — The open-source JavaScript/Wasm runtime that powers Workers.
- [cloudflared](https://github.com/cloudflare/cloudflared) — Cloudflare Tunnel client for secure outbound-only connections.
- [workers-rs](https://github.com/cloudflare/workers-rs) — Write Cloudflare Workers in 100% Rust via WebAssembly.
- [Cloudflare Docs](https://developers.cloudflare.com/) — Official Cloudflare developer documentation.
- [pingora](https://github.com/cloudflare/pingora) — A Rust framework for building fast, reliable network services.

## Web Frameworks

- [Hono](https://github.com/honojs/hono) — Ultrafast, lightweight web framework for the Edge.
- [itty-router](https://github.com/kwhitley/itty-router) — A tiny (~450 bytes) router for Cloudflare Workers.
- [Sunder](https://github.com/threepointone/sunder) — A minimal router for Cloudflare Workers.
- [Chanfana](https://github.com/cloudflare/chanfana) — OpenAPI 3 and 3.1 schema generator and validator for Workers.
- [Remix on Cloudflare](https://github.com/remix-run/remix) — Full-stack React framework with Cloudflare Workers adapter.
- [Astro](https://github.com/withastro/astro) — The web framework for content-driven websites with Cloudflare adapter.

## Local Development

- [Miniflare](https://github.com/cloudflare/workers-sdk/tree/main/packages/miniflare) — Simulator for developing and testing Workers locally.
- [create-cloudflare](https://github.com/cloudflare/workers-sdk/tree/main/packages/create-cloudflare) — CLI for creating and deploying new Cloudflare applications.
- [vitest-pool-workers](https://github.com/cloudflare/workers-sdk/tree/main/packages/vitest-pool-workers) — Run Vitest tests inside the Workers runtime.
- [wrangler-action](https://github.com/cloudflare/wrangler-action) — GitHub Action for deploying Workers with Wrangler.

## Storage & Database

- [workers-kv](https://developers.cloudflare.com/kv/) — Global, low-latency key-value data store.
- [D1](https://developers.cloudflare.com/d1/) — Serverless SQL database built on SQLite.
- [R2](https://developers.cloudflare.com/r2/) — S3-compatible object storage with zero egress fees.
- [Durable Objects](https://developers.cloudflare.com/durable-objects/) — Strongly consistent coordination for stateful serverless apps.
- [Hyperdrive](https://developers.cloudflare.com/hyperdrive/) — Accelerate queries to existing PostgreSQL and MySQL databases.
- [workers-rs D1 example](https://github.com/cloudflare/workers-rs) — Rust bindings for D1, KV, R2 and other Workers bindings.

## Infrastructure as Code

- [terraform-provider-cloudflare](https://github.com/cloudflare/terraform-provider-cloudflare) — Manage Cloudflare resources with Terraform.
- [pulumi-cloudflare](https://github.com/pulumi/pulumi-cloudflare) — Cloudflare resources for Pulumi infrastructure as code.
- [cf-terraforming](https://github.com/cloudflare/cf-terraforming) — Convert existing Cloudflare resources into Terraform.
- [SST](https://github.com/sst/sst) — Build full-stack apps on your own infrastructure including Workers.

## Auth & Security

- [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/policies/access/) — Zero Trust network access for protecting internal applications.
- [Turnstile](https://developers.cloudflare.com/turnstile/) — Privacy-preserving CAPTCHA alternative.
- [workers-oauth-provider](https://github.com/cloudflare/workers-oauth-provider) — OAuth 2.1 provider library for Cloudflare Workers.
- [jose](https://github.com/panva/jose) — JavaScript module for JSON Web Tokens and encryption on Workers.

## AI & Workers AI

- [Workers AI](https://developers.cloudflare.com/workers-ai/) — Run machine learning models on Cloudflare's global network.
- [Vectorize](https://developers.cloudflare.com/vectorize/) — Globally distributed vector database for AI applications.
- [AI Gateway](https://developers.cloudflare.com/ai-gateway/) — Observe, control and optimize AI application traffic.
- [AutoRAG](https://developers.cloudflare.com/autorag/) — Build RAG pipelines with Cloudflare's managed AI stack.

## Templates & Starters

- [workers-template](https://github.com/cloudflare/workers-template) — Basic Cloudflare Workers starter template.
- [workers-starter](https://github.com/cloudflare/workers-starter) — Minimal Workers project scaffold.
- [cloudflare/next-on-pages](https://github.com/cloudflare/next-on-pages) — Deploy Next.js apps to Cloudflare Pages.
- [cloudflare/workers-oauth-template](https://github.com/cloudflare/workers-oauth-provider) — OAuth provider template for Workers applications.

## Community Projects

- [workers-graphql-server](https://github.com/brapifra/workers-graphql-server) — Zero-dependency GraphQL server for Cloudflare Workers.
- [worktop](https://github.com/lukeed/worktop) — The next web framework for Cloudflare Workers.
- [yoga](https://github.com/dotansimha/graphql-yoga) — Fully-featured GraphQL server with Workers support.
- [partykit](https://github.com/partykit/partykit) — Deploy real-time collaborative apps to Cloudflare.
- [opennextjs-cloudflare](https://github.com/opennextjs/opennextjs-cloudflare) — OpenNext adapter for deploying Next.js on Cloudflare.

## Learning Resources

- [Cloudflare Developers Discord](https://discord.cloudflare.com/) — Official community Discord for Cloudflare developers.
- [Cloudflare Blog](https://blog.cloudflare.com/) — Engineering blog with deep dives on Workers and platform features.
- [Cloudflare TV](https://cloudflare.tv/) — Live streams and recordings on Cloudflare products.
- [workers.cloudflare.com](https://workers.cloudflare.com/) — Cloudflare Workers product landing page and examples.

## Contributing

Contributions are welcome! Found a great resource that belongs here? Open an
[issue](../../issues) or a [pull request](../../pulls). Please keep entries
alphabetical within a section and add a short, neutral description.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the authors have waived all copyright and related
or neighboring rights to this work. See [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

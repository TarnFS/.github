<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="TarnFS: your own drive. One storage engine, every protocol." width="640">
  </picture>
</p>

<p align="center">
  <a href="https://www.gnu.org/licenses/agpl-3.0.html"><img src="https://img.shields.io/badge/license-AGPL--3.0-0E7C86" alt="License: AGPL-3.0"></a>
  <img src="https://img.shields.io/badge/status-pre--release-0B2F45" alt="Status: pre-release">
  <img src="https://img.shields.io/badge/built_with-Rust-0E7C86" alt="Built with Rust">
</p>

**TarnFS is an open-source, self-hosted drive.** It is a Rust file system with its own content-addressed storage engine. You reach it over REST, S3, WebDAV and MCP, from a web app, a CLI and a native Mac client. One binary runs on a Raspberry Pi, and the same code scales out to Postgres and S3 without a rewrite.

## Why TarnFS

- **Its own storage engine.** Files are split into content-defined chunks, hashed with BLAKE3, deduplicated and compressed with zstd. Corruption is detected on read, and a scrub checks everything at rest.
- **Every protocol, one write path.** REST, S3, WebDAV, MCP and the Mac app all go through the same core and the same permission checks.
- **Small to start, room to grow.** Start with SQLite on a local disk. Move to Postgres, an S3 backend or separate workers when you need to.
- **Nothing gets lost.** Every file has versions and a trash.
- **AI agents with guardrails.** Agents work on your files through scoped, auditable permissions, with any provider.
- **Heavy parts stay optional.** ML search, OCR, video and full-text indexing are separate workers, off by default.

## License

TarnFS is free software under the [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html).

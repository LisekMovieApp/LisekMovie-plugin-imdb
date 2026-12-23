# LisekMovie-plugin-imdb

IMDb metadata provider extension for [LisekMovie](https://github.com/LisekMovieApp/LisekMovie-app), the self-hosted video-on-demand server.

| | |
|---|---|
| Provider key | `imdb` |
| Covers | Movies, series |
| Status | Experimental: unofficial source, not going to be extended |
| API key | None |
| Fix match ids | `tt0133093`, `imdb:tt0133093`, `https://www.imdb.com/title/tt0133093/` |

## What it does

IMDb's title suggestion endpoint: title search, lookup by IMDb id, year, kind and poster. No plot, genres, ratings, seasons or episodes: use OMDb or TMDB for those.

Extra data for later (`item_external_metadata`): none.

What every plugin can and cannot do: [docs/WTYCZKI_STAN.md](docs/WTYCZKI_STAN.md) (Polish).

## Terms of the source

The endpoint is not an official API and IMDb's conditions of use forbid automated reading without consent. The plugin is off by default; turning it on is the administrator's decision.

## How it plugs in

The crate implements `lisek_plugin_api::MetadataProvider` and is compiled into `lisek-server` as a Cargo path dependency; there is no runtime plugin loading. Clone it **next to** `LisekMovie-app`:

```
LisekMovie/
  LisekMovie-app/
  LisekMovie-plugin-imdb/
  ...
```

The server lists the provider under **Admin → Plugins**. Turn it on, add the key if it needs one, test the connection, and set its priority, globally or per library. A plugin that is off makes no requests.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo deny check licenses sources bans
```

Tests run against a local mock server; nothing calls the real service.

## License

[MIT](LICENSE), like LisekMovie itself.

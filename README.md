<p align="center">
  <a href="https://github.com/wheelofheaven/curator#readme">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
      <img alt="Curator: scanned books in, library data out" src=".github/assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

Curator turns a scanned book into the JSON format of [data-library](https://github.com/wheelofheaven/data-library). It is a Phoenix application with a web interface and a command for each stage.

## Stages

| Stage | Command | Result |
|---|---|---|
| OCR | `mix curator.ocr` | `{slug}/ocr.md` |
| Normalize | `mix curator.normalize` | `{slug}/book.json` |
| Translate | `mix curator.translate` | `{slug}/book_translated.json` |
| Export | `mix curator.export` | files in `data-library` |

`mix curator.run` runs the whole pipeline. It skips stages whose results already exist. Language model refinement and translation are optional and off by default.

## Setup

Install [mise](https://mise.jdx.dev/), then:

```sh
mise run setup   # dependencies and compile
mise run serve   # http://localhost:4000
mise run test
```

Curator expects `data-library` and `data-sources` next to this folder. Set `DATA_LIBRARY_PATH` and `DATA_SOURCES_PATH` to change that. OCR and the language model steps need `ZAI_API_KEY` or `ANTHROPIC_API_KEY` in `.env`.

## License

CC0-1.0. The files in `assets/vendor/` keep their own licences. See [LICENSE](LICENSE).

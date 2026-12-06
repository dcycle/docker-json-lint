[![GitHub Actions](https://github.com/dcycle/docker-json-lint/actions/workflows/config.yml/badge.svg)](../../actions/workflows/config.yml)

Lint JSON with [JsonLint](https://github.com/zaach/jsonlint).

For example:

    docker run --rm -v $(pwd)/example:/app/code dcycle/json-lint:2 \
        ./code/json.json

See [this project on the Docker Hub](https://hub.docker.com/r/dcycle/json-lint/).

This is a random string to trigger rebuilding: D3719779-9F3C-4850-AE35-FC67E39B4C5B

# FLOSS/fund Website

This repository contains the source code for [floss.fund](https://floss.fund).

## Local development

Clone the repository and run the commands below from its root.

```sh
git clone https://github.com/floss-fund/website.git
cd website
```

Use [Zola 0.23.6](https://github.com/getzola/zola/releases/tag/v0.23.6) to match the GitHub Pages workflow.
Run `zola serve` and open http://127.0.0.1:1111.
Run `zola build` to generate the site in `public/`.

## Using Docker

This command starts a preview at http://localhost:8080 with live reload.

```sh
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/app" --workdir /app \
    -p 127.0.0.1:8080:8080 ghcr.io/getzola/zola:v0.23.6 \
    serve --interface 0.0.0.0 --port 8080 --base-url localhost
```

This command builds the site in `public/`.

```sh
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/app" --workdir /app \
    ghcr.io/getzola/zola:v0.23.6 build
```

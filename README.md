# *Static Site - Hugo*

# Description

> A sample static website built with [Hugo](https://gohugo.io/) and the [Hextra](https://github.com/imfing/hextra) theme, used to test and validate continuous integration pipelines.

## Requirements

- [Hugo extended](https://gohugo.io/installation/) >= 0.146.0
- [Go](https://go.dev/dl/) (the theme is loaded as a Hugo module)

## Usage

```bash
# download the theme module
hugo mod tidy

# start the local development server (http://localhost:1313)
hugo server -D

# build the site into ./public
hugo --gc --minify
```

## Structure

| Path          | Description                                   |
|---------------|-----------------------------------------------|
| `hugo.toml`   | Site configuration                            |
| `go.mod`      | Hugo module definition (Hextra theme import)  |
| `content/`    | Markdown content (home, docs, about)          |
| `archetypes/` | Templates for `hugo new content`              |

## License

Released under the [MIT License](./LICENSE).

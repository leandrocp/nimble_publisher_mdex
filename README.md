# NimblePublisherMDEx

[![Hex.pm](https://img.shields.io/hexpm/v/nimble_publisher_mdex)](https://hex.pm/packages/nimble_publisher_mdex)
[![Hexdocs](https://img.shields.io/badge/hexdocs-latest-blue.svg)](https://hexdocs.pm/nimble_publisher_mdex)

<!-- MDOC -->

[NimblePublisher](https://hex.pm/packages/nimble_publisher) adapter for [MDEx](https://hex.pm/packages/mdex) and [Lumis](https://hex.pm/packages/lumis), with support for both static Markdown rendering and Phoenix LiveView rendering.

- Syntax highlighting with [Lumis](https://mdex.hexdocs.pm/lumis.html), [Syntect](https://mdex.hexdocs.pm/syntect.html) or [Makeup](https://mdex.hexdocs.pm/makeup.html)
- Lumis is the default, with 110+ [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) languages and 120+ color themes from the Neovim ecosystem
- Automatic light/dark mode
- Static Markdown to HTML rendering
- [Phoenix HEEx](https://hexdocs.pm/mdex/phoenix_live_view_heex.html) support when `:phoenix_live_view` is installed
- [Code block decorators](https://hexdocs.pm/mdex/code_block_decorators-1.html)
- GitHub Flavored Markdown via [MDExGFM](https://hex.pm/packages/mdex_gfm)
- Extensible with [more plugins](https://hex.pm/packages?search=mdex_&sort=recent_downloads) — Mermaid diagrams, KaTeX math, Video, and more.

## Getting Started

Pick the path that fits your situation:

- **[New project](#new-project)** — start from scratch with Phoenix + blog
- **[Add a blog to an existing Phoenix project](#add-a-blog-to-an-existing-phoenix-project)** — scaffold a blog into your app
- **[Switch from Earmark to MDEx](#switch-from-earmark-to-mdex)** — already using NimblePublisher

### New project

Install the [Igniter](https://hex.pm/packages/igniter) archive if you haven't already:

```sh
mix archive.install hex igniter_new
```

Create a new Phoenix project with a blog already set up:

```sh
mix igniter.new my_blog --install nimble_publisher_mdex --with phx.new --with-args="--no-ecto"
```

This will generate a Phoenix app, add the dependency, and scaffold a blog module, sample post, and LiveView.

### Add a blog to an existing Phoenix project

Run the installer to scaffold everything:

```sh
mix igniter.install nimble_publisher_mdex
```

This will add the dependency, enable Lumis, and generate a blog module, sample post, and LiveView. Then add the color-scheme meta tag to your root layout:

```html
<meta name="color-scheme" content="light dark">
```

### Switch from Earmark to MDEx

Add the dependency:

```elixir
def deps do
  [
    {:nimble_publisher_mdex, "~> 0.1"}
  ]
end
```

Set the converter in your blog module:

```elixir
use NimblePublisher,
  build: __MODULE__,
  from: "priv/posts/**/*.md",
  as: :posts,
  html_converter: NimblePublisherMDEx
```

Remove the `:highlighters` option, and any `makeup_*` dependencies unless you choose Makeup. Then set up a [syntax highlighter](#syntax-highlighting).

Add the color-scheme meta tag to your root layout:

```html
<meta name="color-scheme" content="light dark">
```

### Syntax highlighting

MDEx supports three syntax highlighters. NimblePublisherMDEx uses Lumis unless you choose another one.

#### Lumis

The installer enables [Lumis](https://mdex.hexdocs.pm/lumis.html) for you. If you did not use it, add this to `config/config.exs`:

```elixir
config :mdex_native, syntax_highlighter: :lumis
```

NimblePublisherMDEx does not bundle language parsers or install them through its installer. With Lumis 0.9+, add the `lumis_wasm_*` packages for the languages used in your code blocks to your application's dependencies. For example, to highlight Elixir:

```elixir
def deps do
  [
    {:nimble_publisher_mdex, "~> 0.1"},
    {:lumis_wasm_elixir, "~> 0.26.0"}
  ]
end
```

Run `mix deps.get` after adding parsers. Languages without an installed parser render as plain text inside the themed code block; Lumis does not download missing parsers at runtime. Markdown rendering works without any parsers.

See the [Lumis Elixir guide](https://docs.lumis.sh/usage/elixir) for setup and the [language catalog](https://docs.lumis.sh/reference/languages) for parser packages and bundles. Some languages inject others, such as comments inside Elixir or CSS and JavaScript inside HTML; install those parsers too if you want them highlighted.

#### Syntect

[Syntect](https://mdex.hexdocs.pm/syntect.html) includes its languages and themes:

```elixir
config :mdex_native, syntax_highlighter: :syntect

config :nimble_publisher_mdex,
  mdex_opts: [
    syntax_highlight: [engine: :syntect, opts: [theme: "Catppuccin Macchiato"]]
  ]
```

#### Makeup

[Makeup](https://mdex.hexdocs.pm/makeup.html) needs MDEx 0.16 or later and a lexer for each language, such as `{:makeup_elixir, "~> 1.0"}`. It does not need the `:mdex_native` config:

```elixir
config :nimble_publisher_mdex,
  mdex_opts: [syntax_highlight: [engine: :makeup]]
```

It writes CSS classes and no colors, so add a [stylesheet](https://mdex.hexdocs.pm/makeup.html#stylesheet) to your page.

## Configuration

Pass `:mdex_opts` to customize [MDEx Options](https://hexdocs.pm/mdex/MDEx.Document.html#t:options/0)

Built-in defaults include:

```elixir
[
  plugins: [MDExGFM],
  extension: [phoenix_heex: true],
  render: [
    unsafe: true,
    github_pre_lang: true,
    full_info_string: true
  ],
  syntax_highlight: [
    engine: :lumis,
    opts: [
      formatter:
        {:html_multi_themes,
         themes: [light: "github_light", dark: "github_dark"], default_theme: "light-dark()"}
    ]
  ]
]
```

Static Markdown rendering works out of the box. If you also want MDEx to render Phoenix HEEx through LiveView, install the optional `:phoenix_live_view` dependency.

You can change the default options in the app config:

```elixir
# config/config.exs
config :nimble_publisher_mdex,
  mdex_opts: [
    syntax_highlight: [
      engine: :lumis,
      opts: [formatter: {:html_inline, theme: "dracula"}]
    ]
  ]
```

Or pass options directly through NimblePublisher:

```elixir
use NimblePublisher,
  build: __MODULE__,
  from: "priv/posts/**/*.md",
  as: :posts,
  html_converter: NimblePublisherMDEx,
  mdex_opts: [syntax_highlight: nil]
```

### Themes

Browse all available themes in the [Lumis theme catalog](https://docs.lumis.sh/reference/themes). Some popular choices:

| Theme | Style |
| ------- | ------- |
| `github_light` / `github_dark` | GitHub (default) |
| `catppuccin_latte` / `catppuccin_mocha` | Catppuccin |
| `tokyonight_day` / `tokyonight_storm` | Tokyo Night |
| `onedark` | One Dark |
| `dracula` | Dracula |

<!-- MDOC -->

## License

MIT License. See [LICENSE](LICENSE) for details.

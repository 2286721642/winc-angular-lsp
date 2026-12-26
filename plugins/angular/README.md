# Angular Language Service (Winc plugin `2286721642.angular`)

[中文](README.zh-CN.md)

Connects the official Angular language server (`@angular/language-server`) to
Angular templates (`*.component.html`) in Winc.

## Features

- Starts the project's own `@angular/language-server` for the `angular` language
  (files ending in `.component.html`): diagnostics, completion, hover, go to
  definition, template type checking and rename.
- Plain `.html` files are not affected; the server is only started for Angular
  templates.

## Requirements

- Winc `>= 0.3.1030` (the version that added the `angular` language for
  `*.component.html`)
- Node.js on `PATH` on the machine that runs the project
- `@angular/language-server` installed in the project:

  ```sh
  npm install -D @angular/language-server
  ```

  or the equivalent with pnpm, yarn or bun.

## Installation

1. In Winc, open **Settings › Plugins › Add plugin** and choose **Git URL** or
   the `plugins/angular` folder of this repository.
2. Enable the plugin and approve the `node` process permission when prompted.
3. Open a `.component.html` file.

## Notes

- A command configured in `config.json` takes precedence over the plugin. If
  `lsp.commands.angular` (or `remote.hosts.<host>.lspCommands.angular`) is set,
  remove it to let the plugin start the server.
- Winc starts the server with the project root as working directory:
  `node node_modules/@angular/language-server/bin/ngserver --stdio --tsProbeLocations node_modules --ngProbeLocations node_modules`.
- On a remote host, `node` and the project's `node_modules` must exist on that
  host; the plugin runs the command there.
- Angular's inlay hints (such as `: string | undefined`) can clutter templates.
  To hide them, add this to `config.json`:

  ```json
  {
    "lsp": {
      "servers": {
        "node": {
          "settings": {
            "editor": { "inlayHints": { "enabled": false } }
          }
        }
      }
    }
  }
  ```

  `lsp.servers` is keyed by the program name (`node`), because the plugin
  starts the server through `node`.

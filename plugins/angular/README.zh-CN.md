# Angular 语言服务（Winc 插件 `2286721642.winc-angular-lsp`）

[English](README.md)

把官方 Angular 语言服务器（`@angular/language-server`）接到 Winc 里的 Angular
模板（`*.component.html`）上。

## 功能

- 为 `angular` 语言（`.component.html` 文件）启动项目自己的 `@angular/language-server`：
  诊断、补全、悬停、转到定义、模板类型检查、重命名。
- 普通 `.html` 文件不受影响，只对 Angular 模板启动服务器。

## 要求

- Winc `>= 0.3.1030`（把 `*.component.html` 识别为 `angular` 语言的版本）
- 运行项目的主机上有 Node.js，`node` 在 `PATH` 中
- 项目里装有 `@angular/language-server`：

  ```sh
  npm install -D @angular/language-server
  ```

  或用 pnpm、yarn、bun 安装。

## 安装

1. 在 Winc 中打开 **设置 › 插件 › 添加插件**，选择 **Git 地址** 或本仓库的
   `plugins/angular` 目录。
2. 启用插件，按提示批准进程权限。
3. 打开任意 `.component.html` 文件。

## 说明

- `config.json` 里配置的命令优先于插件。如果已经写了 `lsp.commands.angular`
  （或 `remote.hosts.<主机>.lspCommands.angular`），删掉它，插件才会接管。
- Winc 以项目根为工作目录启动服务器：`ngserver --stdio --tsProbeLocations node_modules --ngProbeLocations node_modules`，
  `ngserver` 先在 `node_modules/.bin` 里找，找不到再查 `PATH`。
- 项目在远端时，`node` 和项目的 `node_modules` 必须在远端主机上，插件就在远端运行命令。
- 项目里没有安装 `@angular/language-server` 时，Winc 会提示「未找到「ngserver」」，
  正文是安装指引（`npm i -D @angular/language-server`）。
- 在 macOS、Linux 上，提示里还有一个「安装」按钮：它在项目根目录执行插件命令，
  按锁文件自动选择包管理器（`pnpm-lock.yaml` → pnpm，`yarn.lock` → yarn，
  `bun.lockb` 或 `bun.lock` → bun，否则 npm）。
- Windows 上只显示文字提示，没有该按钮。
- 因为安装命令用 shell 按锁文件分支，插件的进程权限是 `process`（允许启动任意程序），
  而不是只允许 `ngserver`。
- Angular 的内联提示（例如 `: string | undefined`）会让模板显得拥挤，可以在 `config.json` 里关掉：

  ```json
  {
    "lsp": {
      "servers": {
        "ngserver": {
          "settings": {
            "editor": { "inlayHints": { "enabled": false } }
          }
        }
      }
    }
  }
  ```

  `lsp.servers` 按程序名索引（这里是 `ngserver`）。

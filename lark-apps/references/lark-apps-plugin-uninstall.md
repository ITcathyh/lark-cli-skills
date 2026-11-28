# apps +plugin-uninstall

> **本地命令**：读当前目录的 `package.json`，在项目根目录下运行（和 npm 一样）。**不接受 `--app-id`**——它不是远端 API 命令。

卸载插件包。运行时命令事实以 `lark-cli apps +plugin-uninstall --help` 为准。

## 何时用

卸载插件包。该插件的实例需在卸载前删除。

## 输出契约

- 删除 `node_modules/{key}` + 移除 `actionPlugins` 条目。

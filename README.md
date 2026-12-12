# 文本片段 · Asky

在启动器中搜索、预览、复制或粘贴文本片段，支持可选的全局关键词自动展开。

在支持系统插件（API v3）的 [Asky](https://github.com/Niall-Young/Asky) 中打开「设置 → 功能与扩展 → 插件管理」，找到「文本片段」，安装并启用。也可以通过 GitHub 链接安装。

```text
https://github.com/Niall-Young/asky-plugin-snippets
```

用 `sn 空格` 浏览片段。格式表定义时间占位符，支持 `{date}`、`{time}`、`{datetime}` 或显式格式 `{date:yyyy/MM/dd}`。另支持 `{clipboard}`、`{cursor}` 和 `{snippet:名称或关键词}`。resultLimit 限定普通搜索返回的片段数。自动展开需要辅助功能权限。

Asky 读取 `rules.json` 并提供原生设置和执行环境。插件无需 Node.js 或编译器。更新和回退沿用插件管理器，卸载保留本机用户配置。

## 开发

修改规则后同步更新 `asky-plugin.json` 中的版本。发布包根目录应包含这两个 JSON 文件。宿主会校验官方来源、插件 ID 和规则内容。

MIT License

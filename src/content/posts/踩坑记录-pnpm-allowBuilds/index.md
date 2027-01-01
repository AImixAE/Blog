---
title: "踩坑记录: pnpm 的 allowBuilds 占位符"
published: 2027-01-01
description: "Cloudflare Workers 部署翻车：ERR_PNPM_IGNORED_BUILDS"
image: ""
tags: ["pnpm", "Cloudflare", "Astro"]
category: "踩坑记录"
draft: false
lang: "zh-CN"
slug: cai-keng-ji-lu-pnpm-allowbuilds
---

# 今天份的部署翻车~

兴冲冲地把博客推上 Cloudflare Workers，结果构建直接红了一片 QAQ

先贴日志（节选）：

```text
Detected the following tools from environment: pnpm@12.31.0, nodejs@24.22.1
Installing project dependencies: pnpm install --frozen-lockfile
...
Error: ERR_PNPM_IGNORED_BUILDS

  × installing dependencies
  ╰─▶ Ignored build scripts: swup@4.8.2, workerd@1.20260722.1, workerd@1.20260801.1
  help: Run "pnpm approve-builds" to pick which dependencies should be allowed to run scripts.
Failed: error occurred while installing tools or dependencies
```

嗯？本地装得好好的，怎么到了云端就说有构建脚本被忽略了...

## 排查

打开仓库里的 `pnpm-workspace.yaml` 看了一眼：

```yaml
allowBuilds:
  esbuild: true
  sharp: true
  swup: set this to true or false
  workerd: set this to true or false

packages: []
```

好家伙，`swup` 和 `workerd` 后面还写着 `set this to true or false`！

应该是之前跑过 `pnpm approve-builds`，它把待确认的包写成占位符，等咱自己把值改成 `true` / `false`。
结果这些占位符一直没改，pnpm 12 就当成「没批准」，直接抛 `ERR_PNPM_IGNORED_BUILDS` 罢工了，本地没触发只是运气好而已...

> [!NOTE] 小知识
> `allowBuilds` 里每个包的值必须是布尔值哦，写别的文本是不算数的~

## 解决

把占位符改成布尔值就好啦：

```yaml
allowBuilds:
  esbuild: true
  sharp: true
  swup: true
  workerd: true

packages: []
```

`workerd` 的 postinstall 需要准备二进制，肯定要 `true`；`swup` 其实没脚本，写成 `true` 也无害。

## 后续小插曲

部署好之后本地跑命令又冒出来一个警告：

```text
npm warn Unknown project config "manage-package-manager-versions". This will stop working in the next major version of npm.
```

原来是 `.npmrc` 里只有一行 pnpm 专用的 `manage-package-manager-versions = true`，而 npm 在跑 `preinstall`（`npx only-allow pnpm`）时也会读 `.npmrc`，于是就不认识它了。

想着把它挪进 `pnpm-workspace.yaml` 吧，结果 pnpm 12 又提示 `managePackageManagerVersions` 未识别...
得，pnpm 12 已经不需要这个配置了（会自己按 `packageManager` 字段处理版本），干脆两处都删掉，世界清净 (￣▽￣)

## 总结

- `allowBuilds` 的每一项必须是 `true` / `false`，别留着 `pnpm approve-builds` 的占位符
- 只给 pnpm 用的设置不要放在 `.npmrc`，不然 npm 会报警告
- 升级到 pnpm 12 后有空可以清理一波过时的配置~

希望这次的踩坑能帮到同样被 `ERR_PNPM_IGNORED_BUILDS` 拦住的你喵~

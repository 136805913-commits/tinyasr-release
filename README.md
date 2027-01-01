# 边说边译 · 公开下载与更新源

这个仓库只放两样东西，源码不在这里（源码在私有仓库 `tinyasr-dictaphone`）：

1. **更新清单** `update.json` —— App 点「设置 → 检查更新」时读它，判断有没有新版
2. **安装包** —— 在右侧 Releases 里，免登录直接下载

## 直接下载最新版

[v5.0 安装包](https://github.com/136805913-commits/tinyasr-release/releases/download/v5.0/tinyasr-v5.0-lite.apk)（约 28.5 MB）

国内慢的话，在链接前加镜像前缀：

```
https://gh-proxy.com/https://github.com/136805913-commits/tinyasr-release/releases/download/v5.0/tinyasr-v5.0-lite.apk
```

## 清单格式

```json
{
  "version": "5.0",
  "versionCode": 40,
  "url": "安装包直链",
  "size": 29918821,
  "sha256": "整包 SHA-256",
  "notes": "这一版改了什么"
}
```

App 的规则：清单版本比当前大才给下载按钮；下载完核对 `size` 与 `sha256`，不一致直接丢弃；装旧版会被拦住。
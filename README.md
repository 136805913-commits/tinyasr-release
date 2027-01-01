# 边说边译 · 公开下载与更新源

这个仓库只放两样东西，源码不在这里（源码在私有仓库 `tinyasr-dictaphone`）：

1. **更新清单** `update.json` —— App 点「设置 → 检查更新」时读它，判断有没有新版
2. **安装包** —— 在右侧 Releases 里，免登录直接下载

## 直接下载最新版（v5.1）

[v5.1 安装包](https://github.com/136805913-commits/tinyasr-release/releases/download/v5.1/tinyasr-v5.1-lite.apk)（约 28.5 MB）

国内慢的话，在链接前加镜像前缀：

```
https://gh-proxy.com/https://github.com/136805913-commits/tinyasr-release/releases/download/v5.1/tinyasr-v5.1-lite.apk
```

## v5.1 改了什么

- **法语朗读修好**：音色解压改成按包内 `assets/tts/INDEX.txt` 逐条复制，不再依赖 `AssetManager.list()`
  （我们手工打的 APK 里没有目录条目，个别机型上它会返回空，于是把目录当文件 open、解压失败，法语永远没声）
- 设置页新增 **重办法语音色**：删除旧文件 → 按清单重新解压 → 加载模型 → 合成测试句，进度和结果就写在按钮与它下面那一行
- 朗读后同一行报真实结果：`念了｜法语｜wav｜…` 或 `没念成｜法语｜原因`

## 清单格式

```json
{
  "version": "5.1",
  "versionCode": 41,
  "url": "安装包直链",
  "size": 29922983,
  "sha256": "整包 SHA-256",
  "notes": "这一版改了什么"
}
```

App 的规则：清单版本比当前大才给下载按钮；下载完核对 `size` 与 `sha256`，不一致直接丢弃；装旧版会被拦住。
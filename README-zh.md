# Freefall 中文界面版

> 基于 [Freefall](https://github.com/walidboulanouar/freefall)（MIT 开源 macOS 语音/屏幕智能体）v0.6.0，添加**简体中文界面**。
> 除界面语言外，功能与上游完全一致，支持本地模型（Ollama / LM Studio / 任意 OpenAI 兼容端点）。

## 这是什么

Freefall 是一个开源的 macOS 桌面智能体：按住快捷键说话，它会看着你的屏幕替你点击、打字、执操作。原版界面全英文，本仓库在原版基础上叠加了一层中文翻译（587 条界面词条 + 4 条系统权限弹窗文案），**不改动任何功能代码逻辑**，只让界面走 macOS 标准的本地化查表机制。

## 下载安装

1. 到 [Releases](https://github.com/graet-jiaobu/freefall-zh/releases) 页面下载 `Freefall-zh.dmg`（约 28MB，含内嵌 brain，无需另装 Python）
2. 打开 DMG，把 Freefall.app 拖进 Applications
3. 首次启动时授予三个权限：**屏幕录制、辅助功能、麦克风**（弹窗已经是中文）
4. 完成

系统语言为中文时界面自动显示中文；英文系统下可在设置里切换。

## 接本地模型（免费）

编辑 `~/.config/freefall/config.toml`：

```toml
[base_urls]
openai-compatible = "http://127.0.0.1:8000/v1"   # 你的本地模型服务

[models]
planner = "openai-compatible:你的模型名"
decider = "local"
```

不填 key、不注册任何账号，本地模型完全免费。语音识别可在设置里选本机 Whisper（中文识别良好）。

## 翻译是怎么来的

- 词条翻译来自社区 PR [#682](https://github.com/walidboulanouar/freefall/pull/682)（作者 onlinedear，525 条界面词条）
- 叠加上游 v0.6.0 的界面代码：36 个 Swift 文件接入查表机制；上游重构过的界面（如 ShareView）天然走查表
- 构建方式：`make app`（需要 Command Line Tools + Python 3.11+ 或 uv）

## 跟随上游更新

上游 Freefall 保持两天一版的高频更新。本仓库的维护方式：

1. 从上游拉新版源码（`codeload.github.com` 下载 tarball）
2. 重新应用翻译层（词条是纯文本，新增界面词条会 fallback 英文，不影响使用）
3. `make app` 重新构建，DMG 发到 Releases

上游官方仓库若有中文 issue/PR 合并，本仓库即可简化为纯跟随。

## 许可

- 源码：MIT（随上游 Freefall）
- 中文翻译层：同样按 MIT 共享，翻译贡献见 PR #682

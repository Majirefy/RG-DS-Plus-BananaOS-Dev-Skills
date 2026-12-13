# RG DS Plus / BananaOS 开发技能

一个可移植的 **Agent Skill**，面向 **Anbernic RG DS Plus + BananaOS** 上的原生应用开发、
移植、调试与打包。

内容来自三款已经在这台掌机上跑起来的应用：

- **Manganana** — 双页漫画阅读器（DRM/EGL、RTL 翻页、源适配器）
- **Bilinana** — B 站客户端（SDL2/KMSDRM、libmpv、GPU 合成器）
- **Qmunana** — QQ 音乐客户端（双 SDL 窗口、ALSA、LidGuard、扫码登录）

**语言：** [English](README.md) | 简体中文

> README 为中英双语；技能正文以中文为主，保留英文技术术语。正文刻意写得很具体：
> 路径、ioctl、环境变量、键码、故障现象和命令都直接给出。

---

## 为什么需要它

大多数 Linux 掌机经验默认你有一台桌面：X11/Wayland、PulseAudio、单屏、内存充足、有硬件
视频解码。RG DS Plus 恰好把这些假设全部推翻：

- 两块独立的 1024×768 DSI 屏，启动前 DRM master 由 `banana-ui` 持有；
- 没有 Wayland/X、没有 PulseAudio，ALSA `hw:1` 是独占的；
- 只有 1GB 内存，硬件视频解码不可用；
- 屏幕供电、背光、合盖、音量键由 BananaOS 的 daemon/脚本管理；
- 部分应用的输入/触摸坐标还要做 90° 旋转。

这个技能把这些“不踩一遍想不到”的部分集中起来，让下一个 Agent 不用再拿设备去试错。

## 覆盖内容

| 领域 | 关键点 |
| --- | --- |
| 硬件/系统基线 | RK3568、双 1024×768、1GB RAM、BananaOS 0.6.0、内核 `7.2.7-banana` |
| 启动与 DRM | Ports/Store 启动、`banana-ui` 交接 master、`SDL_KMSDRM_FIRST=DSI-2`、EGL 先于 `SET_MASTER` |
| 双屏 | DSI-1 下屏 / DSI-2 上屏、批量 flip、`drm_event.length`、背光 `bl_power` |
| 渲染 | SDL2 KMSDRM 与 DRM/EGL/GBM 两条路径、4096 / 24MiB 纹理护栏、窗口化列表缓存 |
| 音视频 | libmpv `vo=null`、ALSA 独占、DASH `audio-add` 等 `FILE_LOADED`、STOP 与 EOF 的区别 |
| 输入 | `retrogame_joypad` 键码（A/B 与 Linux 习惯相反）、Goodix 触摸、旧 ABS 坐标 |
| 构建 | Zig 0.17.1、`aarch64-linux-gnu.2.41`、`-Isrc` 不能加 `-I.`、静态 libwebp、`$ORIGIN` rpath |
| 内存 | 分页、后台线程按值捕获、LRU 上限、深恢复行为 |
| 打包 | `VERSION` 单一来源、Store 目录布局、`launch.sh`、`YourApp-X.Y.Z-aarch64.zip` |
| 调试 | 日志位置、无头截图、`BILIRGDS_*` 开关、功耗复测 |
| 故障表 | 24 条“症状 → 原因 → 处理”（黑屏、EGL_BAD_MATCH、OOM、二维码缓存等） |
| 库选型 | SDL2、libdrm、Mesa/EGL/GBM、libmpv、FFmpeg、libass、FreeType、libwebp、OpenSSL 等 |

## 兼容性

- **DeepSeek Harness（DSH）：** 在 `0.3.0-rc.1` 上编写和验证。技能就是 Markdown +
  YAML frontmatter，后续 0.3.x 版本应可直接加载。
- **其他 Agent Skills 宿主：** 把目录复制到宿主的 skills 目录（例如 `.claude/skills/`），
  或直接让 Agent 读取 `SKILL.md`。
- **无运行时依赖、无需构建、不联网。** 它是文档，不是插件。

## 安装

### DSH — 全局（推荐）

```sh
git clone https://github.com/Majirefy/RG-DS-Plus-BananaOS-Dev-Skills.git
mkdir -p ~/.dsh/skills
cp -R RG-DS-Plus-BananaOS-Dev-Skills/skills/rgds-bananaos-dev ~/.dsh/skills/
```

DSH 会扫描 `~/.dsh/skills`。新开一个会话，技能名是 `rgds-bananaos-dev`。

### DSH — 项目内

```sh
mkdir -p .dsh/skills
cp -R RG-DS-Plus-BananaOS-Dev-Skills/skills/rgds-bananaos-dev .dsh/skills/
```

项目级技能在该仓库内优先级高于全局技能。

### Claude Code / 其他宿主

```sh
mkdir -p .claude/skills
cp -R RG-DS-Plus-BananaOS-Dev-Skills/skills/rgds-bananaos-dev .claude/skills/
```

对任何其他 Agent，契约都一样：一个包含 `SKILL.md` 的目录，frontmatter 里有 `name` 和
`description`。

### 验证

```sh
head -5 ~/.dsh/skills/rgds-bananaos-dev/SKILL.md
```

在 DSH 里打开会话，确认技能目录中出现 `rgds-bananaos-dev`。技能没有可执行代码，不需要
额外启用步骤。

## 触发场景

description 是按自动路由写的。典型提问：

- “下屏黑了但上屏正常，帮我查。”
- “把这个 SDL2 应用移植到 RG DS Plus / BananaOS。”
- “为什么切歌时播放会暂停？”
- “用 Zig 交叉编译这个 C++ 项目到 `aarch64-linux-gnu.2.41`。”
- “把应用打成 BananaOS Store 包。”
- “应用能跑，但触摸坐标是旋转的。”

## 仓库结构

```text
.
├── README.md
├── README.zh-CN.md
├── LICENSE
└── skills/
    └── rgds-bananaos-dev/
        └── SKILL.md
```

## 维护约定

- **事实要可复现**：给出命令、路径、ioctl 或日志行；不要只写“我这边可以”。
- BananaOS、内核、Store 布局或屏幕走线变化时，更新基线。当前基线是 BananaOS 0.6.0 /
  内核 `7.2.7-banana`。
- 区分**平台事实**和**应用特定 workaround**。某个应用的做法不等于平台规则。
- 不要加入 cookie、token、二维码内容或用户数据；示例日志必须脱敏。
- 把“已知限制”改成“保证”之前，先回设备复测。

## 范围与限制

- 非官方、社区维护，与 Anbernic / BananaOS 没有隶属关系。
- 面向原生 C/C++ 应用（SDL2、DRM/EGL、libmpv）。Android 应用、Godot/Unity 打包、
  PortMaster 的特定元数据不在范围内。
- 部分内容是应用特定的（例如 Qmunana 的 LidGuard、Bilinana 的合成器），正文里已标注。
- 硬件 revision 和后续 BananaOS 版本可能让具体路径失效。优先用故障表里的诊断方法，
  不要死记某一个修法。

## 致谢

来自 [Manganana](https://github.com/Majirefy/Manganana)、
[Bilinana](https://github.com/Majirefy/Bilinana)、
[Qmunana](https://github.com/Majirefy/Qmunana) 的工程笔记。三个项目仍是参考实现；
本仓库是可复用的平台级总结。

## 许可证

MIT — 见 [LICENSE](LICENSE)。

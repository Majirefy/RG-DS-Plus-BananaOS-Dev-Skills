---
name: rgds-bananaos-dev
description: 在 Anbernic RG DS Plus / BananaOS 上开发、移植、调试、打包掌机应用时使用；覆盖双屏 DRM/EGL/SDL KMSDRM、背光与合盖、libmpv/ALSA、输入、Zig 交叉编译、1GB 内存限制和 Store 发布。
---

# RG DS Plus / BananaOS 应用开发手册

面向在这台掌机上写原生应用（C/C++、SDL2、DRM/EGL、libmpv）的 Agent。基线来自
Manganana、Bilinana、Qmunana 三个真实项目的开发与实机适配，不是通用 Linux 桌面经验。

## 0. 先建立四个预期

1. **设备是唯一真相。** 宿主机 `make` 通过、无头截图正常，都不代表双屏 DRM、EGL/GBM、
   libmpv、ALSA、触摸和合盖能在掌机上工作。
2. **这是嵌入式环境，不是桌面。** 没有 Wayland/X、没有 PulseAudio、没有硬件视频解码，
   1GB RAM，屏幕和音频都带 BananaOS 自己的 daemon/脚本。
3. **像素和功耗都敏感。** UI 会按 1px 检查；改渲染/轮询后要复测帧时间和电流。
4. **启动方式决定成败。** 必须从菜单 / Ports / Store 启动，让 `banana-ui` 先释放
   DRM master。

## 1. 硬件与系统基线

| 项 | 值 |
| --- | --- |
| 设备 | Anbernic RG DS Plus |
| SoC | Rockchip RK3568 |
| 屏幕 | 双 1024×768 DSI，上屏 DSI-2，下屏 DSI-1 |
| 内存 | 1GB |
| 系统 | BananaOS 0.6.0 |
| 内核 | `7.2.7-banana` |
| 显示 | DRM/KMS + EGL/GBM/GLES2；无 X/Wayland |
| 音频 | 仅 ALSA，`hw:1` 经 `banana_eq` 到 aw88166 |
| 视频解码 | 无 `rkvdec`/`mpp_service`，软解 |
| 输入 | `retrogame_joypad` + Goodix 触摸 + `bananad` 音量键 |

设备 IP 是 DHCP，历史上在 `.50 → .6 → .19 → .29 → .62` 之间变化。先扫描/`ping`，不要把
地址写死。

## 2. 启动、DRM master 与双屏

### 2.1 启动方式

- 菜单 / Ports / Store 启动时，`banana-ui` 会释放 DRM master 再拉起应用。
- SSH 里直接跑二进制通常能创建 GL context，但屏幕不刷新或 `SET_MASTER` 失败。不要用这种
  方式判断“程序是否正常”。
- 调试 Port 入口可以写：

  ```sh
  printf '%s\n' /data/roms/ports/YourApp.sh > /run/banana/launch
  ```

- 新增/修改 Ports 后菜单可能不刷新；重启 `banana-ui`，或触发一次 `launch`。
- 退出时 `ERROR: Could not restore CRTC` 是 SDL/KMS 常见噪音，菜单一般 300ms 左右回来，
  不要当崩溃根因。

### 2.2 屏幕映射

- **display 0 / DSI-2 = 上屏**，**display 1 / DSI-1 = 下屏**，下屏在逻辑坐标 `(1024,0)`。
- SDL2 KMSDRM 双窗口时设置：

  ```sh
  SDL_KMSDRM_FIRST=DSI-2
  ```

  否则显示器枚举顺序可能反过来，上/下屏内容互换。
- 纯 DRM 后端不要同时保留 SDL 窗口；`SDL_VIDEODRIVER=dummy`，显示完全交给自己的
  `BananaDrm`。

### 2.3 DRM/EGL 初始化顺序

顺序是硬性的：

```text
open /dev/dri/card0
  -> 找到 DSI-1 / DSI-2 与 connector/crtc
  -> init EGL（上屏）
  -> init EGL（下屏）
  -> DRM_IOCTL_SET_MASTER
  -> 创建 dumb/GBM buffer、setMode、commit
```

- **先 EGL、后 `SET_MASTER`**；反过来 `eglCreateWindowSurface` 会失败。
- EGL config 必须带 `EGL_ALPHA_SIZE, 8`，否则常见 `0x3009 EGL_BAD_MATCH`。
- 两个屏各自有 EGL surface/context；切换绘制前 `eglMakeCurrent` 到对应 context。
- 不要把下屏 GL context 留成 current 后直接调上屏/libmpv 的 GL 回调，否则视频会画到错误
  的 surface，表现为上屏闪烁或黑屏。
- 每帧 flip 后要 drain DRM events。按 `struct drm_event.length` 前进，不要只按
  `sizeof(struct drm_event)`；否则每次多等一个 vblank（常见 +100ms）。
- 双屏都要刷新时，先给两块屏都发 flip，再一次性 `waitFlips(2)`；串行等两次 vblank 会把
  帧率压到 ~21fps。

### 2.4 下屏背光

“上屏正常、下屏全黑”优先查背光，不要先怀疑渲染。

- BananaOS 启动 Port 时会把下屏写成 `bl_power=4`（关闭），idle timer 之后也可能再关。
- 路径从 `/run/banana/backlight-bottom` 读，通常是
  `/sys/class/backlight/backlight1`。
- 启动脚本要处理 `/run/banana/panel-off`，把 `bl_power` 恢复为 `0`。
- 应用运行期间可以每 1s assert 一次 `bl_power=0`（合盖时不要 assert）。
- 开盖恢复时**不要 destroy/create 下屏窗口**：SDL KMSDRM 之后会拒绝第二个 renderer。
  保留窗口，强制重绘一帧，再打开背光。

## 3. 渲染与布局

### 3.1 逻辑画布

- **Manganana**：双页阅读器，逻辑画布 1536×1024；左页 `x=0..767` 只预览，右页
  `x=768..1535` 是唯一触摸区。RTL 时右屏显示较早页，左屏显示较晚页；进度用
  `max(left_page, right_page)`。
- **Bilinana**：下屏软件画布 1024×1536，按行拆到两块 dumb buffer；上屏播放页归视频路径。
- **Qmunana**：两个独立 1024×768 窗口；上屏 60fps，下屏按需 + 4Hz。
- 设备旋转 90° 的项目（如 Manganana）只在一处做坐标变换，UI 代码保持未旋转坐标。

### 3.2 纹理与内存

- Mali-G52 的 `GL_MAX_TEXTURE_SIZE` 是 **4096**；单层纹理预算建议 ≤ **24MiB**。
- 列表不要为“整个累积列表”建一张大纹理。只缓存可见行窗口（viewport 高度），滚动改采样
  偏移；否则反复刷新/搜索会 OOM。
- 纹理缓存设上限，并保证当前正在显示的条目永不淘汰。
- 任何 `SDL_DestroyTexture` / `glDeleteTextures` 之后立刻把句柄置空；绘制中途不要释放
  正在用的纹理。
- 切歌/换源/切页时先创建新纹理，再释放旧纹理；失败要回退，不要留下悬空指针。
- 软件渲染回退路径要保留：EGL/GBM 不可用、层超限或纹理创建失败时自动降级。

### 3.3 帧率与功耗

- 上屏可以 60fps；下屏只在内容变化时重绘（Qmunana 4Hz，Bilinana 按层 version）。
- 不要为了“更流畅”把下屏拉到 60fps，功耗和 CPU 都不划算。
- 合盖时暂停上屏渲染，主循环降到 10Hz，每 10s 打一条心跳；开盖强制重绘。
- 实测参考：RG DS Plus 开屏约 3.46W、合盖约 2.08W；Bilinana Home 连续滚动
  56fps / 16.9ms（render 5.7ms + present 11.0ms），软件回退约 25–30ms/帧。

## 4. 音频

- 只有 ALSA，没有 PulseAudio/Wayland；输出是独占 `hw:1`（经 `banana_eq` 到 aw88166）。
- **不能同时开两个播放器做交叉淡入淡出**，第二个会 `Device or resource busy`。真正重叠的
  crossfade 在这台设备上不可用。
- libmpv 音频-only 配置：

  ```text
  vo=null
  ao=alsa
  audio-stream-silence=yes
  ```

  不要创建视频 output。
- 音量走 `/usr/libexec/banana/volume get/set`，不要 `amixer Master`；实体音量键由
  `bananad` 处理并显示系统 OSD，应用轮询数值更新 UI。
- DASH 音频是独立 `.m4s`：
  1. `audio-file` option 不生效；用 `audio-add <url> select`。
  2. `audio-add` 必须等 `MPV_EVENT_FILE_LOADED`，否则返回 `-12`，表现为“有的视频没声音”。
  3. `seek`、`sub-add` 同样等 file-loaded。
- `end-file reason=2` 是 `loadfile` 替换当前文件产生的 STOP，**不是播完**；只有
  `MPV_END_FILE_REASON_EOF` 才能标记结束/自动下一首。把 STOP 当 EOF 会导致切歌误暂停。
- `AmpWatch` 读 `/dev/kmsg`，匹配 `aw88166 ... device start failed ... retry = 4` 后发
  `ao-reload`；这是硬件/驱动偶发失败，不要因此重建播放器。
- 需要弹幕/字幕时，libass 必须配真 fontconfig + 字体；只放空桩会出现“有字幕轨但屏幕无字”。

## 5. 输入

- 手柄走 `retrogame_joypad`，键码与 Linux 习惯的 A/B 相反：

  ```text
  A=305  B=304  X=307  Y=308
  L1=310 R1=311 L2=312 R2=313
  SELECT=314 START=315 MODE=316
  ```

- 下屏触摸是 Goodix evdev，坐标 `0..1023 / 0..767`。
- SDL 可能先送 finger 事件、后更新 `ABS_X/ABS_Y`；建立 touch start 前要等新坐标，避免用
  上一帧的旧坐标。列表滚动要有拖动阈值，不能一按就打开条目。
- 点击与滚动要区分：滚动中用像素位移 + 惯性，等列表停稳后再触发 tap；长按拖动排序与
  松手弹菜单也要区分。
- 下屏 TabBar 图标小，命中区要大于视觉尺寸（Qmunana 曾把 56px 加到 76px / 80px 槽）。
- 实体音量键不要再注册为应用按键，否则会和系统 OSD 抢。

## 6. 构建与交叉编译

### 6.1 工具链

- Zig 0.17.1，target `aarch64-linux-gnu.2.41`。
- 典型编译宏：`-DBANANA`（Bilinana）、`-DQMUNANA_VERSION=...`、`-DMANGANANA_VERSION=...`。
- C++ 标准按项目现状（C++20 常见），不要引入设备上没有的运行时。
- 头文件路径：`-Isrc`，**不要加 `-I.`**。macOS 上 libc++ 的 `<version>` 可能解析到项目
  根目录的 `VERSION` 文件，报 `expected unqualified-id`。
- SDL2/freetype 开发库可以从设备拷到 `build/devlibs`，但 release 包必须自包含。
- 目标设备没有 `libwebp.so` 时静态链接 `libwebp.a`；DRM/EGL/GLES 头可以 vendored 在
  `third_party/{drm,egl}`。
- **`libwayland-client.so.0` 不能桩**：libmpv 初始化会引用 `wl_list_init` 和
  `wl_*_interface` 数据符号。`libpulse`、`libxkbcommon`、`libwayland-cursor`、
  `libwayland-egl` 可以空桩。

### 6.2 结构体/头文件

- 改 `app.h`、`state.hpp`、`platform.h`、`ui.h`、`video.h` 这类被多个 TU 包含的结构头后，
  **删掉所有对象文件全量重编**。
- 只编改动文件会让旧 `.o` 按旧偏移读写，表现为
  `std::overflow_error: __next_prime overflow`、`Canvas::fill` 随机崩溃、状态错乱。
- 版本头由 `VERSION` 生成；UI 里不要硬编码版本字符串。

### 6.3 链接与 rpath

- 只链设备上存在的库；release 二进制的 rpath 用相对路径：

  ```text
  $ORIGIN/../lib/mpv
  $ORIGIN/../lib/ass
  $ORIGIN/../lib/stubs
  ```

- 绝不能带 `/data/bili-test/...`、`/Users/...` 这类开发机路径。
- 没有 sftp-server 时用：

  ```sh
  tar -C dir -cf - . | ssh root@<IP> 'tar -xf - -C /target'
  scp -O file root@<IP>:/path/
  ```

- 覆盖运行中的二进制会 `Text file busy`：先停应用，或传 `newbin` 再 `mv`。
- 停应用用 `killall your-app` / `pkill -x your-app`；**不要 `pkill -f`**，模式会匹配
  SSH 命令行本身，把当前 shell 杀掉。

## 7. 1GB 内存与后台线程

- 列表分页加载，第一页立即显示，其余后台追加；不要启动时同步扫全库。
- 只有“空页”才算 exhausted；API 在边界可能返回少于页大小的条目，不能因为“少于 30 首”
  就停止。
- 后台线程按值捕获数据（如 `QqTrack`），不要捕获 `vector` 元素引用；队列增长后
  reallocation 会让引用悬空。
- 任何后台线程持有 `this` 时，退出前 stop + join；用原子 stop 标志。
- 不要把 UI 状态（纹理、当前页指针）传给后台线程；后台只产出数据，主线程消费。
- 封面/歌词纹理缓存设小上限（Qmunana 6 首，当前歌曲永不淘汰）；大列表只保留可见窗口。
- 页面数据缓存 5 分钟，切回旧页先用缓存再静默刷新；提供手动刷新。
- 队列/恢复点（`queue.tsv`、`resume.txt`）立即写或定时写；深恢复在后台翻页找目标，
  找到前保持暂停。

## 8. 打包与 Store

- `VERSION` 是唯一版本源；`store/VERSION` 必须一致。发版同步 `CHANGELOG`、README、
  ROADMAP、`store/catalog-entry.json`。
- 正常语义化版本；不要写“milestone”。
- Store 包是自包含目录：

  ```text
  YourApp/
    bin/
    assets/
    lib/{mpv,ass,stubs}/
    data/
    cache/
    fonts.conf
  YourApp.sh
  ```

- `launch.sh` 负责：
  - `APP_ROOT` / `APP_DATA` / `APP_CACHE`
  - `LD_LIBRARY_PATH`
  - `SDL_KMSDRM_FIRST=DSI-2`（SDL 双屏时）
  - `FONTCONFIG_FILE`（libass 时）
  - 面板/背光恢复
  - 软解/GPU 开关（如适用）
- 包内 `data/`、`cache/` 跨更新保留；不要把用户数据打进只读资源目录。
- 资产命名固定：`YourApp-X.Y.Z-aarch64.zip`；tag `vX.Y.Z`；catalog 依赖这个模式。
- 包校验脚本至少检查：必需文件、VERSION 一致、catalog 图标存在、rpath 无开发机路径。
- Catalog 合并到 BananaOS 上游是维护者动作；合并后新版本只需新 tag + 资产。
- 未被明确要求时，不要 push `main`、不要打 tag、不要发 Release。

## 9. 调试工具箱

```sh
./testbed/find-device.py
./testbed/connect.sh <IP> 'uname -a'
ssh root@<IP> 'cat /proc/kmsg'        # 需要时
```

常用日志位置：

```text
/data/<app>/run.log              开发版应用日志
$APP_DATA/...                    登录/cookie/二维码/resume/歌词/封面缓存
$APP_DATA/queue.tsv              队列快照
$APP_DATA/resume.txt             恢复点
$STATE_DIR/lid-restore           LidGuard 恢复 note
```

宿主机无头渲染：

```sh
SDL_VIDEODRIVER=dummy ./build/app --shot shots/top.png --at 10
./build/app --bottom-shot shots/bottom.png
./build/app --queue-demo
./build/app --osd-demo volume:62
```

Bilinana GPU 合成常用开关：

```text
BILIRGDS_GLES_COMPOSITE=1       启用下屏 GPU 合成
BILIRGDS_GLES_SKIP_SOFTWARE=1   跳过软件下屏绘制（测性能）
BILIRGDS_GLES_LAYERS=1          导出层信息
BILIRGDS_DUMP_LAYERS=1          导出层
BILIRGDS_GLES_DUMP=/path.ppm    导出 GPU 合成结果
```

设备功耗/温度：复测 `current_avg` / `voltage_avg`，不要凭感觉判断渲染策略是否更省电。

## 10. 故障速查表

| 症状 | 优先怀疑 | 处理 |
| --- | --- | --- |
| 两块屏都不亮 | 不是从菜单/Ports 启动，DRM master 被 `banana-ui` 持有 | 用 `/run/banana/launch` 或 Store 启动 |
| 上屏正常、下屏全黑 | 下屏背光 `bl_power=4` | 读 `/run/banana/backlight-bottom`，写 `bl_power=0` |
| 上/下屏内容互换 | SDL KMSDRM 枚举顺序 | 设 `SDL_KMSDRM_FIRST=DSI-2` |
| EGL 初始化失败 `0x3009` | EGL config 没带 alpha 8 | 加 `EGL_ALPHA_SIZE, 8` |
| 创建 surface 失败 | 先 `SET_MASTER` 后 EGL | 改成先 EGL 后 `SET_MASTER` |
| 双屏只有 ~21fps | 串行等两次 vblank | 先都 flip，再 `waitFlips(2)` |
| 每帧多 ~100ms | 按 `sizeof(drm_event)` 遍历 | 用 `event->length` 前进 |
| 播放时开评论，上屏闪 | 下屏 GL context 仍 current | 调 libmpv 前 `eglMakeCurrent(top)` |
| 视频/缓存预览来回跳 | 播放页仍每帧 present top GL | 播放分支跳过 top GL 预览 |
| GL 层颜色偏红/通道错位 | `SDL_RenderReadPixels` 的 packed RGBA 字节序 | 统一规范成 byte-order RGBA 再上传 |
| 层纹理创建失败/OOM | 纹理高度等于整张长列表 | 只缓存可见窗口；加 4096/24MiB 护栏 |
| 切歌时误暂停 | 把 `end-file reason=2` 当 EOF | 只认 `MPV_END_FILE_REASON_EOF` |
| 有的视频没声音 | `audio-add` 早于 `FILE_LOADED` | 等 `MPV_EVENT_FILE_LOADED` 再 `audio-add` |
| 第二个播放器起不来 | ALSA `hw:1` 独占 | 不要交叉淡入；先停再起 |
| 实体音量键无反应 | 应用自己抓了按键/没轮询 | 用 `/usr/libexec/banana/volume` |
| 下屏字体全空 | `TTF_Init()` 晚于下屏窗口 | 先 `TTF_Init()`，再建下屏 |
| 二维码扫了没反应 |  worker 反复覆盖同一路径，纹理缓存命中旧图 | 每次用新文件名 `qr-<ms>.png` |
| 扫码后提示过期 | 把 code 67 当过期 | 67 = 已扫码待确认；65 才是过期 |
| 登录成功但 vkey 仍旧 | 只更新内存 key，没更新 cookie jar | 两者同时更新并 refresh |
| 暂停时出现绿色方块 | 销毁纹理后没置空 | 所有 destroy 后置空 |
| 圆角有深色接缝 | 两个矩形 + 四个圆叠加，alpha 加倍 | 用 SDF + 超采样统一 mask |
| 改结构头后随机崩溃 | 旧 `.o` 按旧布局读写 | 删 `build/obj` 全量重编 |
| 覆盖二进制报 Text file busy | 应用还在运行 | 先停，或传 `newbin` 再 `mv` |
| `pkill` 把 SSH 杀掉 | `pkill -f` 匹配到命令行自身 | 用 `pkill -x <name>` |

## 11. 推荐的开源库与工具

### 11.1 显示/输入

- **SDL2** + **SDL2_ttf** + **SDL2_image**：双屏 KMSDRM、字体、图片；最省事的起点。
- **libdrm**：直接控制 connector/crtc/dumb buffer、page flip。
- **Mesa**（EGL/GLES2/GBM）：GPU 合成；确认设备上的 Mali 驱动与 EGL 版本。
- **FreeType** / **fontconfig**：字体渲染与字体查找；libass 需要 fontconfig。
- **libwebp**：Manganana 的漫画图源；设备无 `.so` 时静态链接。

### 11.2 媒体

- **libmpv**：音频/视频播放，`vo=null` 音频-only；Store runtime 自带 `libmpv.so.2`。
- **FFmpeg**：软解/封装/滤镜；注意 1GB 内存和 720p AVC 上限。
- **libass**：字幕/弹幕；必须配真 fontconfig + 字体。
- **OpenSSL** / **zlib**：HTTPS、压缩；CA 证书要随包或设 `SSL_CERT_FILE`。

### 11.3 数据/网络

- **nlohmann/json** 或 **json-c**：API JSON。
- **libcurl**：HTTP；注意超时、重试上限、UA/Referer/cookie。
- **SQLite**：本地库/缓存；比手写 TSV 更适合复杂查询。
- **fmt** / **spdlog**：格式化与日志；设备上日志要能关。
- **doctest** / **Catch2**：宿主机单测；设备上只跑纯逻辑测试。

### 11.4 构建/发布

- **Zig** 0.17.1：交叉编译 `aarch64-linux-gnu.2.41`。
- **CMake** 或项目自带 Makefile；release 包用 `$ORIGIN` rpath。
- **PortMaster** / BananaOS Store catalog：Ports 入口、catalog 元数据、资产命名。

许可证提醒：libmpv/FFmpeg 可能涉及 LGPL/GPL；Zpix 是商业字体，不是 OFL；发布前确认
字体和编解码库的再分发权利。`store/runtime/`、目标库、静态 `libwebp.a` 是发布输入，
不要提交到源码仓库。

## 12. 提交前检查清单

- [ ] `git status` 干净；没有提交 `build/`、`dist/`、`store/runtime/`、`data/`。
- [ ] 宿主机构建通过；目标 `make device` / 交叉编译通过；release 包 rpath 无开发机路径。
- [ ] 从菜单/Ports/Store 启动，双屏都亮；下屏黑先查背光。
- [ ] 双屏方向/内容正确；触摸坐标只映射到该交互的屏。
- [ ] 音频起播、切歌不误暂停、合盖不断音；没有第二个播放器抢 `hw:1`。
- [ ] 大列表滚动/反复刷新后 RSS 可控；纹理缓存有上限，当前条目不被淘汰。
- [ ] 合盖暂停渲染、开盖恢复背光且不重建窗口；`lid_sleep` note 已还原。
- [ ] 退出后没有残留 DRM master、没有残留后台线程。
- [ ] UI 至少一张设备截图；圆角、边距、TabBar 命中区无回归。
- [ ] 没有把 cookie/token/二维码内容打进日志或提交。
- [ ] 版本、CHANGELOG、README、catalog 元数据一致。
- [ ] 未被明确要求时，不 push `main`、不打 tag、不发 Release。

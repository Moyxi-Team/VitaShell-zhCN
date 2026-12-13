# VitaShell 2.17 简体中文汉化版

[![Build VitaShell VPK](https://github.com/Moyxi-Team/VitaShell-zhCN/actions/workflows/build.yml/badge.svg)](https://github.com/Moyxi-Team/VitaShell-zhCN/actions/workflows/build.yml)

> [English README](README.en.md) ｜ 维护：Moyxi-Team ｜ 仓库：<https://github.com/Moyxi-Team/VitaShell-zhCN>

本项目基于 **theheroGAC 的非官方 VitaShell 2.16**（官方 2.02 早已停更）整理的**简体中文完整汉化版**，并在其基础上修复了触摸与显示问题，版本号升为 **2.17**。提供 GitHub Actions 自动构建，直接产出可安装的 `VitaShell.vpk`。

**下载**：优先到 [Releases](https://github.com/Moyxi-Team/VitaShell-zhCN/releases) 拿现成 VPK；也可从 Actions 最新成功构建的 Artifacts 中取 `VitaShell-zhCN-vpk`。

---

## 一、这个版本做了什么

### v2.17（本次更新）修复触摸与显示问题

在 2.16 汉化版基础上，修复了上游遗留及汉化引入的若干问题：

| 问题 | 根因 | 修复文件 |
| --- | --- | --- |
| **触摸无法关闭上下文菜单** | 关闭菜单的触摸判断写在 `fileBrowserMenuCtrl()` 里，但主循环在菜单打开时只调用 `contextMenuCtrl()`，那段代码是死代码，永远不执行 | `context_menu.c` — 在 `contextMenuCtrl()` 中实现触摸关闭与触摸选择菜单项（含「More」子菜单命中判定） |
| **设置菜单触摸无效** | `settingsMenuCtrl()` 完全没有触摸处理 | `settings.c` — 新增触摸命中：点顶部状态栏关闭、点选项行选中并激活 |
| **列表滚动不跟手 / 惯性失效** | 三个缺陷叠加：① 松手帧被 `!touch_pressed` 提前 return，惯性代码永不触发；② 滚动方向与实际相反；③ 速度用「总拖动时长」而非每帧增量计算，惯性值趋近 0；④ 整数截断导致慢速拖动不动 | `browser.c` — 重写滚动算法：浮点余量累积、逐帧测速并平滑、正确方向与阻尼、修正松手判定 |
| **容量显示「可用」的「用」字缺字变横杠** | `storage_string[32]` 缓冲区太小，大容量卡上 `ux0: xx/xxx GB 可用` 超过 32 字节，UTF-8 的「用」被 `\0` 截断成残缺字节 | `main.c` — 缓冲区扩大到 64 字节 |
| **新装/无字库设备大量中文变横杠** | `loadTheme()` 只从 `ux0:VitaShell/theme/<主题名>/font.pgf` 读取自定义字体，缺字体时回退系统字体，非中文系统缺字→横杠 | ⚠️ 受 VPK 安装限制，`font.pgf`（3.2MB×多主题）**不内嵌**进 eboot（否则 eboot 从 3.3MB 膨胀到 8.6MB，安装报 `0xffffffff`）。请手动把 `font.pgf` 放进 `ux0:VitaShell/theme/<主题名>/` 目录；语言表仍随 VPK 自动部署 |
| **文本 / 十六进制查看器里中文全是下划线** | `theme.c` 用单字节测宽填充 `font_size_cache[256]`；孤立高字节不是合法 UTF-8，新版 libvita2d 返回宽度 0，`text.c` 的 `textReadLine()` 便把零宽字节当非法字符换成空格，3 字节汉字被打碎后渲染成缺字下划线（老库返回非零宽度，故旧构建能显示中文） | `theme.c` — 对 `0x80..0xFF` **逐个**把零宽字节补成非零宽度（取 `pgf_text_width("中")/3`，折行宽度近似准确）；`text.c` 的 `textReadLine()` 用 `unsigned char` 索引且高字节绝不替换成空格，双保险保留完整 UTF-8 交给 `vita2d_pgf_draw_text()` 解码。注意：libvita2d 对部分孤立高字节返回非零宽度、另一些返回 0，混合宽度会把 3 字节汉字拆成孤立高字节画成多个下划线，所以不能只探测单个字节 |
| **版本号** | — | `main.h`、`CMakeLists.txt`、`template.xml`、`_update_release.sh` 统一升级为 2.17 |

### v2.16 汉化基础

官方与常见分发包的简体中文翻译只覆盖部分界面，缺键会回落到英文；另有大量提示语直接写死在 C 代码里，压根不随语言切换。本版本做了三类改动：

| 类别 | 文件 | 说明 |
| --- | --- | --- |
| 语言表补全 | `l10n/chinese_s.txt`、`resources/chinese_s.txt` | 以官方 763 键中文表为基线精修 234 条（替换 138 条译文、新增 44 条键），合并后共 **807 键**，全部为简体中文，无空项、无英文残留；专有名词采用「中文 + 原文」形式（如 `QR 码 (QR Code)`）。保留全部旧键是为了避免任何界面回落到英文 |
| 补齐缺失键 | `language.h` | 新增上游原本没有的键：`FREE_SPACE`、`PROCESSING`、`BATTERY_INFO_MSG`、`LOW_BATTERY_WARNING_MSG`、`AUDIO_REPEAT_ON`、`AUDIO_REPEAT_OFF` |
| 去硬编码 | `main.c`、`io_process.c`、`settings.c`、`coredump.c` | 把写死在代码里的英文（剩余空间、处理中、电池信息、低电量警告、音频循环、QR 扫描提示、崩溃转储界面字段）改为走语言表 |

### v2.17 新增：繁体中文完整化与自动部署

上游及旧版汉化的繁体表 `chinese_t.txt` 严重残缺（仅 180 键），切换到繁体后大量界面回落英文。本版补齐：

| 类别 | 文件 | 说明 |
| --- | --- | --- |
| 繁体表补全 | `l10n/chinese_t.txt`、`resources/chinese_t.txt` | 以社区繁体表（763 键）为基础，补齐缺失的 44 个 v2.15/2.16 新增键（简转繁 + 人工校正异体字），合并后共 **807 键**，与简体表键集完全一致，无空项、无英文残留 |
| 自动部署 | `init.c` | 简/繁内嵌表均在文件不存在时写入 `ux0:/VitaShell/language/`（`replace=0`），全新设备只装 VPK 即可拿到完整简繁中文；已有文件不会被覆盖 |

上游 2.16 的功能特性（完整触摸屏操作、OTG 支持修复、平滑滚动等）全部保留，未删减功能。

## 二、功能特性（来自上游 2.16，2.17 修复触摸）

- **完整触摸屏支持**：仅前置触摸面板，精确点选、拖动惯性滚动、双击直接打开、右侧双击呼出上下文菜单、点击菜单项与空白处关闭菜单、设置中可开关触摸
- **滚动优化（2.17 修复）**：跟手滚动、惯性衰减正常、可完整滚到列表首尾，修正了上游滚动方向反、慢速拖动无响应、惯性不触发的问题
- **OTG 支持修复**：任意 OTG 线缆可用（内核模块将 0x700 功率档降到 0x200）
- 文件管理器、VPK/ZIP 安装、内置 FTP、文本/十六进制编辑器、图片查看、音频播放、QR 扫描等原有功能

## 三、安装

1. **不要用 VitaShell 自己安装自己的 VPK**（会出现文件占用冲突）。请用 **molecularShell** 或 **ONEMenu** 安装。
2. 若 VitaShell 已损坏无法启动，也可以直接覆盖：把 VPK 里的 `eboot.bin` 复制到 `ux0:app/VITASHELL/eboot.bin`。
3. 安装完打开 VitaShell → **设置 → 语言** → 选 **Chinese (Simp)**（简体）或 **Chinese (Trad)**（繁体），按提示重启即生效。

## 四、中文是怎么生效的（重要机制）

简体与繁体**都不靠** VPK 外部附带语言文件，而是内嵌后自动部署：

- 语言表 `resources/chinese_s.txt`、`resources/chinese_t.txt` 在编译期被编进 `eboot.bin`，作为内部默认资源（源码 `init.c` 的 `default_files` 表）。
- 每次启动时 `installDefaultFiles()` 遍历这张表：**仅当目标文件不存在（`sceIoGetstat` 失败）时，从 eboot 解出写入**。`replace` 全部为 `0`，即**装完之后永远不会再改动设备上的语言表**，用户自行替换的自定义翻译不会被覆盖。
- `chinese_s.txt` 与 `chinese_t.txt` 的内嵌表均为**完整表（各 807 键，键集完全一致）**：

| 语言 | 文件 | 键数 | 说明 |
| --- | --- | --- | --- |
| 简体 | `chinese_s.txt` | 807 | 以上游 763 键中文表为基线精修，替换 138 条译文、追加 44 条新增键，无空项、无英文残留 |
| 繁体 | `chinese_t.txt` | 807 | 以社区繁体表为基础，补齐缺失的 44 个新键（简转繁），与简体逐键对照 |

由此得出实际行为：

| 你的机器状态 | 装完 VPK 后 |
| --- | --- |
| 之前从未装过 VitaShell，或已删除 `ux0:/VitaShell/language/chinese_*.txt` | 启动即自动生成**最新内嵌完整中文语言表**（首次安装/文件消失时写入），切到简体/繁体都是完整汉化 |
| 之前装过原版 / 旧版汉化，`ux0:/VitaShell/language/chinese_*.txt` 已存在 | **保持原文件不动**，不会被覆盖。若想要完整 807 键汉化，请手动删除这两个文件后重启，让程序重新生成 |

代码层的汉化（去硬编码部分）随 `eboot.bin` 生效，不需要额外文件。

> ✅ 设计取舍：早期版本曾用 `replace=1`（按文件大小强制同步），会冲掉用户自定义的语言表。现已改回 `replace=0`，**只在文件不存在时写入**，符合"第一次安装覆盖、之后除非文件消失否则不动"的预期。

## 五、常见问题：别人只安装 VPK 能体验到完整汉化吗

**全新设备能，简体和繁体都可以。**

- 设备上不存在 `ux0:/VitaShell/language/chinese_s.txt` / `chinese_t.txt` → 启动时从 eboot 解出内嵌完整表，直接是完整汉化。
- 设备上已有语言表（含旧版或残缺表）→ **保持不动**，因为 `replace=0` 不会覆盖。如需重置为内嵌完整表，删除这两个文件后重启即可。

所以对外分享时，**只发这一个 VPK 就够了**，不需要再附带任何语言文件。装完启动一次、把语言切到 Chinese (Simp) 或 Chinese (Trad) 即可。


## 六、自行构建

### 方式一：GitHub Actions（推荐）

推送任意改动到 `master` 分支即自动触发；也可在 Actions 页面手动 `Run workflow`。

### 方式二：本地 Docker

```bash
docker run --rm -v "$PWD":/build -w /build vitasdk/vitasdk:latest /bin/bash -c '
  set -e
  for pkg in xz libarchive quirc taihen zstd; do vdpm "$pkg"; done
  cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
  cmake --build build -j"$(nproc)"
'
```

产物：`build/VitaShell.vpk`、`build/eboot.bin`。

**构建避坑**：如果遇到

```
error: too many arguments to function '(SceUID (*)(void))cur->old'; expected 0, have 3
```

这是三层原因叠加，本仓库均已处理：

1. **编译标准**：GCC 14 起默认 `-std=gnu23`，C23 规定 `f()` 等价于 `f(void)`；而 taihen 的 `TAI_CONTINUE` 宏用 `(type (*)())`（无参数表）转换函数指针，传参即被判「参数过多」。本仓库在 `CMakeLists.txt` 中显式加 `-std=gnu11`，并改用自带 `tai_compat.h` 的 `TAI_CONTINUE_ARG` 宏。
2. **依赖安装位置**：`vdpm` 装包与 `cmake` 编译必须在**同一次 `docker run` 内**完成。分两次 `--rm` 运行会让安装结果随容器销毁而丢失。
3. **libarchive 依赖 zstd**：新版 `libarchive` 内含 zstd 解压滤镜，需 `-lzstd`（由 `vdpm zstd` 提供）；该库多线程构建，还要补 `-lpthread`，否则报 `undefined reference to 'ZSTD_*'` 及 `sched_yield` / `pthread_*`。

### 方式三：本地 VitaSDK

安装 [VitaSDK](https://github.com/vitasdk) 后，用 `vdpm` 装齐 `xz libarchive quirc taihen zstd`，然后 `cmake -S . -B build && cmake --build build -j`。

## 七、目录说明

| 路径 | 内容 |
| --- | --- |
| `modules/kernel` | 内核模块（挂载重定向、OTG 功率、安全模式伪装） |
| `modules/patch` | 补丁模块 |
| `modules/usbdevice` | USB 设备模块 |
| `modules/user` | 用户态模块 |
| `l10n/` | 各语言文件，简体中文为 `chinese_s.txt`（源文件） |
| `resources/` | 编入 eboot 的默认资源，`chinese_s.txt` 需与 `l10n/` 内保持一致 |
| `.github/workflows/build.yml` | 自动构建流水线 |

## 八、已知问题

- 少数由第三方库直接输出的报错文本仍为英文（解压库、QR 库内部信息），这部分不走语言表
- **中文字库 `font.pgf` 需手动放置**：为把 eboot 体积控制在 3.3MB，本版不把字库打进 VPK。若你的设备 `ux0:VitaShell/theme/<主题名>/` 下没有 `font.pgf`，中文会显示成横杠；把任意一份完整 `font.pgf`（3.2MB）复制进对应主题目录即可，简繁均正常
- **安装限制 `0xffffffff`**：真机实测，本仓库唯一可正常安装的构建是 eboot MD5 为 `48a699296cc5...` 的版本。之后凡改动 `init.c`（内嵌字库、部署独立字库、启用系统字体中文配置）或往 VPK 里增加额外文件，重新构建出的 eboot 在 `scePromoterUtilityPromotePkgWithRif` 阶段一律返回 `0xffffffff`。已排除：版本号/同版本重装、文件名与缓存、USB 占用、param.sfo、promote 残留、`ux0:data/pkg` 残留。因此通过 VPK 安装时固定使用上述已验证构建。**绕过办法**：`0xffffffff` 只发生在安装器的 promote 阶段；用 USB 把 CI 产物里的 `eboot.bin` 直接覆盖到 `ux0:app/VITASHELL/eboot.bin` 不经过安装器，可正常加载新构建（含中文查看器修复与 `replace=0`），覆盖前请先备份原 eboot.bin 以便回退
- PS TV 的 USB 挂载流程未做完整回归测试
- 触摸相关操作建议真机验证，模拟器表现可能不同
- 上游原版 2.16 自带的 `chinese_s.txt` 仅 193 键，缺 35 个 2.15/2.16 新增键（字体大小、触摸开关、焦点颜色、音频循环等），会回落英文；本仓库内嵌的 807 键完整表已覆盖这些键，装本 VPK 不会出现该问题。若你曾在机器上单独放过来历不明的 `chinese_s.txt`，请手动删除该文件后重启，让程序重新生成内嵌表（见第四节）

## 九、致谢

- **TheFloW** — VitaShell 原作者
- **theheroGAC** — 2.16 非官方版作者（触摸屏实现与多语言增强）
- **嘉新（Moyxi）** — 本仓库 2.16 简体中文汉化与 2.17 触摸/显示修复
- **TheRealYoti** — 代码贡献，**isage** — QR 扫描修复
- 各语言译者与 Beta 测试者
- **VitaSDK** 团队与所有开源贡献者

## 十、许可与免责

本项目沿用上游 **GPLv3** 许可，详见 [LICENSE](LICENSE)。

这是非官方修改版，覆盖系统应用有风险，请先备份数据，自行承担使用后果。

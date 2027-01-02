# ffmpeg

FFmpeg 的词库封装：转码、截取、截图、抽媒体信息，词库一行搞定。词库负责拼参数，底层用 `$启动进程$` 以 **argv** 形式拉起 `ffmpeg` / `ffprobe`，不经 shell，不做字符串拼接注入。

- 版本：3.1.3
- 地址：`github.com/cjxpj/nebula-ffmpeg`
- 适配：星云引擎适配版本 8
- 许可：MIT（内置 FFmpeg 二进制为 GPLv3，见 `资源/bin/LICENSE`）
- 依赖：随库携带 `ffmpeg` / `ffprobe` 资源包（Windows x64 / Linux x64 / macOS x64、arm64），下载库后首次运行自动解压当前平台，下载即用；未覆盖的平台回退 PATH，也可用 `$ffmpeg.设置程序$` / `$ffmpeg.设置探测$` 指定完整路径

## 功能特性

- **开箱即用**：随库携带四平台 FFmpeg 二进制，首次运行自动解压，无需系统安装
- **零编译跨平台**：不加载 `avcodec` / `avformat` 动态库，词库拼 argv + 引擎进程原语启动，升级 ffmpeg 不用重编
- **注入安全**：argv 直传不经 shell，无字符串拼接注入面
- **结构化返回**：处理函数返回 JSON（状态 / 退出码 / 实际命令 / 输出路径 / 文件大小），失败带 stderr 原文
- **程序可替换**：`$ffmpeg.设置程序$` / `$ffmpeg.设置探测$` 指向自定义二进制，传空恢复内置

## 安装

面板「库管理」搜索安装本库，然后在词库中引入（函数统一写 `$ffmpeg.函数$`）：

```n
$引入 ffmpeg$
```

## 快速开始

```n
$引入 ffmpeg$

[f]main
可:$ffmpeg.可用$
如果:%可%!=true
    $报错 "ffmpeg 不可用，请检查内置程序或设置程序路径"$
    返回
如果尾
$ffmpeg.截图 video.mp4 cover.jpg 5$
信:$ffmpeg.媒体信息 video.mp4$
%信.duration%
$ffmpeg.裁剪 video.mp4 clip.mp4 00:00:10 30$
```

## 内置二进制

`资源/bin/` 随库携带各平台压缩包（`win-x64.zip` / `linux-x64.zip` / `darwin-x64.zip` / `darwin-arm64.zip`；来源 ffmpeg-static b6.1.1，FFmpeg 6.1.1，GPLv3，许可见 `资源/bin/LICENSE`）。

库初始化时按当前平台把对应压缩包解压到 `资源/bin/<平台>/`（已解压不重复解压，Linux / macOS 自动加执行权限），并把默认程序 / 探测指向解压结果；`$ffmpeg.设置程序$` / `$ffmpeg.设置探测$` 传空即恢复内置，传自定义路径则不再使用内置。

## 和 dll 的关系

本库不加载 `avcodec` / `avformat` 动态库：词库拼 argv，引擎的进程原语启动 `ffmpeg.exe`。

真正的 `av*` 动态库绑定需要 FFmpeg 开发包（头文件 + 导入库）并手写 C 扩展，运行期还要匹配 dll 大版本；本库不做这件事，换来的是零编译、跨平台、升级 ffmpeg 不用重编。

## 返回值

处理函数（转码 / 截取 / 截图 / …）返回 JSON 对象：

| 字段 | 说明 |
| --- | --- |
| `status` | `ok` / `error` |
| `error` | 失败原因（ffmpeg 的 stderr 原文） |
| `code` | ffmpeg 退出码 |
| `ok` | 是否成功（布尔） |
| `command` | 实际执行的参数数组 |
| `输出` | 输出文件绝对路径（成功时） |
| `大小` | 输出文件字节数（成功时） |

`$ffmpeg.封面$` 例外：成功直接返回图片字节，失败 `$报错$` 抛错。

## 配置

| 函数 | 说明 |
| --- | --- |
| `$ffmpeg.设置程序 路径$` | ffmpeg 可执行文件，空则回到内置程序（没有内置时回退 `ffmpeg`） |
| `$ffmpeg.设置探测 路径$` | ffprobe 可执行文件，空则回到内置程序（没有内置时回退 `ffprobe`） |
| `$ffmpeg.设置超时 毫秒$` | 默认超时，0 不限 |
| `$ffmpeg.配置$` | 返回 `{程序, 探测, 超时}` |
| `$ffmpeg.可用$` | 能否跑 `-version` |
| `$ffmpeg.版本$` | `-version` 原始输出（多行） |

## 路径

- 空值原样；以 `/` 开头或盘符开头视为绝对路径；其余按数据目录（`$租户目录$`）拼成绝对路径。
- 路径里尽量用 `/`；含空格时调用处要套双引号。
- 输出文件的父目录会自动创建（只识别 `/` 分隔）。

## 注意

- 沙箱启用时进程执行默认被拒绝，需 `$执行器.设置进程执行 true$`。
- 转码 / 拼接 / 动图默认重新编码；`去除音频` 用 `-c:v copy`。
- 处理大文件时给选项加 `超时`（毫秒），默认 0 不限。

## 许可

MIT，详见 [LICENSE](LICENSE)；内置 FFmpeg 二进制遵循 GPLv3，见 `资源/bin/LICENSE`。

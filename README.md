# ChipShelf

个人芯片与发票管理工具。可批量导入 PDF 手册、查看参数原文、增减库存、识别发票和下载备份。程序与数据库在安装设备上运行，浏览器负责访问。

**[下载 v1.0.001](../../releases/tag/v1.0.001)** · [所有版本](../../releases)

### Windows 10 / 11 x64

下载 `ChipShelf-Windows-x64-Setup.exe`，运行后选择空目录与识别设备。首次使用可选 CPU，安装时会进行识别自检。设置窗口可收进系统托盘，右键托盘图标可退出服务。安装程序未作数字签名，可用发布页提供的 SHA-256 核对文件。

### Linux

普通电脑一般选 `x86_64`，64 位 ARM 开发板一般选 `aarch64`。在终端运行下列命令查看架构和 Python 版本。

```sh
uname -m
python3 -V
```

| Python | x86_64 | aarch64 |
| --- | --- | --- |
| 3.10 | x86_64-cp310 | aarch64-cp310 |
| 3.11 | x86_64-cp311 | aarch64-cp311 |
| 3.12 | x86_64-cp312 | aarch64-cp312 |

选择文件名包含对应组合的安装包。需要标准 CPython 和 glibc 2.35 或更新版本。以 64 位 ARM、Python 3.11 为例，在下载目录运行

```sh
python3.11 -I ChipShelf-Linux-aarch64-cp311.pyz
```

按提示选择目录、识别设备和访问端口。首次安装需要联网下载第三方依赖。安装完成后，在安装目录执行 `./start.sh start` 启动，`./start.sh status` 查看状态，`./start.sh stop` 停止服务。硬件加速需要匹配的驱动或运行库，RK3588 使用 NPU 时需另备兼容模型。

### 数据与升级

- 建议先使用默认的本机访问。需要从其他设备访问时，请限制在可信网络内，可连接服务的设备能够修改库中数据。
- 旧版本升级前先在设置里下载备份。新版本安装到空目录，启动后从设置恢复备份，核对芯片、手册和发票。
- 安装包校验文件为 `SHA256SUMS.txt`。Windows 可用 `Get-FileHash`，Linux 可用 `sha256sum` 核对。
- 本仓库用于发布安装包和安装说明。GitHub 自动生成的 Source code 压缩包仅含下载仓库文档及预览素材。应用后端以编译模块分发，浏览器所需的前端资源随应用提供。第三方组件按各自许可证分发，相关声明随组件提供。

## 从安装到第一次导入

| ① 选择安装目录和识别设备 | ② 设置访问范围和端口 |
| :--- | :--- |
| ![选择 CPU、显卡或 NPU](preview/01-device.png) | ![选择访问范围和监听端口](preview/02-access.png) |

### ③ 启动服务，调整外观

安装完成后打开桌面设置，可以调整玻璃强度、圆角和背景。点「收起到托盘」让服务继续运行。

<img src="preview/03-settings.png" alt="桌面设置与托盘入口" width="490">

### ④ 批量导入手册，核对识别结果

左侧查看导入队列，中间对照原文，右侧核对型号与参数后再确认入库。

[![批量导入和核对手册](preview/04-import.webp)](https://github.com/TaurusTau120099/ChipShelf-Releases/releases/download/v1.0.001/04-import.mp4)

[观看高清录屏 · 15 秒](https://github.com/TaurusTau120099/ChipShelf-Releases/releases/download/v1.0.001/04-import.mp4)

### ⑤ 按分类浏览芯片

在左侧切换分类，按型号和参数筛选芯片，直接在列表中调整库存。

[![浏览和筛选芯片](preview/05-browse.webp)](https://github.com/TaurusTau120099/ChipShelf-Releases/releases/download/v1.0.001/05-browse.mp4)

[观看高清录屏 · 20 秒](https://github.com/TaurusTau120099/ChipShelf-Releases/releases/download/v1.0.001/05-browse.mp4)

### ⑥ 管理发票

批量导入后逐张核对。按报销状态筛选，可查看不同状态的价税合计。

![发票金额汇总与筛选](preview/06-invoices.png)

### ⑦ 查看操作日志

「回滚到此前」会撤销所选操作及其后续改动，确认前请先核对时间。

![操作日志与回滚入口](preview/07-log.png)

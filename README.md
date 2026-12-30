# Rufus-fz-Linux-Ubuntu26.04-
# Rufus Linux 简体中文版 

Rufus Linux 是一个受 Rufus 启发的独立 Linux 移植版，用于检查、格式化和写入可启动映像到 U 盘等可移动介质。

> **警告**：写入或格式化设备会永久销毁该设备上的全部数据。请务必确认目标设备，重要数据请提前备份。

## 版本说明

- 基于上游 [NitroDiesel/rufus-linux](https://github.com/NitroDiesel/rufus-linux) **v1.0.1** 源码构建，遵循 GPL-3.0-or-later 许可证。
- **简体中文化**：完整翻译界面、菜单、对话框、Windows 用户体验（WUE）选项、状态与日志提示、确认对话框、文件选择器、桌面入口及 AppStream 元数据；保留 FAT32、NTFS、exFAT、UEFI、BIOS、GPT、MBR 等通用技术术语。
- **优化**：使用 `opt-level = "s"` + LTO + 单代码生成单元 + panic=abort + 彻底剥离符号的发布配置，在保持功能与安全模型不变的前提下缩减体积；同时补充了中文桌面入口与图标缓存刷新脚本。
- 仅包含上游 AppImage 中已有的桌面程序与资源，**不含**任何特权助手或 polkit 策略；写入仍通过系统 `udisks2` 服务完成，安全模型与上游一致。

## 安装

### 方式一：.deb 安装包（Debian / Ubuntu 及其衍生版）

```bash
sudo apt install ./rufus-linux_1.0.1-1zhcn1_amd64.deb
```

或：

```bash
sudo dpkg -i rufus-linux_1.0.1-1zhcn1_amd64.deb
sudo apt -f install   # 如有缺失依赖时自动补齐
```

安装后可在应用菜单中搜索 “Rufus Linux”，或在终端执行 `rufus-linux`。

卸载：

```bash
sudo apt remove rufus-linux
```

### 方式二：压缩包（免安装，适用于任意 x86_64 Linux 发行版）

```bash
tar -xJf rufus-linux-1.0.1-zh_CN-x86_64.tar.xz
cd rufus-linux-1.0.1-zh_CN-x86_64
./install.sh          # 安装到当前用户（~/.local），无需 root
```

也可以直接运行目录中的 `./rufus-linux`，或执行 `sudo ./install.sh --system` 安装到系统目录 `/usr/local`（附带卸载脚本 `uninstall.sh`）。

## 运行依赖

- 基础库：`libc6`、`libgcc-s1`
- 写入服务：`udisks2`（必需，用于通过系统磁盘服务写入与格式化）
- 图形环境：Wayland 或 X11 桌面会话（X11 需要 `libxkbcommon`、`libX11`、`libxcb`、`libEGL`/`libGL` 等常规桌面库，主流桌面发行版均已自带）
- 中文字体：建议安装 `fonts-noto-cjk` 或 `fonts-wqy-microhei`，否则中文可能显示为方框
- 其他可选组件（按功能需要）：`qemu-utils`（qemu-nbd/nbdinfo/nbdcopy，用于 VHD/VHDX）、`e2fsprogs`（badblocks 坏块检测）、`pkexec`（原生助手授权）

## 使用提示

1. 插入 U 盘，在“设备”下拉框选择目标设备。
2. 在“引导选择”处选择“磁盘或 ISO 映像”，点击“选择…”挑选 ISO/IMG/VHD 等映像。
3. 按需调整“分区类型”“目标系统”“文件系统”“簇大小”“卷标”等选项。
4. 点击“写入映像”（或“格式化设备”），确认目标设备后开始。
5. 写入 Windows 10/11 安装盘时，会弹出“Windows 用户体验”对话框，可按需勾选跳过 TPM/安全启动/内存检查、跳过在线账户、创建本地账户等选项。
6. “高级”按钮可展开“专家选项”；“校验和”可计算映像的 MD5/SHA-1/SHA-256/SHA-512；“日志”可查看详细操作记录。

## 已知限制（与上游一致）

- Linux 上没有安全可靠的 ReFS 格式化实现，ReFS 创建不可用。
- 非 ISOHybrid 的普通 Linux ISO 文件复制启动盘、FreeDOS、Windows To Go 暂未实现。
- 仅支持 x86_64 架构。

## 许可证与来源

本项目基于上游 Rufus Linux v1.0.1 修改（界面简体中文化与发布优化），原项目及本修改版均以 **GNU General Public License v3.0 or later** 发布。原始版权归 Rufus Linux contributors 所有；完整许可证见 `LICENSE.txt`，第三方组件声明见 `THIRD_PARTY.md`。图标资源遵循 `ICON-LICENSE.txt`。

“Rufus”仅用于说明本项目所基于的独立移植版，与上游 Rufus 项目及其维护者无隶属关系。

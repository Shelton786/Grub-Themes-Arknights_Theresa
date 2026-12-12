# Grub-Themes-Arknights_Theresa

由 Booker786 制作的明日方舟·特蕾西娅 GRUB 主题。

> “我会陪在阿米娅身边，也会陪着罗德岛的大家，虽然这也算不上对过去时光的补偿……博士，我不是PRTS那样的程序哦，你看，虽然这个身体没有温度，可我也是会笑的。”

- 演示视频：https://www.bilibili.com/video/BV1t3i6YsEtz
- 测试环境：NIXOS26.11、1080P 虚拟机（GRUB 2，UEFI）

## 效果展示

![1080P 虚拟机下测试](https://github.com/Shelton786/Grub-Themes-Arknights_Theresa/blob/main/展示图/Grub-Themes-Arknights_Theresa_Demo_02.png)

## 下载

方式一：从 Releases 下载打包好的主题（推荐）

- 打开本仓库的 [Releases 页面](https://github.com/Shelton786/Grub-Themes-Arknights_Theresa/releases)，下载最新的 `Arknights_Theresa` 压缩包。
- 下载后解压，得到 `Arknights_Theresa/` 目录（内含 `theme.txt`、`background.png`、`icons/`、`*.pf2` 字体等）。

方式二：克隆仓库

```bash
git clone https://github.com/Shelton786/Grub-Themes-Arknights_Theresa.git
cd Grub-Themes-Arknights_Theresa
```

主题本体就在仓库的 `Arknights_Theresa/` 目录中。

## 使用教程

> 以 **NixOS** 为例；其他发行版的通用步骤见后文。

GRUB 主题本质上是一组图片 + 字体 + `theme.txt` 配置文件，需要放到 GRUB 能读取的位置（通常在 `/boot` 下），再让 GRUB 加载它。

### 第 1 步：放置主题文件

在 `/boot` 下创建一个目录（例如 `/boot/grub/themes/`），把整个 `Arknights_Theresa/` 目录放进去，最终结构如下：

```
/boot/grub/themes/Arknights_Theresa/
├── theme.txt
├── background.png
├── mojangles_regular_16.pf2
├── msyh.pf2
├── select_c.png
├── select_e.png
├── select_w.png
└── icons/
    ├── nixos.png
    ├── windows.png
    ├── ubuntu.png
    └── ...（各发行版图标）
```

```bash
sudo mkdir -p /boot/grub/themes
sudo cp -r Arknights_Theresa /boot/grub/themes/
```

> 注意：请保留 `theme.txt` 与图片、字体、图标的相对目录结构，不要只拷贝单个文件。

### 第 2 步：让 GRUB 加载主题

#### NixOS（推荐做法）

在 `/etc/nixos/configuration.nix` 中通过 `boot.loader.grub.theme` 配置主题。注意：该选项接受的是**主题目录路径**（NixOS 会自动追加 `theme.txt`），不是 `theme.txt` 文件本身：

```nix
{
  boot.loader.grub = {
    enable = true;
    device = "/dev/sda";          # 按你的实际磁盘修改，UEFI 机器可用 "nodev"
    efiSupport = true;            # UEFI 系统需要开启
    theme = "/boot/grub/themes/Arknights_Theresa";  # 指向目录
  };
}
```

然后重建并切换系统：

```bash
sudo nixos-rebuild switch
```

> 说明：`boot.loader.grub.theme` 类型是 `null 或 路径`，官方示例为 `<pkgs>/grub/themes/breeze` 这类**目录**。NixOS 重建时可能会重新生成 `/boot/grub`，若主题文件被清理，可把主题目录放到 `/boot` 之外的稳定位置（如 `/etc/grub-themes/`），并在 `theme` 中写该目录路径；或每次重建后重新拷贝。若主题路径包含一个单独的 `theme.txt`（即路径写到文件），GRUB 会报 `//theme/theme.txt not found`。

#### 其他 Linux 发行版（通用）

1. 把主题放到 `/boot/grub/themes/Arknights_Theresa/`（目录结构同上）。
2. 编辑 `/etc/default/grub`，设置 `GRUB_THEME`：

   ```bash
   GRUB_THEME="/boot/grub/themes/Arknights_Theresa/theme.txt"
   ```

3. 重新生成 GRUB 配置：

   ```bash
   # Debian / Ubuntu
   sudo update-grub

   # Arch / Fedora / 其他
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   # Fedora 也可能是：
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   ```

4. 重启查看效果。

## 常见问题

- **重启后没生效？** 确认 `theme.txt` 路径正确、`grub.cfg` 已重新生成，且主题文件在 `/boot` 所在分区可见（UEFI 下注意 ESP 分区挂载）。
- **出现 `file not found` 或背景/字体缺失？** 检查是否完整拷贝了 `background.png`、字体 `*.pf2` 和 `icons/` 目录，路径区分大小写。
- **NixOS 重建后主题丢失？** 见上文 NixOS 小节关于稳定存放位置的说明。
- **想卸载主题？** 移除配置中的 `theme`/`GRUB_THEME` 设置，重新生成 GRUB 配置，再删除主题目录即可。

## 许可

本项目使用GPL-3.0 license，许可证见 [`LICENSE`](LICENSE)。主题素材仅供个人学习与使用。

---

作者：Booker786 — https://space.bilibili.com/113589678

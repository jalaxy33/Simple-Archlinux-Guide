# 添加archlinuxcn仓库

[archlinuxcn](https://www.archlinuxcn.org/) 仓库包含了很多好用的软件包。

1. 编辑 pacman 配置文件

   ```sh
   sudo vim /etc/pacman.conf
   ```

   在底部写入：

   ```text
   [archlinuxcn]
   Server = https://mirrors.ustc.edu.cn/archlinuxcn/$arch
   Server = https://mirrors.tuna.tsinghua.edu.cn/archlinuxcn/$arch
   ```

   这两个是国内源，如果你在海外也可以直接用官方源：

   ```text
   [archlinuxcn]
   Server = https://repo.archlinuxcn.org/$arch
   ```

2. 同步数据库并安装 archlinuxcn 密钥

   ```sh
   sudo pacman -Sy archlinuxcn-keyring
   sudo pacman -Syu
   ```

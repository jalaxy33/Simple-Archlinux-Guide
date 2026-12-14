# btrfs快照

> 参考资料：[快照和系统维护 - ShorinArchWiki](https://github.com/SHORiN-KiWATA/Shorin-ArchLinux-Guide/blob/main/wiki/archlinux/快照和系统维护.md)

快照是 btrfs 的核心功能和杀手级特性，有了快照，就可以在你尝试新东西前保存系统状态，方便试完后回档，也可以定时创建快照以防某天系统突然挂掉。

**前提条件**：已经完成[系统安装](./手动安装ArchLinux.md)且配置了 [btrfs 分区](./btrfs分区格式化与挂载.md)

## 安装 snapper

snapper 是 OpenSUSE 开发的快照软件

1. 安装：

    ```sh
    sudo pacman -S snapper btrfs-assistant grub-btrfs inotify-tools
    ```

    <details>
    <summary>解释</summary>

    - `snapper` 是主程序
    - `btrfs-assistant` 是 GUI 界面
    - `grub-btrfs` 和 `inotify-tools` 在创建快照的时候自动在 GRUB 菜单里添加快照启动项
    - 可选：`snap-pac` 利用钩子在进行 pacman 命令的时候自动创建快照。

    </details>

2. 重启后用新的 initramfs 进入系统

    ```sh
    sudo reboot
    ```

3. 激活快照启动项服务

    ```sh
    sudo systemctl enable --now grub-btrfsd
    ```

   > 注：如果你是通过 `/efi/grub/grub.cfg` 存根读取 `/boot/grub/grub.cfg` 的方式配置的 GRUB 引导，需要进行额外操作，看[这个教程](https://github.com/SHORiN-KiWATA/Shorin-ArchLinux-Guide/blob/main/wiki/archlinux/附录.md#grub-在-btrfs-文件系统的存根配置方法)。

## 配置快照

1. 创建快照配置

    ```sh
    sudo snapper -c root create-config /
    sudo snapper -c home create-config /home
    ```

   这两条命令分别为 `/` 和 `/home` 目录创建了名为 `root` 和 `home` 的快照配置，分别对应 root 子卷和 home 子卷。

2. 可选：查看当前快照配置

    ```sh
    # 看 root 配置
    sudo snapper -c root get-config
    
    # 看 home 配置
    sudo snapper -c home get-config
    ```

3. 设置合理的快照策略

   一种方式是用 `set-config <配置项>` 逐个设置，但是一个个调略繁琐，建议直接编辑配置文件。

    ```sh
    # 修改 root 配置
    sudo vim /etc/snapper/configs/root

    # 修改 home 配置
    sudo vim /etc/snapper/configs/home
    ```

   以下是我的推荐配置，对两个配置文件做同样的修改：

    - `ALLOW_GROUPS="wheel"` 允许 wheel 组的用户无须 sudo 就可以操作快照。
    - `NUMBER_LIMIT="10"` 设置最多保存 10 个快照，超出后会按照时间顺序删除旧快照。

   如果不需要时间线快照（定时备份），可以设置关闭（我的习惯，手动创建快照）：

    - `TIMELINE_CREATE=no`

   如果需要时间线快照：

    - `TIMELINE_LIMIT_HOURLY="3"` 每隔一小时创建的快照保存 3 个。
    - `TIMELINE_LIMIT_DAILY="1"` 每日快照保存 1 个。
    - 其他的 `TIMELINE_LIMIT` 数量都设置为 0。这样就仅保存三个小时前的状态和昨天的状态。

4. 可选：开启按时间自动创建快照和自动清理（需要的开，我一般不开）：

    ```sh
    sudo systemctl enable --now snapper-timeline.timer
    sudo systemctl enable --now snapper-cleanup.timer
    ```

## 创建快照

1. 首次创建快照

    ```sh
    snapper -c root create -d "before desktop"
    snapper -c home create -d "before desktop"
    ```

   > `create` 创建快照，`-d (description)` 添加自定义描述。

2. 如果用的是 GRUB 引导，至少运行一次 `grub-mkconfig` 生成 GRUB 菜单入口

    ```sh
    sudo grub-mkconfig -o /boot/grub/grub.cfg
    ```

   现在你学会了快照的创建方法，后续阅读时自行判断要不要创建快照。

## 回档方法

### 方法一：btrfs-assistant 命令行

1. 切换至 root

    ```sh
    su -
    ```

2. 确认要使用的快照的 **snapper 序号**（返回结果首列）

    ```sh
    snapper -c root list
    snapper -c home list
    ```

   可以用 `grep` 筛选快照

    ```sh
    snapper -c root list | grep "Before"
    ```

3. 确认 snapper 序号对应的 **btrfs-assistant 序号**

    ```sh
    btrfs-assistant -l
    ```

   这两个序号不一样，第三列是 snapper 序号，这条命令返回结果的第一列才是我们要的 btrfs-assistant 序号

4. 根据 btrfs-assistant 序号回档。

   假设 root 的序号是 1，home 的序号是 11：

    ```sh
    btrfs-assistant -r 1
    btrfs-assistant -r 11
    ```

   同时回档 root 和 home

### 方法二：btrfs-assistant 图形界面

此时可能还没装桌面环境，可以后续再回来看。

1. 创建配置

   打开 btrfs assistant，切换到 snapper settings 页面。我们创建子卷的时候至少创建了一个 `@` 子卷和一个 `@home` 子卷，所以需要两个 config（配置）。分别叫 root （路径选 `/`）和 home（路径选 `/home`）。

   其他按需设置，设置完记得点 apply

2. 创建快照

   到 snapper 页面，select config 选择配置，要创建 root 子卷的快照就选择刚刚创建的名为 root 的配置。点击 new 创建快照，description 是快照的自定义文字描述（注释）。

   > 因为 @ 子卷和 @home 子卷在创建的时候是平级的，所以虽然 root 目录包含了 home 目录，但是创建 `@` 子卷的快照时不会包含 `@home` 子卷里的内容。这样的子卷布局叫作**扁平布局**。因此，需要分别创建 @ 和 @home 的快照，然后分别恢复。

3. 使用快照进行恢复

   snapper 页面 --> Browse/restore 页面

   select target 选择想恢复的子卷，再选择想使用的快照，点击 restore，此时会自动帮你创建一个额外的子卷用来备份当前的数据然后弹出一个确认窗口让你填写这个子卷的名字（可以空着不填写）。

### 方法三：GRUB 快照启动项

通常在系统完全无法正常登入时使用，进入后用 btrfs-assistant 回档，GUI 或者命令行都可以，方法同上。

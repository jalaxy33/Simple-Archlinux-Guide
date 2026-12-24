# 使用 Easytier 组建虚拟局域网

> 参考：[虚拟局域网 - Shorin-ArchLinux-Guide](https://github.com/SHORiN-KiWATA/Shorin-ArchLinux-Guide/blob/main/wiki/archlinux/虚拟局域网.md)

[EasyTier](https://github.com/EasyTier/EasyTier) 是一款开源、去中心化的异地组网工具，无需公网 IP 即可将 Arch Linux 与其他设备组成虚拟局域网。

下文统一使用静态网段 `10.144.144.0/24`（位于 `10.0.0.0/8` 内，避开常见局域网且不易与代理 TUN 冲突）：主 Arch 机固定 `10.144.144.1`，其他设备依次分配 `.2`、`.20`、`.21`、`.100` 等不重复地址。

## 1. Arch 主机配置【必须】

1. **【必须】** 安装 EasyTier：

   ```sh
   sudo pacman -S --needed easytier
   ```

2. **【必须】** 准备网络名称与密钥（妥善保存，所有接入设备需填一致）：
   - `network_name`：可自定义（公共节点下建议带独特后缀防重名），也可随机生成：

     ```sh
     echo "network_name = mesh-$(openssl rand -hex 6)"
     ```

   - `network_secret`：负责认证与加密，建议随机生成：

     ```sh
     echo "network_secret = $(openssl rand -hex 16)"
     ```

3. **【必须】** 编辑 `/etc/easytier/config.toml`：

   ```sh
   sudo vim /etc/easytier/config.toml
   ```

   复制[这个配置文件](../assets/easytier.toml)的内容，把 `<hostname>`、`<network_name>` 和 `<network_secret>` 替换为你的值，然后收紧权限（内置服务以 `easytier` 用户运行）：

   ```sh
   sudo chown root:easytier /etc/easytier/config.toml
   sudo chmod 640 /etc/easytier/config.toml
   ```

4. **【必须】** 启动服务并验证（仅本次启动用 `start`，需要开机自启【可选】用 `enable --now`）：

   ```sh
   # 仅本次启动
   sudo systemctl start easytier
   # 如需开机自启【可选】
   # sudo systemctl enable --now easytier

   ip -br a show easytier0
   easytier-cli connector   # 预期 status: Connected
   easytier-cli peer        # 查看中转节点与对端设备
   ```

> 注：参考配置使用国内 IP 与 `.cn` 中转节点，配合 mihomo / clash 等代理时默认走直连；若自行替换为非 `.cn` 域名节点，需在代理规则中放行直连。

## 2. 其他设备接入【必须】

所有设备统一填入以下 4 项参数（与主机 `/etc/easytier/config.toml` 一致，客户端选 `2.6.x` 版本）：

- **网络名称 / 密钥**：`<network_name>` / `<network_secret>`
- **中转节点（手动服务器）**：`tcp://47.102.253.17:33355`、`tcp://183.230.36.171:11010`、`wss://et.chinokou.cn`
- **唯一静态 IPv4**：关闭 DHCP，分配 `10.144.144.0/24` 内不重复地址（默认 `/24`）
- **默认选项**：保持加密开启；**不**开启子网代理和出口节点

> 备注：
>
> - **iOS**：暂无原生 EasyTier 客户端；需在有公网 IP 的节点启用 WireGuard VPN Portal（`--vpn-portal`），或改用 Tailscale。
> - **统一验证**：新设备执行 `ping 10.144.144.1`；主机执行 `easytier-cli peer` 确认新设备在线（`p2p` 为直连，`relay` 为中转）。

<details>
<summary><h3>Windows（GUI）</h3></summary>

1. 从 GitHub `EasyTier/EasyTier` Releases 下载 `2.6.x` 的 `easytier-gui_*_x64-setup.exe` 并安装。

2. **以管理员身份运行** EasyTier GUI（用于创建虚拟网卡）→ 新建网络 → 选手动服务器，填入上面 4 项参数（如 `10.144.144.20`）。

3. 点击启动，PowerShell 验证连通：

   ```powershell
   ping 10.144.144.1
   ```

</details>

<details>
<summary><h3>Linux（服务）</h3></summary>

1. 安装（Arch）：

   ```sh
   sudo pacman -S --needed easytier
   ```

   其他发行版从 Releases 下载 `easytier-linux-x86_64` 解压。

2. 复制[参考配置](../assets/easytier.toml)，修改 `hostname` 和唯一 `ipv4`（如 `10.144.144.2/24`），填入网络名与密钥。

3. 启动：
   - Arch（systemd 服务；仅本次启动用 `start`，需开机自启【可选】用 `enable --now`）：

     ```sh
     sudo chown root:easytier /etc/easytier/config.toml
     sudo chmod 640 /etc/easytier/config.toml
     sudo systemctl start easytier
     # 如需开机自启【可选】：sudo systemctl enable --now easytier
     ```

   - 临时运行：

     ```sh
     sudo easytier-core -c ./config.toml
     ```

4. 验证连通：

   ```sh
   ping 10.144.144.1
   ```

</details>

<details>
<summary><h3>macOS（GUI）</h3></summary>

1. 从 Releases 下载 `2.6.x` 的 `easytier-gui_*_aarch64.dmg`（Apple Silicon）或 `x64.dmg`。

2. 打开并授予管理员权限（创建 `utun` 网卡需要）→ 新建网络 → 填入上述 4 项参数（如 `10.144.144.21`）。

3. 启动后在终端验证连通：

   ```sh
   ping 10.144.144.1
   ```

</details>

<details>
<summary><h3>Android（APK）</h3></summary>

1. 从 Releases 下载 `2.6.x` 的 `.apk` 安装。
2. 新建网络填入上述 4 项参数（如 `10.144.144.100`）→ 启动并同意创建系统 VPN。
3. *注意*：Android 同时仅允许一个 VPN 生效，开启 EasyTier 会断开手机上的代理 VPN。

</details>

## 3. 常用操作与可选配置【可选】

- **【可选】SSH 与端口转发**：先在主机上完成 [SSH 配置与使用](../日常使用/ssh配置.md)。

  ```sh
  # 登录主机
  ssh -p <ssh_port> <user>@10.144.144.1

  # 转发主机仅监听 127.0.0.1 的本地服务
  ssh -p <ssh_port> -N -L <本地端口>:127.0.0.1:<远端端口> <user>@10.144.144.1
  ```

  配置好 `~/.ssh/authorized_keys` 公钥登录后，建议在 `/etc/ssh/sshd_config.d/99-key-only.conf` 中设置 `PasswordAuthentication no` 关闭密码登录。

- **【可选】远程桌面**：见[远程桌面](../日常使用/remote远程桌面.md)，客户端地址填 `10.144.144.1` 即可。

- **【可选；启用防火墙时必须】放行虚拟网卡**：如启用了 [nftables 防火墙](../日常使用/防火墙/nftables防火墙.md)，在 `/etc/nftables.conf` 的 `chain input` 中添加：

  ```nft
  iifname "easytier0" accept
  ```

- **【可选；无人值守主机建议】禁止自动休眠**：在桌面电源设置中关闭空闲挂起，或执行：

  ```sh
  sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
  ```

  恢复挂起时把 `mask` 改为 `unmask`。

<details>
<summary><h3>【可选】自建私有中转节点（有国内 VPS 时）</h3></summary>

社区公共节点有变动或下线风险，若自有国内 VPS，可在 VPS 上以私有模式运行中转（仅放行密钥匹配的设备，开放 TCP/UDP `11010` 端口）：

```sh
easytier-core --no-tun --private-mode true \
  --network-name "<network_name>" \
  --network-secret "<network_secret>" \
  -l tcp://0.0.0.0:11010 -l udp://0.0.0.0:11010
```

随后把各设备配置中的 `[[peer]].uri` 替换为 `tcp://<vps-ip>:11010` 即可。

</details>

## 4. 排错与卸载

### 常用排查

- 查看连接与路由详情：`easytier-cli route`、`easytier-cli node`。
- 报错 `TunError`：检查 `/dev/net/tun` 是否存在，执行 `sudo modprobe tun`。
- 报错 `Address already in use`：`11010` 端口被占用，修改配置中的 `listeners` 端口。
- `easytier-cli` 连接 `127.0.0.1:15888` 被拒：执行 `journalctl -u easytier -n 30 --no-pager` 查原因（常见为配置中残留空的 `instance_id = ""`）。

### 停用与卸载

- 仅停用并取消开机自启（保留配置）：

  ```sh
  sudo systemctl disable --now easytier
  ```

- 彻底卸载并删除配置：

  ```sh
  sudo systemctl disable --now easytier
  sudo pacman -Rns easytier
  sudo rm -rf /etc/easytier /var/lib/easytier
  ```

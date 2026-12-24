# SSH 配置与使用

## 配置sshd服务

如果需要让其他设备通过 SSH 连接到本机，需要配置 SSH 服务。

1. 安装 `openssh`：

   ```sh
   sudo pacman -S --needed openssh
   ```

2. 编辑 SSH 配置文件：

   ```sh
   sudo vim /etc/ssh/sshd_config
   ```

   ```text
   # 取消下面几行的注释
   AllowAgentForwarding yes
   AllowTcpForwarding yes
   TCPKeppAlive yes
   PasswordAuthentication yes

   # 出于安全考虑，最好不要允许远程登录 root
   # 如果需要，取消下面的注释，并将值改为yes
   #PermitRootLogin yes
   ```

3. 启动 SSH 服务，并设为开机启动：

   ```sh
   sudo systemctl enable --now sshd
   ```

4. （可选）开启 linger，防止 ssh 断开后用户会话被回收

   > 用途：防止退出 ssh 或闲置时，用户级 `systemd --user` 实例被终止

    ```sh
    sudo loginctl enable-linger $(whoami)
    ```

   查看状态：

    ```sh
    loginctl show-user $(whoami) | grep -E "Linger|State"
    ```

   应该返回 `Linger=yes`


## 使用技巧

### 本地端口转发（`-N -L`）

将远端仅监听 `127.0.0.1` 的端口映射到本地：

```sh
ssh -N -L <本地端口>:127.0.0.1:<远端端口> <user>@<远端主机>
```

- `-N`：不执行远端命令，仅建立端口转发。
- `-L`：将本地端口转发到远端指定地址和端口。
- 追加 `-f` 可转入后台运行。

例如将远端 `8080` 映射到本地 `8080`，然后访问 `http://127.0.0.1:8080`：

```sh
ssh -N -L 8080:127.0.0.1:8080 <user>@10.144.144.1
```

> 远端 sshd 需开启 `AllowTcpForwarding yes`。

### 免密登录

```sh
ssh-keygen -t ed25519
ssh-copy-id -p <端口> <user>@<主机>
```

确保 `~/.ssh` 权限为 `700`，`authorized_keys` 为 `600`。

### 简化连接（`~/.ssh/config`）

```text
Host arch
    HostName 10.144.144.1
    User <user>
    Port <端口>
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

之后直接执行 `ssh arch`；`ServerAliveInterval` 可减少空闲断线。

### 固定端口转发

在 `~/.ssh/config` 中配置：

```text
Host arch-db
    HostName 10.144.144.1
    User <user>
    LocalForward 5432 127.0.0.1:5432
```

之后执行 `ssh -N arch-db` 即可，无需每次手写 `-L`。

### 反向端口转发（`-R`）

将本机端口暴露给远端：

```sh
ssh -N -R 8080:127.0.0.1:8080 <user>@<远端主机>
```

连接后，远端访问 `127.0.0.1:8080` 即可访问本机服务。

### 动态代理（`-D`）

```sh
ssh -N -D 1080 <user>@<主机>
```

在本机 `127.0.0.1:1080` 提供 SOCKS5 代理。

### 跳板机（`-J`）

```sh
ssh -J <user>@<跳板机> <user>@<目标机>
```

多级跳转可写成 `-J user@host1,user@host2`。

### 远程执行命令

```sh
ssh arch 'systemctl status sshd'
ssh -t arch 'sudo journalctl -u sshd -n 50'
```

`-t` 用于需要交互输入或 `sudo` 的场景。

### 同步文件（`rsync`）

```sh
rsync -avhP -e 'ssh -p <端口>' ./dir/ arch:/path/
```

通过 SSH 增量同步文件，适合备份和批量传输。

### 服务端安全加固

配置好免密登录后，可在 `/etc/ssh/sshd_config` 中设置：

```text
PasswordAuthentication no
PermitRootLogin no
```

修改后先校验再重载，避免把自己锁在外面：

```sh
sudo sshd -t
sudo systemctl reload sshd
```

### 保持长会话

长时间任务建议在 `tmux` 中执行，避免 SSH 断线导致任务中断；网络不稳定时可使用 `mosh`。

### 排错

```sh
ssh -vvv arch
sudo journalctl -u sshd -n 50 --no-pager
ss -tlnp
```

先确认是端口或防火墙问题、认证失败，还是转发被禁用。

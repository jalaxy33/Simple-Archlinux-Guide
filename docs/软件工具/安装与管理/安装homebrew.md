# 安装 homebrew

[homebrew](https://brew.sh/) 为很多软件提供了跨发行版的安装管理方式，也是 MacOS 事实上的包管理系统。在 Linux 上，brew 会创建一个具有 sudo 权限的 `linuxbrew` 用户，并将软件安装到该用户目录下，若要使用由 brew 安装的软件，需要先激活 brew 或通过软链接到相应路径。

**不推荐在 archlinux 上使用的原因**：

1. 绝大部分软件都可以通过前几种方式安装
2. 只有安装 brew 的用户具有 `/home/linuxbrew` 的写权限，只有该用户具有管理软件的权限，不适合多用户场景

## 安装方法

### 1. 使用国内源

国内用户先设置环境变量，使用国内源（下面是中科大源）：

- bash/zsh

  ```sh
  export HOMEBREW_BREW_GIT_REMOTE="https://mirrors.ustc.edu.cn/brew.git"
  export HOMEBREW_BOTTLE_DOMAIN="https://mirrors.ustc.edu.cn/homebrew-bottles"
  export HOMEBREW_API_DOMAIN="https://mirrors.ustc.edu.cn/homebrew-bottles/api"
  ```

- fish

  ```fish
  set -x HOMEBREW_BREW_GIT_REMOTE "https://mirrors.ustc.edu.cn/brew.git"
  set -x HOMEBREW_BOTTLE_DOMAIN "https://mirrors.ustc.edu.cn/homebrew-bottles"
  set -x HOMEBREW_API_DOMAIN "https://mirrors.ustc.edu.cn/homebrew-bottles/api"
  ```

这些环境变量在以后安装更新软件时也能用到，推荐将环境变量写入 shell 的配置文件，写入后保存并重启 shell。

### 2. 安装brew

国内用户在设置好国内源后，使用中科大的安装脚本安装 homebrew：

```sh
/bin/bash -c "$(curl -fsSL https://mirrors.ustc.edu.cn/misc/brew-install.sh)"
```

>海外用户可以直接用官方安装脚本：
>
>```sh
>/bin/bash -c "$(curl -fsSL https://github.com/Homebrew/install/raw/HEAD/install.sh)"
>```

### 3. 激活brew

- 激活命令：

    ```sh
    eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
    ```

  可以将这个命令添加到所使用 shell 的配置文件中，如 `~/.bashrc`，`~/.zshrc`，`~/.config/fish/config.fish`，重启 shell。

- 然后就可以使用 brew 命令了：

    ```sh
    brew
    ```

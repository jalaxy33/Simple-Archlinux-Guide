# 使用 appimage

appimage 和 flatpak 类似，也是所有发行版通用的打包方式，可以理解为免安装便携版，下载后可以直接执行。

## appimage来源

- 软件官网
- [appimagehub](https://www.appimagehub.com/browse?ord=latest) 这个网址有很多有趣的 appimage 应用，有兴趣的可以搜索玩玩看

## 使用方法

### 直接执行

需要安装 `fuse3` 和 `fuse2` ，通常已经安装好了。文件下载下来之后右键属性设置可执行权限之后即可运行，或者使用命令：

```bash
chmod +x ~/path/to/files.appimage
```

感兴趣的可以使用这条命令把 appimage 解压出来看看里面都有什么：

```bash
/path/to/files.appimgae --appimage-extract
```

会出现一个 `squashfs-root` 文件夹，里面就是解压出来的文件。

### 把appimage集成到系统

#### 方法一：gearlever（推荐）

- flathub下载

  ```bash
  flatpak install flathub it.mijorus.gearlever
  ```

- 或者 aur 下载

  ```bash
  paru -S gearlever
  ```

由于 appimage 的安装涉及到解压和打包，所以用 `gearlever` 打开较大的appimage会有一点慢，稍等一会就会出现启动或者集成到系统的选项了。卸载也是用这个软件。

#### 方法二：appimagelauncher

  ```bash
  paru -S appimagelauncher
  ```

- **安装appimage**

  安装后启动 appimage 时会弹出 `appimagelauncher` 的窗口，第一次启动会让你设置安装路径，然后让你选择运行一次还是集成到系统（有时候会安装失败或者安装之后无法运行）。

- **卸载appimage**

  右键快捷方式，点击 "remove appimage from system"，或者手动删除 `~/.local/share/Applications` 下的 `.destop` 文件和安装目录下的 `.appimage` 文件。

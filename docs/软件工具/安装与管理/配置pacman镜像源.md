# 配置pacman镜像源

- 用 `reflector` 配置最快最新的软件镜像源：

    ```sh
    reflector -p https -a 12 -c cn --v --sort rate --save /etc/pacman.d/mirrorlist
    ```

    <details><summary>参数说明</summary>

    ```text
    # -p（protocol） https 指定 https 协议的链接
    # -a（age） 12 指定最近 12 小时更新过的源
    # -c（country） cn 指定国家为中国（可以增加邻国）
    # --v（verbose） 过程可视化
    # --sort rate 按照下载速度排序（经过前面几道筛选，镜像源通常已经足够稳定，所以这里直接按照速度排序即可）
    # --save /etc/pacman.d/mirrorlist 将结果保存到 /etc/pacman.d/mirrorlist
    ```

    </details>

- 然后同步软件列表数据：

    ```sh
    pacman -Sy
    ```

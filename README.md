# BK7258 双固件发布包

## 目录

| 文件 | 用途 |
| --- | --- |
| `firmware/hello/all-app.bin` | 多外设 LVGL 界面固件 |
| `firmware/xiaozhi/all-app.bin` | 小智语音固件 |
| `firmware/xiaozhi/bk_0x6f9000.bin` | 小智提示音资源，烧录到 `0x6f9000` |
| `source/hello.tar.gz` | hello 工程源码与工程文档 |
| `source/smp_ai_xiaozhi.tar.gz` | 小智完整工程源码、原有文档与许可证 |
| `SHA256SUMS.txt` | 发布文件的 SHA-256 校验值 |

## 烧录

两套固件的分区配置各自独立，请选择一种固件烧录。烧录前将 USB 串口设备名替换为实际端口，并关闭占用串口的监视器。默认烧录速率为 **1000000** 波特；串口日志速率为 **115200** 波特。

**hello：** 使用 BKFIL GUI 选择 `firmware/hello/all-app.bin`，或将源码解压到 SDK 的 `demo/hello` 后，在工程目录运行 `./dev.sh flash`。

**小智：** 先用 BKFIL/bk_loader 将 `firmware/xiaozhi/bk_0x6f9000.bin` 写到偏移地址 `0x6f9000`，再烧录 `firmware/xiaozhi/all-app.bin`。源码解压到 SDK 的 `demo/smp_ai_xiaozhi` 后，也可在 `projects/xiaozhi` 目录运行 `./dev.sh flash`，该脚本会按此顺序写入两份文件。首次使用需完成 Wi-Fi 配网和小智平台绑定。

已有其他固件的设备在切换工程时，需要按所选工程的分区设置处理，不要把 hello 的资源与小智分区混刷。写入提示音资源可能覆盖该地址现有内容，请先确认目标设备的 Flash 布局。

## 从源码构建

本包包含两个工程源码，**不包含整套 BK7258 SDK 或交叉编译工具链**。将两个压缩包解压到相同版本 SDK 的 `demo` 目录：

```text
bk_avdk_smp_sdk/
└── demo/
    ├── hello/
    └── smp_ai_xiaozhi/
        └── projects/xiaozhi/
```

分别进入 `demo/hello` 和 `demo/smp_ai_xiaozhi/projects/xiaozhi`，运行 `./dev.sh build`。源码基于本机 BK7258 SDK 提交 `c3b560f`、小智上游提交 `add400ab` 的工作副本；其中小智包含尚未提交的板级适配改动。编译环境和依赖请参照 SDK 原有说明。两个源码包已排除 build、Git 历史、调试日志、实拍图，以及 hello 的 `other` 第三方参考资料；这些资料可另行发布。

## 校验与许可

在本目录运行 `sha256sum -c SHA256SUMS.txt` 验证文件完整性。小智源码包保留上游 `LICENSE` 及组件许可证；`SDK_LICENSE_REFERENCE.txt` 是本地 SDK 许可证副本。公开二进制和第三方资源前，请核对相应上游许可和发布条件。

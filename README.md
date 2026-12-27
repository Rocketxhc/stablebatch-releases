# 稳批智控 · StableBatch v3.4

稳批智控帮助工程师在精馏结束前估算最终收率，核对目标产量差额，并比较不同进料速度下的预测结果。工作台内置模拟样例，首次体验无需导入工厂数据。

**[下载 Windows 版](https://github.com/Rocketxhc/stablebatch-releases/releases/download/v3.4/StableBatch-V3.4-Windows64.zip)**　·　**[下载 Mac 版](https://github.com/Rocketxhc/stablebatch-releases/releases/download/v3.4/StableBatch-V3.4-Mac.zip)**　·　[浏览器演示](https://stablebatch-v34.rocketxhc.chatgpt.site/)　·　[发行说明](https://github.com/Rocketxhc/stablebatch-releases/releases/tag/v3.4)

## 选择运行包

| 平台 | ZIP 大小 | 启动方法 |
| --- | --- | --- |
| [Windows 64 位](https://github.com/Rocketxhc/stablebatch-releases/releases/download/v3.4/StableBatch-V3.4-Windows64.zip) | 约 292 MiB | 完整解压，双击 `稳批智控_预测V3.4.exe`，保留启动窗口。已包含运行环境和模型。 |
| [Mac](https://github.com/Rocketxhc/stablebatch-releases/releases/download/v3.4/StableBatch-V3.4-Mac.zip) | 约 39.3 MiB | 完整解压，保留整个文件夹，双击 `01 打开演示.command`，运行期间保持终端开启。 |

Mac 包包含启动脚本、Python 程序和模型。提供 Apple 芯片和 Intel 两种安装路径，建议 macOS 13 或更新版本。首次运行需从 PyPI 和 GitHub 下载 Python 及运行组件，建议预留 3 GB。阅读终端提示，同意安装后输入 `y` 并回车。安装完成后可离线使用。

Mac 版尚未在 Mac 真机上验证，未经过 Apple 公证。若电脑限制运行，可直接打开[交互演示](https://stablebatch-v34.rocketxhc.chatgpt.site/)。

## 试算一个批次

1. 等待浏览器打开本机工作台，确认显示“模拟样例”。选择 `DEMO-13`，将时间移到 14:59，查看累计进料和累计外送。
2. 打开“收率分析”，输入目标收率 60%，查看预计差额。
3. 切换到“方案预测”，把拟定进料流速改为 1,000 kg/h，比较两组试算结果。模拟结果仅用于体验软件功能。

## 文件核对

请选择上方对应系统的下载链接。GitHub 自动生成的 Source code 压缩包只包含本仓库中的发布说明和许可。

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| `StableBatch-V3.4-Windows64.zip` | 305,885,457 字节 | `c3d40bbd624ac7746f39bc3b2a5f420961961373abd85d4a776fe257b23e9d89` |
| `StableBatch-V3.4-Mac.zip` | 41,217,239 字节 | `6fbff2507ae506f1a2fc8a3879fa93514b696aa44e7ff8078f2d7149d6a23c1c` |

**Built with PriorLabs-TabPFN**　·　[模型许可](PriorLabs.txt)

![Astra Telemetry · Astra Lab](assets/header.svg)

# Astra Telemetry ｜星轨实验室

**下一圈，先改哪个动作？**

我在 Magione 练习开 Cayman GT4 Clubsport 时，常常觉得大直道之后的连续弯很难跑好。看着终点的圈速，我却说不准，时间是进弯前就丢了，还是到下一个弯才慢下来。

我做 Astra Telemetry，最想解决的就是这个问题。把两圈放到同一个赛道位置，看看当时的车速、刹车和油门，再给下一圈挑一个值得尝试的改变。

[爱发电 · 支持星轨实验室](https://afdian.com/a/liuliTuT) · [版本发布](https://github.com/liuliTuT/Astra-Telemetry/releases) · [反馈问题](https://github.com/liuliTuT/Astra-Telemetry/issues)

## 用两圈找到差异

![双圈对比界面，使用内置模拟数据](assets/view2.png)

1. 在历史记录里选一圈作为 A，再选同车、同赛道布局的参考圈 B。
2. 在双圈对比页移动鼠标。累计时间差为正，表示到这个位置时 A 比 B 慢。
3. 找到差距开始扩大的区域，对照两圈的踏板曲线和速度。比如 A 更早松油，可以在下一圈观察这个动作是否重复出现。单凭曲线不能确定原因。

![赛道地图，使用内置模拟数据](assets/view3.png)

两张图均来自 Windows 预览版的内置模拟回放。示例轨迹为合成数据，不代表 Magione 实测路线。

## 当前进度

**v0.2 正在内部测试，尚未公开发布。** 计划在 Releases 免费提供基础版，自愿赞助。此仓库用于展示项目、记录版本和收集反馈，暂不公开核心源码。

| 项目 | 目前的状态 |
| --- | --- |
| 平台 | Windows x64、.NET Framework 4.8，面向原版 Assetto Corsa，暂不支持 ACC |
| 采集 | 只读游戏共享内存，本地保存。20、50、100 Hz 是目标档位，实际频率可能低于设定值 |
| 回放 | 历史圈选择、双圈比较、地图、轮胎数据查看和 CSV 导出 |
| 验证 | 已测试模拟数据与界面渲染，尚未完成当前版本的游戏内实测。方向盘角度按总行程 540° 估算，不能当作前轮转角 |

### 预览版使用方法

发布后，下载并完整解压 Windows 压缩包。运行 `Demo.cmd` 可先看模拟圈，运行 `Astra.exe` 后进入 AC 驾驶可尝试采集。无需安装 Python。预览版尚未签名。

### 接下来

优先验证游戏内过线、进出站和长时间采集稳定性。后续计划加入逐弯时间损失、拖刹对比与中文驾驶复盘。

## 支持开发

我是 Astra Lab（星轨实验室）的开发者，已入驻[爱发电 liuliTuT](https://afdian.com/a/liuliTuT)。如果你愿意支持开发，欢迎来看看。也欢迎在 Issues 留下你练车时最想弄明白的一个问题。

## English

Astra Telemetry is a local Windows telemetry viewer for the original Assetto Corsa. Compare two laps at the same track position, review driver inputs and export CSV files. The screenshots use synthetic laps. The current preview is in internal testing. A free basic release is planned.

© 2026 Astra Lab · 星轨实验室。保留所有权利。本项目由车迷独立开发，与游戏开发商及汽车品牌无隶属关系。

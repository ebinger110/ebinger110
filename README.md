<div align="center">

<img src="https://raw.githubusercontent.com/ebinger110/PythonControlCenter/main/resources/icons/avatar_round.png" width="128" alt="白镜璃" />

# 白镜璃

### 独立开发者 · Windows 桌面工具与自动化系统

> 把复杂的本地程序世界，收束成一块安静的控制面板。

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/GUI-PySide6-41CD52)
![Windows](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Automation%20%26%20Tooling-0EA5E9)

[精选项目](#-精选项目) · [技术方向](#-技术方向) · [联系方式](#-联系方式)

</div>

---

## 关于我

我是 **白镜璃**，专注于 **Windows 本地 Python 工程化与自动化管控** 的独立开发者。

喜欢把重复、散乱、难以观测的本地任务，做成真正能长期稳定运行的桌面工具：不侵入用户原有代码，不劫持文件系统，用清晰的边界和可靠的进程管理，让每一段脚本都**可观测、可编排、可告警**。

---

## 精选项目

### [Python Control Center](https://github.com/ebinger110/PythonControlCenter)

> Windows 桌面级 Python 程序统一管控台 · 让散落的脚本成为一支可观测、可编排、可告警的进程舰队

| 能力 | 说明 |
|---|---|
| 智能扫描登记 | 递归发现 `.py` / `.pyw` / `.lnk` / `.bat` / `.cmd`，自动剪枝虚拟环境与缓存目录 |
| 生命周期编排 | 单独 / 批量启停、分组顺序启动、开机自启、异常自动重启与连续失败保护 |
| 实时可观测 | 后台采集 CPU、内存、线程数、PID，进程树安全终止 |
| 日志中枢 | 按程序与日期归档、轮转、后台检索，独立实时日志窗口 |
| 多版本环境治理 | 系统 Python 与 venv 自动识别，每个程序独立绑定解释器 |
| 事件回调告警 | 本机 HTTP 服务 + 自定义端口 + JSON 事件推送，可对接机器人与 Webhook |
| 开箱即用 | 深色科技主题、系统托盘、单实例、配置备份、单文件 EXE 打包 |

[查看项目与完整文档 →](https://github.com/ebinger110/PythonControlCenter)

---

## 技术方向

- **桌面应用**：PySide6 / Qt、深色主题 UI、系统托盘、进程与窗口管理
- **系统工具**：多进程编排、psutil 监控、日志轮转与异步检索、Windows 快捷方式与服务集成
- **工程实践**：SQLite 持久化、本地 HTTP 服务与事件回调、PyInstaller 单文件分发
- **设计原则**：不改写用户源文件、精准终止进程树、数据落本地、边界优先于功能

---

## 联系方式

| 渠道 | 号码 |
|---|---|
| 开发者 QQ | `319882348` |
| 交流 QQ 群 | `123425947` |

欢迎交流 Windows 自动化工具、Python 进程管控与桌面软件开发。

---

<div align="center">

*Better tools, quieter workflows.*

</div>

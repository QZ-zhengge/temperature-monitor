# Windows 硬件温度监控

从硬件监控来源采集温度与系统统计，在网页上展示。

## 项目结构

| 入口 | 负责什么 |
| --- | --- |
| [backend/app.py](backend/app.py) | Flask、温度读取与统计 |
| [frontend/index.html](frontend/index.html) | 状态界面 |
| [requirements.txt](requirements.txt) | Python 依赖 |
| [start.bat](start.bat) | 本地启动辅助 |
| [README.txt](README.txt) | 原始说明 |

## 运行与验证

按依赖文件准备 Python 环境，另行获取兼容的 LibreHardwareMonitor 或所需硬件数据来源。当前设备未重新验证传感器。

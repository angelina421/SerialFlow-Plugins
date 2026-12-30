# SerialFlow Plugins

[SerialFlow](https://github.com/angelina421/SerialFlow) 的在线插件目录。打开工作流，选择「插件管理 → 在线插件」即可安装。在「已安装」中启用、禁用或卸载。

| 插件 | 版本 | 说明 |
| --- | --- | --- |
| JustFloat | 1.0.0 | 读取小端浮点数流，自动识别 1–8 路通道。 |
| FireWater | 1.0.0 | 解析以逗号分隔的串口数值和科学计数法。 |
| MCP | 1.0.0 | 通过本机 AI 客户端试解析串口数据并绘图。仅限 Windows x64。 |
| ADC RX | 1.0.0 | 提取有符号 ADC 采样值和帧序号。 |
| Sensor RX | 1.0.0 | 从 UTF-8 传感器消息中提取温度和状态。 |
| FFT 8 | 1.0.0 | 计算 8 点频谱和各频率分量的幅度。 |
| IMU filter | 1.0.0 | 计算加速度模长并进行低通滤波。 |
| Kalman 1D | 1.0.0 | 使用一维卡尔曼滤波器平滑数值。 |
| mV → V | 1.0.0 | 将毫伏转换为伏。 |
| Celsius to Fahrenheit | 1.0.0 | 将摄氏度转换为华氏度。 |

## Package layout

SerialFlow reads [catalog.json](catalog.json) and fetches packages by ID, version and SHA-256. Each file lives under `packages/<id>/<version>/<sha256>.<extension>`. JSON files are declarative plugins. The Windows MCP package must also match the digest approved by the desktop build.

Install a compatible SerialFlow build with the plugin manager. Earlier versions may only support local imports.

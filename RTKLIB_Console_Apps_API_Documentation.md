# RTKLIB 控制台应用 API 文档

## 1. 概述

RTKLIB 提供了一系列功能强大的控制台应用程序，用于 GNSS 数据处理、转换和定位。这些工具可以单独使用，也可以组合成完整的 GNSS 处理流水线。

## 2. 核心应用程序

### 2.1 convbin - 数据格式转换工具

#### 功能描述
将接收机二进制日志文件转换为 RINEX 格式和 SBAS/LEX 消息文件。

#### 支持的输入格式
- **RTCM 2**：Type 1, 3, 9, 14, 16, 17, 18, 19, 22
- **RTCM 3**：Type 1002, 1004, 1005, 1006, 1010, 1012, 1019, 1020, 1071-1127 (MSM)
- **接收机原始数据**：NovAtel OEMV/4/OEMStar, u-blox LEA-4T/5T/6T/8/9, Swift Piksi Multi, Hemisphere, SkyTraq S1315F, GW10, Javad, NVS, BINEX, Trimble RT17, Septentrio SBF
- **RINEX**：OBS, NAV, GNAV, HNAV, LNAV, QNAV

#### 命令格式
```bash
convbin [option ...] file
```

#### 参数说明
| 参数 | 描述 | 默认值 |
|------|------|--------|
| `file` | 输入接收机二进制日志文件 | 必需 |
| `-ts y/m/d h:m:s` | 开始时间 | 全部 |
| `-te y/m/d h:m:s` | 结束时间 | 全部 |
| `-tr y/m/d h:m:s` | RTCM 近似时间 | - |
| `-ti tint` | 观测数据间隔(秒) | 全部 |
| `-tt ttol` | 观测数据历元容差(秒) | 0.005 |
| `-span span` | 时间跨度(小时) | 全部 |
| `-r format` | 日志格式类型 | 自动检测 |
| `-v version` | RINEX 版本 | 2.11 |
| `-o dir` | 输出目录 | 当前目录 |
| `-ro` | 只输出 RINEX OBS 文件 | 关闭 |
| `-hc` | 启用高度截止角 | 关闭 |
| `-hm mask` | 高度截止角(度) | 15 |
| `-hn` | 启用导航数据过滤 | 关闭 |
| `-ht` | 启用时间过滤 | 关闭 |
| `-ho` | 启用观测数据过滤 | 关闭 |
| `-hr` | 启用 RINEX 头信息编辑 | 关闭 |
| `-ha` | 启用天线信息编辑 | 关闭 |
| `-hp` | 启用位置信息编辑 | 关闭 |
| `-hd` | 启用日期信息编辑 | 关闭 |
| `-y yyyy` | 年份 | 文件年份 |
| `-c config` | 配置文件 | - |
| `-q` | 安静模式 | 关闭 |
| `-trace` | 启用跟踪日志 | 关闭 |
| `-mask mask` | 代码掩码 | - |
| `-nomask` | 禁用代码掩码 | 关闭 |

#### 示例
```bash
# 将 u-blox 原始数据转换为 RINEX 3.03 格式
convbin -r ubx -v 3.03 -o ./rinex data.ubx

# 转换指定时间段的数据
convbin -ts 2024/01/01 00:00:00 -te 2024/01/01 23:59:59 data.ubx
```

### 2.2 pos2kml - 位置数据可视化工具

#### 功能描述
将位置解决方案文件转换为 Google Earth KML 或 GPX 文件。

#### 支持的输入
- RTKLIB 解决方案文件
- NMEA GGA 句子
- 包含时间、位置和质量标志的文本文件

#### 命令格式
```bash
pos2kml [option]... file [...]
```

#### 参数说明
| 参数 | 描述 | 默认值 |
|------|------|--------|
| `file` | 输入文件(可多个) | 必需 |
| `-o file` | 输出文件 | 输入文件 + .kml |
| `-c color` | 轨迹颜色 (0:off,1:white,2:green,3:orange,4:red,5:yellow) | 5 |
| `-p color` | 点颜色 (0:off,1:white,2:green,3:orange,4:red,5:by qflag) | 5 |
| `-a` | 输出高度信息 | 关闭 |
| `-ag` | 输出大地高度 | 关闭 |
| `-tg` | 输出 GPST 时间戳 | 关闭 |
| `-tu` | 输出 UTC 时间戳 | 关闭 |
| `-i tint` | 输出时间间隔(秒) | 0 |
| `-q qflg` | 输出质量标志 | 0 |
| `-m` | 输出单个平均位置 | 关闭 |
| `-n name` | 输出点名称 | 无 |
| `-lonlat` | CSV 格式顺序为经纬度 | 关闭 |
| `-f n e h` | 添加北/东/高度偏移(米) | 0 0 0 |
| `-gpx` | 输出 GPX 文件 | 关闭 |
| `-csv` | 输出 CSV 文件 | 关闭 |

#### 示例
```bash
# 将解决方案文件转换为 KML，显示轨迹和点
pos2kml -c 5 -p 5 -a solution.pos

# 转换为 GPX 格式并设置时间戳
pos2kml -gpx -tg solution.pos

# 转换多个文件并设置输出文件
pos2kml -o combined.kml solution1.pos solution2.pos
```

### 2.3 rnx2rtkp - RTK 定位计算工具

#### 功能描述
读取 RINEX OBS/NAV 文件并计算接收机位置。

#### 处理模式
| 模式 | 描述 |
|------|------|
| 0 | 单站模式 |
| 1 | DGPS 模式 |
| 2 | 动态 RTK 模式 (默认) |
| 3 | 静态 RTK 模式 |
| 4 | 静态启动模式 |
| 5 | 移动基站模式 |
| 6 | 固定点模式 |
| 7 | PPP 动态模式 |
| 8 | PPP 静态模式 |
| 9 | PPP 固定模式 |

#### 输入文件
- RINEX OBS 文件 (至少一个，第一个为流动站)
- RINEX NAV/GNAV/HNAV 文件 (至少一个)
- SP3 精密星历文件
- SBAS 消息日志文件

#### 命令格式
```bash
rnx2rtkp [option]... file file [...]
```

#### 参数说明
| 参数 | 描述 | 默认值 |
|------|------|--------|
| `file` | 输入文件(可多个) | 必需 |
| `-k file` | 从配置文件输入选项 | 关闭 |
| `-o file` | 设置输出文件 | 标准输出 |
| `-ts ds ts` | 开始日期/时间 | 观测开始时间 |
| `-te de te` | 结束日期/时间 | 观测结束时间 |
| `-ti tint` | 时间间隔(秒) | 全部 |
| `-p mode` | 处理模式 | 2 |
| `-m mask` | 高度截止角(度) | 15 |
| `-sys s[,s...]` | 导航系统 (G:GPS,R:GLO,E:GAL,J:QZS,C:BDS,I:IRN) | G|R |
| `-f freq` | 频率数量 (1:L1,2:L1+L2,3:L1+L2+L5) | 2 |
| `-v thres` | 整周模糊度验证阈值 | 3.0 |
| `-b` | 后向解决方案 | 关闭 |
| `-c` | 前向/后向组合解决方案 | 关闭 |
| `-i` | 瞬时整周模糊度解算 | 关闭 |
| `-h` | 固定和保持整周模糊度解算 | 关闭 |
| `-bl bl,std` | 基线距离和标准差 | - |
| `-e` | 输出 x/y/z-ecef 位置 | 关闭 |
| `-a` | 输出 e/n/u-基线 | 关闭 |
| `-n` | 输出 NMEA-0183 GGA 句子 | 关闭 |
| `-g` | 输出经纬度格式为 ddd mm ss.ss' | 关闭 |
| `-t` | 输出时间格式为 yyyy/mm/dd hh:mm:ss.ss | 关闭 |
| `-u` | 输出 UTC 时间 | 关闭 |
| `-d col` | 时间小数位数 | 3 |
| `-s sep` | 字段分隔符 | ' ' |
| `-r x y z` | 参考(基站)接收机 ECEF 位置(米) | 单点定位平均值 |
| `-l lat lon hgt` | 参考(基站)接收机经纬度/高度(度/米) | 单点定位平均值 |
| `-y level` | 输出解决方案状态 | 0 |
| `-x level` | 调试跟踪级别 | 0 |

#### 示例
```bash
# 动态 RTK 模式，使用双频数据
rnx2rtkp -p 2 -f 2 rover.obs base.obs nav.nav

# 静态模式，使用三频数据
rnx2rtkp -p 3 -f 3 -m 10 rover.obs base.obs nav.nav

# 使用配置文件
rnx2rtkp -k options.conf rover.obs base.obs nav.nav
```

### 2.4 rtkrcv - RTK 接收机控制台应用

#### 功能描述
实时 RTK 定位服务器，提供实时处理和远程控制。

#### 主要特性
- 多输入输出流支持
- 远程控制台连接
- 配置文件管理
- 解决方案状态监控
- 支持多种数据格式

#### 命令格式
```bash
rtkrcv [options]
```

#### 参数说明
| 参数 | 描述 | 默认值 |
|------|------|--------|
| `-o file` | 配置文件 | rtkrcv.conf |
| `-s file` | 解决方案状态文件 | rtkrcv_%Y%m%d%h%M.stat |
| `-t file` | 调试跟踪文件 | rtkrcv_%Y%m%d%h%M.trace |
| `-l file` | 守护进程日志文件 | rtkrcv_%Y%m%d%h%M.log |
| `-d` | 守护进程模式 | 关闭 |
| `-p port` | 远程控制台端口 | 8000 |
| `-m` | 监视模式 | 关闭 |
| `-w` | 允许多个远程控制台连接 | 关闭 |
| `-sta name` | 站点名称 | - |

#### 配置文件示例
```ini
# rtkrcv.conf
inpstr1-path=serial://COM1:115200
inpstr1-format=ubx
outstr1-path=tcpsvr://:2101
outstr1-format=rtcm3
pos1-mode=2
pos1-frequency=2
pos1-satSystem=G+R
```

#### 示例
```bash
# 启动 RTK 服务器，使用默认配置
rtkrcv -o rtkrcv.conf

# 启动守护进程模式
rtkrcv -o rtkrcv.conf -d
```

### 2.5 str2str - 数据流服务器

#### 功能描述
从一个流输入数据并分发到多个输出流，支持格式转换。

#### 支持的流类型
- **输入流**：串口、TCP 客户端/服务器、NTRIP 客户端、UDP 服务器、文件
- **输出流**：串口、TCP 客户端/服务器、NTRIP 服务器/caster、UDP 客户端、文件

#### 支持的格式
- rtcm2, rtcm3, nov, ubx, swiftnav, hemis, stq, javad, nvs, binex, rt17, sbf, unicore

#### 命令格式
```bash
str2str [-in stream] [[-msg ...] -out stream [-out stream...]] [options]
```

#### 参数说明
| 参数 | 描述 | 默认值 |
|------|------|--------|
| `-in stream[#format]` | 输入流路径和格式 | 标准输入 |
| `-out stream[#format]` | 输出流路径和格式 | 标准输出 |
| `-msg "type[(tint)][,type[(tint)]...]"` | RTCM 消息类型和输出间隔 | - |
| `-log file` | 输入日志文件或输出返回日志文件 | - |
| `-sta sta` | 站点 ID | - |
| `-opt opt` | 接收机相关选项 | - |
| `-s msec` | 超时时间(毫秒) | 10000 |
| `-b` | 后台模式 | 关闭 |
| `-t level` | 调试跟踪级别 | 0 |
| `-ft timeout` | NTRIP 服务器超时(秒) | 60 |
| `-fl limit` | NTRIP 服务器流量限制(KB) | 0 |

#### 流路径格式
- **串口**：`serial://port[:brate[:bsize[:parity[:stopb[:fctr]]]]][#tcp_port]`
- **TCP 服务器**：`tcpsvr://:port`
- **TCP 客户端**：`tcpcli://addr[:port]`
- **NTRIP 客户端**：`ntrip://[user[:passwd]@]addr[:port][/mntpnt]`
- **NTRIP 服务器**：`ntrips://[:passwd@]addr[:port]/mntpnt[:str]`
- **NTRIP Caster**：`ntripc://[user:passwd@][:port]/mntpnt[:srctbl]`
- **UDP 服务器**：`udpsvr://:port`
- **UDP 客户端**：`udpcli://addr:port`
- **文件**：`[file://]path[::T][::+start][::xseppd][::S=swap]`

#### 示例
```bash
# 从串口读取 u-blox 数据，转换为 RTCM 3 并发送到 TCP 服务器
str2str -in serial://COM1:115200#ubx -out tcpsvr://:2101#rtcm3

# NTRIP 客户端 - 从 caster 接收数据并保存到文件
str2str -in ntrip://user:pass@caster.rtk2go.com:2101/MOUNTPOINT#rtcm3 -out file://data.rtcm

# 转发数据并进行格式转换
str2str -in tcpcli://192.168.1.100:2101#rtcm3 -out serial://COM2:115200#ubx
```

## 3. 应用场景

### 3.1 数据采集与转换
1. **使用 str2str** 从接收机接收原始数据
2. **使用 convbin** 将原始数据转换为 RINEX 格式

### 3.2 后处理定位
1. **使用 rnx2rtkp** 处理 RINEX 文件，计算精确位置
2. **使用 pos2kml** 将结果可视化

### 3.3 实时定位系统
1. **使用 rtkrcv** 构建实时 RTK 定位系统
2. **使用 str2str** 管理数据流

## 4. 系统架构

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  数据采集层     │     │  数据处理层     │     │  结果输出层     │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ str2str         │────>│ convbin         │────>│ pos2kml         │
│ (数据流管理)    │     │ (格式转换)      │     │ (可视化)        │
│                 │     │                 │     │                 │
│ rtkrcv          │────>│ rnx2rtkp        │     │                 │
│ (实时服务器)    │     │ (定位计算)      │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## 5. 技术特点

- **跨平台**：支持 Windows、Linux、macOS
- **多系统支持**：GPS、GLONASS、Galileo、QZSS、BeiDou、NavIC
- **多格式支持**：RTCM 2/3、RINEX、各种接收机原始格式
- **高精度**：支持 RTK、PPP 等高精度定位模式
- **灵活配置**：通过命令行参数和配置文件进行灵活配置
- **实时处理**：支持实时数据流处理和定位

## 6. 完整工作流示例

### 6.1 后处理工作流
```bash
# 1. 从接收机采集数据
str2str -in serial://COM1:115200#ubx -out file://raw.ubx

# 2. 转换为 RINEX 格式
convbin -r ubx -v 3.03 raw.ubx

# 3. 与基站数据一起进行 RTK 解算
rnx2rtkp -p 2 -f 2 rover.obs base.obs nav.nav > solution.pos

# 4. 生成 KML 可视化文件
pos2kml -c 5 -p 5 -a solution.pos

# 5. 查看结果
googleearth solution.kml
```

### 6.2 实时 RTK 工作流
```bash
# 1. 启动 RTK 服务器
rtkrcv -o rtk.conf

# 2. 在另一个终端中连接到服务器控制台
telnet localhost 8000

# 3. 服务器控制台命令示例
# status         # 查看状态
# start          # 开始处理
# stop           # 停止处理
# quit           # 退出控制台
```

### 6.3 NTRIP 服务工作流
```bash
# 1. 启动 NTRIP 服务器，提供 RTCM 数据
str2str -in serial://COM1:115200#ubx -out ntrips://:password@:2101/MYMOUNT#rtcm3 -msg "1005,1074(1),1084(1),1094(1),1124(1)"

# 2. 客户端连接到 NTRIP caster
str2str -in ntrip://user:pass@caster.example.com:2101/MYMOUNT#rtcm3 -out tcpsvr://:2101
```

## 7. 常见问题与解决方案

### 7.1 convbin 无法识别文件格式
- **问题**：`convbin` 无法自动识别文件格式
- **解决方案**：使用 `-r` 参数指定格式，例如 `-r ubx` 或 `-r nov`

### 7.2 rnx2rtkp 解算精度低
- **问题**：定位精度不达标
- **解决方案**：
  - 确保使用双频或三频数据 (`-f 2` 或 `-f 3`)
  - 调整高度截止角 (`-m 10`)
  - 使用精密星历文件
  - 确保基站位置准确

### 7.3 str2str 连接超时
- **问题**：连接 NTRIP caster 时超时
- **解决方案**：
  - 检查网络连接
  - 验证用户名和密码
  - 增加超时时间 (`-s 30000`)

### 7.4 rtkrcv 启动失败
- **问题**：`rtkrcv` 无法启动
- **解决方案**：
  - 检查配置文件语法
  - 确保端口未被占用
  - 检查权限设置

## 8. 结论

RTKLIB 控制台应用提供了一套完整的 GNSS 数据处理工具链，从原始数据采集、格式转换到高精度定位计算和结果可视化。这些工具可以单独使用，也可以组合成复杂的 GNSS 处理系统，满足从单站定位到实时 RTK 网络的各种应用需求。

**核心优势**：
- 开源免费，功能完整
- 支持多种 GNSS 系统和接收机
- 高精度定位能力
- 灵活的数据流管理
- 跨平台兼容性

这些工具是 GNSS 开发者、研究人员和专业用户的重要工具，为高精度定位应用提供了强大的技术支持。
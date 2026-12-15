# 信号测试仪（Android）

读取并显示：运营商、网络类型、RSRP / RSRQ / SINR / RSSI、频点号（EARFCN / NR-ARFCN / UARFCN / ARFCN）、
频段、下行频率、PCI、TAC、ECI（含 eNB-小区号）、带宽、TA、邻区列表，以及 GPS（经纬度、海拔、精度、速度、卫星数）。
支持 LTE / 5G NR / WCDMA / GSM，可一键记录 CSV 路测数据。

## 使用
1. Android Studio（Koala 或更新版本）打开本文件夹，等待 Gradle 同步（需联网下载依赖）。
2. 手机开启开发者模式和 USB 调试，连接后点 Run。也可 Build > Build APK 生成安装包。
3. 首次启动授予「位置信息（精确）」和「电话」权限，并打开手机的 GPS 开关。
4. 点「开始记录 CSV」后，每秒记录一行，文件在
   `Android/data/com.example.signaltest/files/`，停止时会弹出完整路径。

## 说明
- 最低 Android 10（API 29）。
- 双卡手机读取的是系统当前默认的那张卡。
- 5G NSA 时，LTE 锚点和 NR 小区会同时显示为已注册小区。
- 部分手机厂商会隐藏或延迟上报部分字段（如 SINR、NR 信号），显示 -- 表示系统未提供。
- 频段和频率由本地频点表计算，覆盖常用频段，未收录的频段会显示 -。

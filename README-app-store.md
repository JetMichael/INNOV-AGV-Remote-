## INNOV AGV / INNOV AGV 车辆监控

### App Description / 应用描述
INNOV AGV is a remote monitoring and dispatch tool for INNOV automated guided vehicles (AGV). Connect over your shop-floor Wi-Fi, watch live vehicle status, send dispatch commands, receive arrival and fault alerts, and talk to it: ask where the vehicle is, or say "go to A2 then back to standby" and confirm the plan with one tap. All traffic stays inside your own local network.
INNOV AGV 是一款面向 INNOV 自动导引车（AGV）的远程监控与调度工具。通过车间 Wi-Fi 连接车载控制器，查看车辆实时状态、下发调度指令、收到到站与故障提醒，还能直接用嘴说：问"车到哪了"，或者说"先去 A2 再回待命位"，确认一下计划即可执行。所有通信都在您自己的局域网内完成。

### Main Features / 主要功能
- Local-network connection: enter the controller's IP once and stay connected / 局域网直连：输入一次控制器 IP 即可保持连接
- Live vehicle status: position, current station, battery, task state and faults / 实时车辆状态：位置、当前站点、电量、任务状态与故障信息
- One-tap dispatch: send the vehicle to any station on the map / 一键派车：把车辆派往地图上的任意站点
- Queue control: pause, resume, cancel a task or clear the whole queue / 队列控制：暂停、继续、取消任务，或一键清空队列
- Chain delivery: send to a station and have it return to standby automatically / 链式配送：送到站点后自动回待命位
- Arrival and fault alerts: local notifications plus haptics, duplicates suppressed / 到站与故障提醒：本地通知加震动，同类提醒自动去重
- Voice questions: ask "where is the vehicle" and hear the answer read back / 语音问答：问一句"车到哪了"，直接语音播报答案
- Voice commands: speak a route ("A2 then back"), review the parsed plan, confirm to execute — nothing moves before you tap / 语音下指令：说出一条路线（"先去 A2 再回待命位"），先看解析出的计划，确认后才执行，不点确认车不会动
- Offline resilience: WebSocket with HTTP polling fallback; last known state cached and clearly marked / 断网韧性：WebSocket 推流，断开自动降级为 HTTP 轮询，最后状态本地缓存并标注过期
- Simplified Chinese interface / 简体中文界面

### Technical Info / 技术信息
- Version: 1.2.8 (build 12) / 版本：1.2.8（build 12）
- Framework: Flutter / 开发框架：Flutter
- Networking: direct HTTP + WebSocket to your controller (no cloud, no account) / 网络通信：直连控制器的 HTTP + WebSocket（无云端、无账号）
- Local storage: shared_preferences for address history, settings and last-status cache / 本地存储：shared_preferences 保存地址历史、设置与状态缓存
- Notifications: flutter_local_notifications (local only, no push server) / 通知：flutter_local_notifications（仅本地通知，无推送服务器）
- Speech: speech_to_text + flutter_tts / 语音：speech_to_text 与 flutter_tts
- Command safety: voice-derived plans require an explicit confirmation tap / 指令安全：语音解析出的计划必须手动确认才下发
- Supported OS: iOS 15.0+ / Android / 支持系统：iOS 15.0+ / Android

### Requirements / 使用前提
An INNOV AGV vehicle controller reachable on the same local network is required. Without one, the app only shows the connection screen.
需要同一局域网内可访问的 INNOV AGV 车载控制器。没有控制器时，应用只会停留在连接页面。

### Contact Support / 联系支持
Email: microidea@163.com / 邮箱：microidea@163.com

### Copyright / 版权
© 2026 INNOV Technologies Company Ltd / © 2026 天津英诺微科技有限公司

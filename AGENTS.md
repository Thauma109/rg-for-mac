# RG For Mac 协作指南（AGENTS.md）

Profile: general
华南农业大学有线校园网 macOS 802.1X 认证工具：菜单栏 Objective-C App（`RGForMacApp/`）封装修改版 MiniEAP（`minieap-src/`，C）。

## 目录地图（先定位再读，禁扫 `.build-trash/`、`captures/`、`logs/`、`RG For Mac.app/`）

- `RGForMacApp/main.m`：菜单栏 UI、连接状态机、休眠/网络事件监听
- `RGForMacApp/CampusConfig.h`：校园网协议参数（`ServiceHex`、`VersionString`）与超时常量
- `RGForMacApp/NetworkHelper.{h,m}`：有线网卡枚举、链路检测、`IP_BOUND_IF` 绑定连通性探测
- `RGForMacApp/AdminRunner.{h,m}`：路径校验、`0600` 临时密码文件与特权进程控制
- `RGForMacApp/KeychainHelper.{h,m}`：macOS 钥匙串账号密码读写
- `RGForMacApp/build.sh`：构建 Universal Binary（`arm64` + `x86_64`）并自签名打包
- `RGForMacApp/tests/`：`test_app_bundle.sh`（打包校验 + 编译运行 `test_app_helpers.m` 单测）
- `minieap-src/`：MiniEAP C 源码（锐捷 v3 心跳线程与 EAPOL-Logoff）

## 常用验证命令

```bash
./RGForMacApp/build.sh                    # 构建 Universal App 包（含 minieap）
./RGForMacApp/tests/test_app_bundle.sh    # 实证验证 App 包、架构、签名、minieap 参数与 ObjC 单测
```

## 本项目独有红线

- **严禁提交敏感信息**：不读取或提交 `captures/` 抓包、`logs/` 日志中的真实校园网账号、密码、MAC 或个人网络信息。
- **不破坏特权与密码边界**：维持 `AdminRunner` 的路径校验和 `0600` 临时文件清理，不把密码写进命令行参数或持久日志。
- 未经明确授权不执行 `git push`，不向 `~/Desktop` 覆盖安装（不加 `--desktop`）。

## 上下文与代码卫生

- 复杂改动先 3 行复述目标、范围与验收命令；涉及构建/状态机改动必须跑完 `build.sh` + `test_app_bundle.sh` 实证。
- 状态机/重连/网络解析类 Bug 优先在 `test_app_helpers.m` 补边界用例或 Guard Test，不堆废话注释。
- 提交、发 PR 或改完 Review 前统一走 `ship-gate`（独立盲审 + 硬验证 + 本地 commit，等明确确认后再 push）。

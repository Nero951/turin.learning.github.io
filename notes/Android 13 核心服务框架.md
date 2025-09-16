# Android 13 核心服务框架

## 1. ActivityManagerService (AMS) 
[AMS思维导图]: F:\soft_ware\Typora\学习笔记\AMS(ActivityManagerService)思维导图.md

- 核心类
  - ActivityManagerService
  - ActivityStackSupervisor
  - ActivityTaskManagerService
  - ActivityStarter
  - ProcessList / ProcessRecord
- 主要职责
  - 管理 Activity 生命周期
  - 任务栈与任务调度
  - 进程管理（启动/回收）
  - 广播、Service 管理
- 关键调用链
  - startActivity → ActivityStarter → ActivityStackSupervisor → ActivityStack
  - attachApplication → ProcessList → realStartActivity
- 与其他服务交互
  - PMS：检查应用是否已安装
  - WMS：窗口显示和布局
  - SystemServer：启动入口

---

## 2. PackageManagerService (PMS)

[PMS思维导图]: F:\soft_ware\Typora\学习笔记\PMS(PackageManagerService)思维导图.md

- 核心类
  - PackageManagerService
  - PackageParser
  - Settings
  - InstallPackageHelper
  - UserManagerService
- 主要职责
  - APK 安装、卸载、更新
  - 权限校验与授予
  - 应用查询（by 包名 / UID）
  - 多用户环境下应用管理
- 关键调用链
  - installPackageAsUser → PackageInstallerService → PackageParser → PMS
  - queryIntentActivities → ResolveInfo
- 与其他服务交互
  - AMS：校验可启动的 Activity
  - WMS：安装应用后的窗口管理
  - StorageManager：APK 文件存储

---

## 3. WindowManagerService (WMS)
[WMS思维导图]: F:\soft_ware\Typora\学习笔记\WMSATMS思维导图.md

- 核心类
  - WindowManagerService
  - WindowState
  - DisplayContent
  - WindowAnimator
  - InputManager
- 主要职责
  - 窗口管理（添加/删除/层级）
  - SurfaceFlinger 通信（绘制显示）
  - 输入事件分发（触摸/按键）
  - 多显示屏支持
- 关键调用链
  - addWindow → WindowState → SurfaceControl
  - relayoutWindow → performSurfacePlacement
- 与其他服务交互
  - AMS：Activity → Window 映射
  - PMS：权限校验（如 SYSTEM_ALERT_WINDOW）
  - SurfaceFlinger：最终渲染

## 4. 三者关系（总览图）

```
SystemServer
 ├─ PackageManagerService (安装/权限/扫描)
 ├─ ActivityManagerService (进程/广播/服务)
 └─ ActivityTaskManagerService + WindowManagerService (窗口 & 任务栈)
```



## 5.  典型交互流程（文字版时序）

### 应用启动（安装 → 启动 → 显示首帧）

1. **PMS**
   - `PackageInstallerService` → `PackageParser` → `Settings` 保存信息
   - 广播 PACKAGE_ADDED
2. **AMS**
   - `ActivityManagerService.startProcessLocked`
   - Fork Zygote → 新进程 attach
   - 回调 `realStartActivityLocked`
3. **ATMS/WMS**
   - `ActivityTaskManagerService`：创建 `Task` / `ActivityRecord`
   - `WindowManagerService.addWindow`：创建 `WindowState`
   - `WindowSurfacePlacer` 触发布局 → 通知 `SurfaceFlinger`
   - 应用首帧渲染出来



## 6. 学习路线（整合三大模块）

1. **从 SystemServer 入手**：找出 AMS/PMS/ATMS/WMS 的创建与注册顺序与依赖。
2. **先读数据模型**：
   - AMS：`ProcessRecord` / `BroadcastRecord` / `ServiceRecord`（在对应管理类中）
   - PMS：`PackageSetting` / `Computer` / `Settings`
   - WMS/ATMS：`WindowContainer` 族谱、`Task`、`ActivityRecord`、`WindowState`
3. **再看关键用例时序**：
   - **安装 APK → 启动 App → 显示首帧**：PMS 安装、AMS 启动进程、ATMS 建 Task/Activity、WMS 建 Window/布局
4. **最后看性能与稳定性点**：
   - 进程 OOM_adj/Lmkd：`ProcessList`
   - dexopt：`PackageDexOptimizer`/`BackgroundDexOptService`
   - 布局/动画/输入：`WindowSurfacePlacer`、`InputMonitor`
# HyperBrief

面向小米 HyperOS 的智能简报应用与 LSPosed 模块，使用 Jetpack Compose、Miuix Glass 打造三星 Now Brief 风格的玻璃卡片体验。

## 功能

- **LLM 动态排序与口语简报**：根据早起、即将出门、居家快递、晚间等场景实时调整卡片顺序；早起优先睡眠、天气与工作日通勤，晚间降低睡眠优先级。
- **天气**：直接调用小米天气 v3 API，无需 `com.miui.weather2` 作用域；支持远途火车/航班目的地天气与穿衣推荐。
- **健康与睡眠**：支持小米运动健康、三星健康、OPPO 健康（`com.heytap.health` 等）与 vivo 健康（`com.vivo.health`），通过专用 Hook 读取真实步数、热量、活动时间与睡眠分期。
- **出行与通勤**：日程、火车、航班结合高德路线注入，给出从家出发时间；出行前与日程前智能提醒。
- **音乐与资讯**：QQ音乐、网易云音乐、酷狗音乐推荐与直连播放；多来源新闻与点赞点踩偏好学习。
- **快递**：接入小爱建议物流缓存，只展示未取件快递，区分在途与已到可取。
- **通知与锁屏**：小米超级岛通知；锁屏通知点击无需解锁直接打开简报。
- **其他**：首次启动多页引导与权限申请、下拉刷新、组件显示管理、后台保活与夜间偏好整合。

## 安装

1. 从 [GitHub Releases](https://github.com/EricFL1998/HyperBrief/releases) 下载并安装 APK。
2. 在 LSPosed 中启用 HyperBrief，并勾选需要的宿主作用域，然后重启相关系统/健康/音乐应用。
3. 打开 HyperBrief 完成引导页与权限授权。

## 源码

https://github.com/EricFL1998/HyperBrief

# 红果短剧 GKD 跳广告规则

针对红果免费短剧（com.phoenix.read）的 GKD 订阅规则，真机实测可用。

## 功能

- 开屏广告自动点击「跳过」
- 短剧倒计时广告：倒计时期间每 0.5 秒尝试上滑，解锁瞬间滑走，不误跳广告后的下一集
- v6 新增小游戏广告识别（「点击进入游戏」/「…人在玩」类广告页自动上滑）

## 导入

GKD → 订阅 → 右下角 +，粘贴以下任一链接（国内优先用镜像链接，jsDelivr 有时会被重置）：

- https://gh-proxy.com/https://raw.githubusercontent.com/ky2421/hongguo-gkd/main/gkd.json5
- https://cdn.jsdelivr.net/gh/ky2421/hongguo-gkd@main/gkd.json5
- https://raw.githubusercontent.com/ky2421/hongguo-gkd/main/gkd.json5

## 说明

广告倒计时由 App 控制，规则无法缩短倒计时，只能在可跳过时立即上滑。仅供个人学习使用。

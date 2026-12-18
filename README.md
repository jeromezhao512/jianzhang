# 简账 · My Ledger（iPhone 第一版）

这是一个可安装到 iPhone 主屏幕的 PWA 记账应用原型。

## 已实现
- 人民币 CNY 记账，收入 / 支出
- 日期、分类、备注
- 首页显示今日、本月、今年支出
- 日 / 月 / 年趋势统计和分类汇总
- 月预算设置及进度
- 账单编辑、删除
- CSV 导出
- 使用浏览器 localStorage 保存数据；核心记账不需要账号或服务器

## 发布后安装到 iPhone
在仓库 Settings → Pages 中选择 Deploy from a branch，Branch 选 main，文件夹选 /(root)，点击 Save。发布后用 Safari 打开 https://jeromezhao512.github.io/jianzhang/，点击分享 → 添加到主屏幕。

## 隐私说明
程序文件公开托管；账单数据保存在当前设备的 Safari 网站存储中，不会提交到 GitHub。清除 Safari 网站数据可能导致记录丢失，请定期导出 CSV 备份。此版本是 PWA，不是 App Store 原生 IPA。

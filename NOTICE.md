# NOTICE

## 本仓库的来源

本仓库是 [Kan9e/LCGridLayout](https://github.com/Kan9e/LCGridLayout) 的衍生作品（fork），
用于个人二次开发。

- 原始作品：LCGridLayout — LiveContainer 宿主侧图标网格插件
- 原始作者：Kan9e（<https://github.com/Kan9e>）
- 原始仓库：<https://github.com/Kan9e/LCGridLayout>
- 许可：**GNU Affero General Public License v3.0**，全文见 [LICENSE](LICENSE)
- 衍生维护：vaeann（<https://github.com/vaeann>），自 2026-11-08 起

`LICENSE` 保持 AGPL-3.0 原文，未做任何修改。本仓库对原始作品的改动见
[docs/FORK.md](docs/FORK.md)（AGPL-3.0 第 5(a) 条要求的修改标注与日期）。

## 本地修改说明

2026-11-23 的 0.0.3 / 0.0.4 / 0.0.5 基于 vaeann 的 c13f20e 继续实现用户要求，改动见 docs/FORK.md。没有向原作者仓库提交或发布此本地版本。

2026-11-29 的 0.0.6 在 0.0.5 上修复网格启动时先显示原始 PNG、再替换主题图标的路径，并增加最终图标缓存、外观校验和过期请求保护。真机显示与性能尚待验收。

2026-12-05 的 0.0.7 在 0.0.6 上增加「插件拖动 / 跟随原生」排序切换。跟随原生时按 LiveContainer 的排序规则在各空间内部重排并禁用网格拖动；不修改应用包、启动路径或原生排序设置。真机验收尚待完成。

2026-12-05 的 0.0.8 修复多任务应用回到网格后无法再次打开：没有微珠前置通道时改为继续走原生启动 URL，由 LiveContainer 恢复已有窗口。构建产物与 Release tag 从 0.0.8 起不再带 `v` 前缀。真机验收尚待完成。

2026-12-05 的 0.0.9 增加右下角切换按钮开关（默认关闭），并允许长按房子/圆点或「共 X 个 App」文字两侧的空白区打开设置；同时修复隐藏应用无法取消隐藏，长按菜单现在会根据状态显示「取消隐藏」。原生模式仍保留按钮以便返回网格。真机验收尚待完成。

2026-12-05 的 0.0.10 修复取消隐藏后 LC 自动添加的锁标残留：隐藏时记录是否已加锁，取消隐藏按记录恢复；旧版无记录时清除自动锁。长按菜单显示应用有效包名。真机验收尚待完成。

原版 v24 不 hook；vaeann 分支已引入 UIKit 外观回调与 SwiftUI 标签切换 hook。0.0.4 保留已有 hook，新增两个经过接口检查的 LCAppInfo getter hook 用于原生显示同步，不修改原始 IPA。插件共存仍需真机验收，不能仅凭源码保证。

## 第三方组件

本插件不引入任何第三方库。编译时只链接系统框架：

```
Foundation  UIKit  QuartzCore  CoreGraphics  PhotosUI  LocalAuthentication  CoreHaptics  ImageIO
```

`scripts/verify_macho.py` 会校验产物只依赖 `/usr/lib/` 与
`/System/Library/Frameworks/` 下的库，出现其他依赖即拒绝出包。

## 分发义务

分发本仓库构建的二进制（dylib）时，必须同时提供对应源码。本仓库的
Release 说明里自动附上对应 commit 的源码链接，见
`.github/RELEASE_TEMPLATE.md`。

# Release v0.2.5

## 修复

- **冷启动黑条**：修复重启后输入框以下出现一条黑色长条、切换一次会话后消失的问题。原因是冷启动时输入卡片尚未挂载，插件把外层停靠容器（`…composerSeat` / dock 一类）误判为输入卡片并铺成了主题实底。现在：
  - 外层命名（seat / dock / container / wrapper / panel / area / region / bar / strip / footer / toolbar）一律排除
  - 卡片未挂载时**不做任何实底处理**，等卡片挂载后再处理
  - 候选必须自身真的有填充（透明的大包裹层不会被选中）

## 新增

- 自检报告新增 `composer target` 一行，可直接看到被认定为输入卡片的元素（类名 + 尺寸）

## 安装

见 [README.md](./README.md#安装)。插件为本地链接包，安装后需重启 DSH Desktop。

## 校验

- 版本：`0.2.5`
- 包内文件：`client.js` / `index.js` / `package.json` / `cordis.patch.yml` / `README.md`
- 运行时文件与源码逐字节一致

## 已知限制

- 客户端包在 DSH 启动时扫描，改动需重载或重启生效
- 只作用于渲染层，不修改应用本体

## 许可

CC BY-NC 4.0（署名—非商业性使用 4.0 国际）· 详见 [LICENSE.md](./LICENSE.md)

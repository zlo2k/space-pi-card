[Русский](README.md) · [English](README.en.md) · **简体中文**

# 虚拟烘干室卡片（已归档）

**新用户只需安装 [Home Assistant 集成](https://github.com/zlo2k/ha-space-pi/blob/main/README.zh-CN.md)。** 从 0.3.0 版起，集成已自带卡片。此处保留的是适用于 0.2.0 版的独立卡片 Space Pi Card。

这是一个免费的个人学习项目，与烘干机制造商无关，也未获得其认可或技术支持。文中提及的第三方产品名称仅用于说明兼容性，商标归各自权利人所有。

> [!WARNING]
> **当心触电，危及生命 · 220 伏交流电。** 烘干机内部有市电电路。操作不当可能导致触电、烧伤或火灾。请勿自行拆机、改动接线或绕过原有保护装置。检修应交由专业人员处理。如不具备相应资质，请勿尝试改装硬件。
>
> 此卡片仅支持虚拟烘干室。学习使用卡片无需拆开烘干机或连接其控制板。

请自行评估并承担使用风险。软件按现状提供，在法律允许的范围内不作任何担保。改装可能影响保修服务。法律规定不得排除的权利和责任仍然有效。

## 迁移到内置卡片

通过 [HACS 更新集成](https://my.home-assistant.io/redirect/hacs_repository/?owner=zlo2k&repository=ha-space-pi&category=integration)，重启 Home Assistant 并刷新页面。移除独立的 Space Pi Card 软件包。如果仍有 `/local/space-pi-card.js` 或 `/hacsfiles/space-pi-card/space-pi-card.js` 旧资源，也请一并移除。保留仪表盘上已有的卡片。无需更改含 `_demo_` 的实体 ID。

## 0.2.0 版的功能

每个虚拟烘干室均显示温度、湿度、材料、进度和剩余时间。可以启动模拟烘干，停止时需要确认。在窄屏上，两个烘干室上下排列。

![使用示例数据的虚拟烘干室](preview.png)

## 仅适用于旧版集成 0.2.0

1. 确认 Space Pi Connect 0.2.0 已提供两个烘干室的运行状态传感器。使用按钮需先允许控制模拟烘干。
2. 在 HACS 中打开 **⋮ → 自定义存储库**，将 `https://github.com/zlo2k/space-pi-card` 添加为仪表盘（Dashboard）类型。下载 **Space Pi Card**。
3. 刷新页面。如未自动添加资源，请在 **设置 → 仪表盘 → ⋮ → 资源** 中将 `/hacsfiles/space-pi-card/space-pi-card.js` 注册为 JavaScript 模块。
4. 编辑仪表盘时选择 **添加卡片 → Space Pi · Демо**。确认两个烘干室来自同一块板。

如需手动安装，请将 `dist/space-pi-card.js` 复制到与 `configuration.yaml` 同级的 `www/` 文件夹，并注册模块 `/local/space-pi-card.js`。只需选择一种安装方式。

## YAML 配置

编辑器会自动匹配两个实体。手动配置时请替换示例中的两个 ID。卡片无需填写密码、开发板地址或面板密钥。

```yaml
type: custom:space-pi-card
left: binary_sensor.spacepi_cafe_demo_left_running
right: binary_sensor.spacepi_cafe_demo_right_running
```

## 反馈

如需[报告问题或反馈材料权属问题](https://github.com/zlo2k/ha-space-pi/issues)，请注明版本和文件名。请勿公开设备存储器转储、密钥、密码、家庭网络信息或个人证件。

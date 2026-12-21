[Русский](README.md) · **English** · [简体中文](README.zh-CN.md)

# Archived card for virtual chambers

**For new installations, use the [Home Assistant integration](https://github.com/zlo2k/ha-space-pi/blob/main/README.en.md) alone.** It has included the card since 0.3.0. This archive preserves the separate Space Pi Card for version 0.2.0.

This free, independent hobby project is for educational use. It is not affiliated with, endorsed by or supported by the dryer manufacturer. Third-party names identify compatible products. All trademarks belong to their respective owners.

> [!WARNING]
> **Danger of fatal electric shock · 220 V AC.** The dryer contains mains circuits. A mistake can cause electric shock, burns or fire. Do not open the dryer, alter its wiring or bypass its safeguards. Leave servicing to a qualified professional. Do not attempt hardware modifications without the necessary qualifications.
>
> This card works only with virtual chambers. You can study it without opening the dryer or connecting to its controller.

Use this software at your own risk. It is provided “as is”, without warranties to the extent permitted by law. Modifications may affect warranty service. Statutory rights and liabilities that cannot be waived remain in effect.

## Switching to the bundled card

Update the [integration in HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=zlo2k&repository=ha-space-pi&category=integration), restart Home Assistant and refresh the browser. Remove the separate Space Pi Card package and any old `/local/space-pi-card.js` or `/hacsfiles/space-pi-card/space-pi-card.js` resource. Keep the cards on your dashboard. Existing entity IDs containing `_demo_` can stay as they are.

## What version 0.2.0 displayed

Each virtual chamber shows temperature, humidity, material, progress and remaining time. You can start a simulated cycle and confirm a stop. The chambers stack vertically on narrow screens.

![Virtual chambers with sample data](preview.png)

## Legacy integration 0.2.0 only

1. Check that Space Pi Connect 0.2.0 provides both chamber activity sensors. The buttons require permission to control simulated cycles.
2. In HACS, open **⋮ → Custom repositories**. Add `https://github.com/zlo2k/space-pi-card` under Dashboard. Download **Space Pi Card**.
3. Refresh the browser. If the resource is missing, register `/hacsfiles/space-pi-card/space-pi-card.js` as a JavaScript module in **Settings → Dashboards → ⋮ → Resources**.
4. In the dashboard editor, choose **Add card → Space Pi · Демо**. Check that both chambers belong to the same board.

For a manual installation, copy `dist/space-pi-card.js` into `www/` next to `configuration.yaml` and register `/local/space-pi-card.js` as a module. Use only one installation method.

## YAML configuration

The editor pairs entities automatically. For manual setup, replace both example IDs. The card does not need a password, board address or panel key.

```yaml
type: custom:space-pi-card
left: binary_sensor.spacepi_cafe_demo_left_running
right: binary_sensor.spacepi_cafe_demo_right_running
```

## Feedback

[Report a bug or a concern about rights to material](https://github.com/zlo2k/ha-space-pi/issues). Include the version and filename. Keep device dumps, keys, passwords, home network details and personal documents out of public issues.

[Русский](README.md) · **English** · [简体中文](README.zh-CN.md)

# Archived card for virtual chambers

**For new installations, use the [Home Assistant integration](https://github.com/zlo2k/ha-space-pi/blob/main/README.en.md) alone.** It has included the card since 0.3.0. This archive preserves the separate Space Pi Card for version 0.2.0.

> [!WARNING]
> **Danger of fatal electric shock · 220 V AC.** The dryer contains mains circuits. A mistake can cause electric shock, burns or fire. Do not open the dryer, alter its wiring or bypass its safeguards. Leave servicing to a qualified professional. Do not attempt hardware modifications without the necessary qualifications.
>
> This card works only with virtual chambers. You can study it without opening the dryer or connecting to its controller.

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

## Disclaimer and legal information

This is an independent project for education and research. This archived card works with a simulator only. Its buttons do not control a physical dryer.

- **Safety.** The dryer is a household heating appliance. The [European model](https://www.creality.com/uk/products/creality-spacepi-x4l) runs on **220–240 V AC**. Modifications can cause electric shock, burns or fire. You decide whether to modify your device and do so at your own risk.
- **Warranty.** Faults caused by modifications [may be excluded from warranty coverage](https://www.consultant.ru/document/cons_doc_LAW_305/76ae101b731ecc22467fd9f1f14cb9e2b8799026/).
- **Brand names.** The author is unaffiliated with Creality. The names Creality and Space Pi identify compatible products only.
- **Software rights.** This repository contains no original or modified dryer firmware images, other proprietary Creality software, internal schematics or Creality logos. Work on a lawfully held copy for interoperability is subject to the [conditions of Article 1280 of the Russian Civil Code](https://www.consultant.ru/document/cons_doc_LAW_64629/3cbc9e0590122df6ade6baf1d39f9ee34411c24a/). The project grants no right to redistribute the manufacturer’s firmware.
- **License.** The author’s code and documentation are available under the open [MIT License](LICENSE). See [Article 1286.1 of the Russian Civil Code](https://www.consultant.ru/document/cons_doc_LAW_64629/e0c0d28fc67b7998751c3a7f98f6be9dfb789911/) on open licenses. The software is provided AS IS, without warranties. Third-party components retain their own licenses.

To the extent permitted by law, the author accepts no liability for equipment damage, data loss, fire or other harm resulting from using the code or following these instructions.

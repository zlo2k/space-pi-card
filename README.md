# Space Pi Card

Карточка Home Assistant для двух виртуальных камер [Space Pi Connect](https://github.com/zlo2k/ha-space-pi). Показывает температуру, влажность, материал, прогресс и оставшееся время. Можно настроить и запустить демоцикл, остановку нужно подтвердить. На узком экране камеры расположены друг под другом.

![Предпросмотр на демоданных](preview.png)

[Установить через HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=zlo2k&repository=space-pi-card&category=plugin)

## Установка

1. Настрой [интеграцию Space Pi Connect](https://github.com/zlo2k/ha-space-pi). Она предоставляет две сущности работы камер и действия. Для кнопок разреши управление демоциклами в интеграции.
2. В HACS открой меню ⋮ → «Пользовательские репозитории». Добавь `https://github.com/zlo2k/space-pi-card` с типом «Панель управления» (Dashboard). Скачай **Space Pi Card**.
3. Обнови страницу браузера. Если ресурс не добавился автоматически, в «Настройки → Панели управления → ⋮ → Ресурсы» добавь модуль JavaScript `/hacsfiles/space-pi-card/space-pi-card.js`.
4. При редактировании панели нажми «Добавить карточку» и найди **Space Pi · Демо**. Проверь выбор обеих камер. Датчики должны относиться к одной плате.

Для ручной установки скопируй `dist/space-pi-card.js` в `www/` рядом с `configuration.yaml` и зарегистрируй модуль `/local/space-pi-card.js`. Используй только один путь установки.

## Настройка в YAML

Редактор умеет подбирать пару сущностей автоматически. При ручной настройке замени оба идентификатора на свои.

```yaml
type: custom:space-pi-card
left: binary_sensor.spacepi_cafe_demo_left_running
right: binary_sensor.spacepi_cafe_demo_right_running
```

Карточка обращается к Home Assistant. Указывать в ней пароль, адрес платы или ключ панели не нужно. Поддерживаются только виртуальные камеры. Физический нагрев не управляется.

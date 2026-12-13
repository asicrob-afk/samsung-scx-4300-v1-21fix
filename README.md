# Samsung SCX-4300 V1.21fix

Unofficial modified firmware for the Samsung SCX-4300. It installed successfully on the author's printer, which then operated normally.

## Files

- **FIX_SCX4300_V1.21_Fact_romdl.hd** — ready-to-flash version 1.21fix image. SHA-256: 44675a14fe848b58f264322447b47e06038460484cf7e6b981bed8adc3e528a4.
- **usbprns2.exe** — legacy Windows utility that sends firmware to the printer over USB.
- **download21.bat** — starts transfer of the included firmware image.
- **fix21.bat** — example for building a modified image. It requires fix4300.exe and the original SCX4300_V1.21_Fact_romdl.hd firmware, which are not included.

## Installation

1. Connect and power on the SCX-4300. Enter TECH MODE by quickly pressing MENU, COPY, LEFT, RIGHT, MENU, RIGHT on its control panel.
2. Select DATA SETUP → FLASH UPGRADE → LOCAL. Continue when the display shows Data receiving.
3. On Windows, run download21.bat from this folder. Wait for DOWNLOAD OK and the printer to restart.
4. Check the configuration report. It should show firmware version 1.21fix. To use a cartridge without a chip, remove the chip or cover its contacts. If needed, clear printer settings via Maintenance → Clear Setting → All Setting.

Do not turn the printer off or disconnect USB while the firmware is being written. This image is for the Samsung SCX-4300 only. This is unofficial software.

## Provenance and redistribution

The 1.21fix image was generated from Samsung's original V1.21 firmware with fix4300.exe. The utility identifies Alutov as its author and states a release date of 2010-04-17. The original firmware archive credits ORPYS. The archive was obtained from a link in [this printer forum thread](https://forum.chip.com.tr/forum/ucretsiz-samsung-yazici-reset-yazilimlari_t342368.html). Redistribution rights for the original firmware and legacy utilities have not been confirmed. No license is granted for those files.

---

# Samsung SCX-4300 V1.21fix

Неофициальная модифицированная прошивка для Samsung SCX-4300. На авторском принтере прошивка установилась, принтер затем заработал.

## Файлы

- **FIX_SCX4300_V1.21_Fact_romdl.hd** — готовый образ версии 1.21fix. SHA-256: 44675a14fe848b58f264322447b47e06038460484cf7e6b981bed8adc3e528a4.
- **usbprns2.exe** — старая утилита передачи прошивки по USB для Windows.
- **download21.bat** — запускает передачу готового образа.
- **fix21.bat** — пример создания образа. Для него требуются fix4300.exe и оригинальная прошивка SCX4300_V1.21_Fact_romdl.hd, которых в репозитории нет.

## Установка

1. Подключите и включите SCX-4300. Войдите в TECH MODE, быстро нажав на панели MENU, COPY, LEFT, RIGHT, MENU, RIGHT.
2. Выберите DATA SETUP → FLASH UPGRADE → LOCAL. Продолжайте, когда на дисплее появится Data receiving.
3. В Windows запустите download21.bat из этой папки. Дождитесь DOWNLOAD OK и перезапуска принтера.
4. Проверьте системный отчёт. Версия должна отображаться как 1.21fix. Для использования картриджа без чипа удалите чип или изолируйте его контакты. При необходимости сбросьте настройки принтера через Maintenance → Clear Setting → All Setting.

Во время записи не выключайте принтер и не отсоединяйте USB. Образ предназначен только для Samsung SCX-4300. Это неофициальное ПО.

## Происхождение и распространение

Образ 1.21fix сформирован из заводской прошивки Samsung V1.21 утилитой fix4300.exe. Утилита указывает автора Alutov и дату выпуска 17 апреля 2010 года. В архиве оригинальной прошивки указан ORPYS. Архив найден по ссылке в [теме форума принтеров](https://forum.chip.com.tr/forum/ucretsiz-samsung-yazici-reset-yazilimlari_t342368.html). Права на распространение заводской прошивки и старых утилит отдельно не подтверждены. Лицензия на эти файлы в репозитории не предоставляется.

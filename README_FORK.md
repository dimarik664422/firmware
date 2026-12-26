# OpenIPC для Goke GK7205V500 + USB Wi-Fi ATBM603x

Это форк [OpenIPC/firmware](https://github.com/OpenIPC/firmware) от
**dimarik664422**. В него добавлены драйвер USB Wi-Fi **ATBM603x (ATBM6012B)**
и всё, что нужно для подключения камеры к Wi-Fi из коробки — без ручного
копирования `.ko` и без доустановки `wpa_supplicant` после прошивки.

## Кому подходит

- Камера на **Goke GK7205V500**, платформа сборки `gk7205v500_ultimate`.
- **SPI NOR 16 МиБ**, split-разметка (образ `…-nor-ultimate-split.tgz`).
- USB Wi-Fi адаптер на **ATBM6012B / ATBM603x** (профиль
  `atbm603x-generic-usb`, только 2.4 ГГц, 802.11n 20 МГц).
- Если у вас другая SoC, NAND вместо NOR или другой Wi-Fi — этот форк не
  подойдёт; берите официальную сборку OpenIPC под своё железо.

В релизах также публикуется `openipc.gk7205v500-nand-ultimate.tgz` — это
**NAND**-вариант, он не подходит для 16-МБ NOR-камер. Не перепутайте:
NOR-split ≈ 13 МиБ, NAND ≈ 19 МиБ.

## Что изменено по сравнению с upstream OpenIPC

- `br-ext-chip-goke/configs/gk7205v500_ultimate_defconfig`:
  - `BR2_PACKAGE_ATBM603X_COMB_OPENIPC=y` — драйвер USB Wi-Fi ATBM603x;
  - `BR2_PACKAGE_WPA_SUPPLICANT_OPENIPC=y` — `wpa_supplicant`,
    `wpa_passphrase`, `wpa_cli`;
  - `BR2_PACKAGE_IW=y` — утилита `iw` для диагностики Wi-Fi.
- `general/overlay/usr/sbin/wlan_conf`:
  - добавлена строка `ctrl_interface=/var/run/wpa_supplicant`, чтобы работали
    `wpa_cli` и кнопка Scan в WebUI.
- `general/overlay/etc/network/interfaces.d/wlan0`:
  - добавлено `pre-up mkdir -p /var/run/wpa_supplicant` перед запуском
    `wpa_supplicant`.
- `.github/workflows/build-gk7205v500-wifi.yml` — отдельный workflow сборки
  этого профиля (в upstream также доступен штатный `build-one.yml`).


## Что мы добавили

После установки этой сборки в образе сразу есть:

- **драйвер USB Wi-Fi ATBM603x** (`atbm603x_comb_wifi_usb.ko`) и его зависимости — адаптер ATBM6012B/ATBM603x определяется и работает без ручного копирования `.ko`;
- **профиль `atbm603x-generic-usb`** в `/etc/wireless/usb`;
- **`wpa_supplicant`**, **`wpa_passphrase`**, **`wpa_cli`** — подключение к Wi-Fi и Scan в WebUI;
- **`iw`** — диагностика беспроводного интерфейса;
- **`ctrl_interface=/var/run/wpa_supplicant`** в генерируемом конфиге — чтобы `wpa_cli` и кнопка Scan в WebUI видели демон;
- **`pre-up mkdir -p /var/run/wpa_supplicant`** — чтобы сокет `wpa_supplicant` создавался до запуска.

Итого: Wi-Fi на ATBM603x поднимается «из коробки» — после прошивки достаточно задать `wlandev`, `wlanssid` и `wlanpass` (или выбрать адаптер и сеть в WebUI).


## Что добавили разработчики OpenIPC в этом релизе

В сборке **290c062** новых изменений upstream относительно **5b37280** нет — код образа соответствует сборке **5b37280**, в которой подтянуты 27 изменений upstream (форк синхронизирован с master):

- **Xiongmai OpenSDK XM530v200** (`4cb847b8`, PR #3325): обновлён `openxiongmai` до `f1d87dd1` — видео на 64-МБ камерах с включённым BPU и зависание при перезапуске.
- **SigmaStar ssc359g_lite** (`ef201d72`, PR #3302): добавлено семейство mercury6.
- **Xiongmai OpenSDK XM530v200** (`51dd7ba2`, PR #3331): обновлён `openxiongmai` до `19437e8e`, сенсоры SC2336/SC2336P на 64-МБ камерах на 20 fps.
- **Novatek** (`3c5c8a86`, PR #3328): поддержка `dtoverlay=` для device tree overlays.
- **CI** (`90ad2701`, PR #3332): overlay-скрипт собирает smoke-набор, а не все платы.
- **Anyka** (`83cb0ab8`, PR #3326): `dtoverlay=` для device tree overlays.
- **sysupgrade** (`532a4a7f`, PR #3135/#3330): загруженный образ применяется сразу, не останавливая `majestic` (1.0.104).
- **Anyka ak3918ev200_lite** (`7600ebe0`, PR #3333): шрифт OSD.
- **Anyka OSDRV AK3918AV100** (`f3cf5b8a`, PR #3329): датчик температуры SoC `ak_tsensor`.
- **SigmaStar ssc359g_lite** (`997abd01`, PR #3334): `majestic` из коробки (OpenIPC/majestic#494).
- **HiSilicon Hi3519DV500** (`49ac3cd5`, PR #3336): `dtoverlay=` для device tree overlays.
- **HiSilicon Hi3519DV500** (`3ca43299`, PR #3337): SDIO Wi-Fi RTL8733BS — драйвер, `cfg80211`, `wpa_supplicant`.
- **S30customizer** (`b0f8cc22`, PR #3311): ошибки кастомайзера теперь пишутся в лог.
- **HiSilicon OpenSDK** (`1a7fde6c`, PR #3335): обновлён до `33dc600` — линия IMX335 WDR больше не пульсирует с чёрным небом на закате; вендорские блобы на neo-ядрах.
- **SigmaStar OSDRV Infinity6C** (`1d163f93`, PR #3340): текстовая настройка SC450AI как база для тюнинга.
- **Fullhan FH8856V100_lite** (`aa4e218b`, PR #3341): драйвер MT7601U и GPIO для пинов `GPION`.
- **CI** (`1fa6d919`, PR #3343): PR больше не собирает все платы.
- **motors** (`720c309d`, PR #3342): опция для мотора диафрагмы `ms41909-lens`.
- **SigmaStar OSDRV Mercury6** (`cd97dc1e`, PR #3344): дневная/ночная настройка GC5623 в текстовом виде.
- **Xiongmai OpenSDK** (`acc97e68`, PR #3345): обновлён до `a422485`, открыт H.265 без `mve_rsrc.ko`, открытый AE на всех сенсорах.
- **Grainmedia OSDRV GM8136** (`70696546`, PR #3348): аудиокодек продолжает работать на GM8135.
- **gpio-motors** (`c2122575`, PR #3351): запрет запуска нового движения, пока выполняется предыдущее.
- **SigmaStar OSDRV Infinity6C** (`aff62f3d`, PR #3352): SC450AI — более светлые тени и мягкие края.
- **Ingenic** (`2a422d21`, PR #3353): `dtoverlay=` для T40 и T41.
- **Vigil** (`3e238769`, PR #3354): `S95vigil` сохраняет на флеш причину смерти `vigild`.
- **SigmaStar OpenSDK** (`91ec7719`, PR #3356): обновлён до `f66e5db`, тише лог декодера на infinity2m.
- **HiSilicon Hi3516CV300** (`519cf2ee`, PR #3355): открытый драйвер IMX291 с рабочим WDR и его IQ-тюнинг.

Изменения `sysupgrade` (1.0.104), `S30customizer` и `gpio-motors` общие и могут касаться всех платформ; остальные относятся к другим SoC, сенсорам и драйверам и на поведение GK7205V500 напрямую не влияют — они попали в образ потому, что форк синхронизирован с upstream.

Сборки публикуются в **Releases** как `nightly-bisect-<sha7>-<дата>-<время>`;
последняя удачная сборка помечается как **Latest**.

## Готовые образы

- Страница релизов: https://github.com/dimarik664422/firmware/releases
- Постоянная ссылка на NOR-образ:
  https://github.com/dimarik664422/firmware/releases/latest/download/openipc.gk7205v500-nor-ultimate-split.tgz

## Установка

### 1. Проверить, что камера — та самая

По SSH на камере:

```sh
ipcinfo --soc
uname -a
cat /proc/mtd
cat /proc/cmdline
```

Ожидается Goke GK7205V500, `mtd0` с именем `boot` размером `00040000`,
`firmware` около `0xfb0000` и `sfc` в `mtdparts`.

### 2. Обновление с OpenIPC (split-разметка)

Если камера уже на OpenIPC с современным U-Boot (split-разметка):

```sh
sysupgrade --url=https://github.com/dimarik664422/firmware/releases/latest/download/openipc.gk7205v500-nor-ultimate-split.tgz
```

### 3. Если sysupgrade пишет про несовместимую разметку

Ошибка вида «The bootloader passes the kernel a flash layout this upgrade
cannot turn into the split one» означает, что стоит старый загрузчик. Нужно
сначала заменить U-Boot на OpenIPC U-Boot для NOR:

```sh
cat /proc/mtd                 # mtd0 = boot, 00040000 (256 КБ)
dd if=/dev/mtd0 of=/tmp/uboot-old.bin
wget -O /tmp/uboot.bin https://github.com/OpenIPC/u-boot-xmedia/releases/latest/download/u-boot-gk7205v500-nor.bin
flashcp -v /tmp/uboot.bin /dev/mtd0 && sync
reboot
```

После перезагрузки повторить `sysupgrade --url=…`.

> Запись загрузчика — единственная операция, при обрыве питания дающая
> кирпич. Убедитесь в стабильном питании; восстановление — UART + TFTP или
> программатор CH341A. Если не уверены — оставайтесь на текущей прошивке.

### 4. Настройка Wi-Fi после прошивки

Через SSH:

```sh
fw_setenv wlandev atbm603x-generic-usb
fw_setenv wlanssid "ВАШ_SSID"
fw_setenv wlanpass "ВАШ_ПАРОЛЬ"
reboot
```

Или через WebUI: **Network → Wireless adapter → `atbm603x-generic-usb`**,
затем Wi-Fi network (SSID и пароль).

Проверка:

```sh
ip link show wlan0
iw dev wlan0 link
wpa_cli -i wlan0 scan_results | head
```

### Если Wi-Fi подключился, а Scan в WebUI пустой

Проверьте, не перекрывает ли файлы образа старый оверлей:

```sh
find /overlay -type f 2>/dev/null | grep -Ei 'wlan|wpa'
rm -f /overlay/root/etc/network/interfaces.d/wlan0
sync
reboot
```

После ребута:

```sh
head -3 /tmp/wpa_supplicant.conf
wpa_cli -i wlan0 status
wpa_cli -i wlan0 scan_results
```

## Важно

- **Не включайте автоматические обновления в WebUI.** Штатный автообновлятор
  поставит официальный образ без драйвера ATBM603x и без `wpa_supplicant` —
  Wi-Fi пропадёт. Обновляйтесь только образом из этого форка.
- Настройки Wi-Fi (`wlandev`, `wlanssid`, `wlanpass`) хранятся в u-boot env и
  переживают `sysupgrade`.
- Это не официальная сборка OpenIPC; автор форка не несёт гарантий.
  Исходный код и изменения распространяются на условиях лицензии OpenIPC.

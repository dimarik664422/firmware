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

В сборке **ad8aeee** подтянуты 10 изменений upstream:

- **Novatek OpenSDK** (`1406b8f`, PR #3317): обновлён `opennovatek` до `d98f3e1`, HDMI-звук через `nvt_hdmi20`.
- **Novatek OSDRV NT9856x** (`e4effdd`, PR #3322): добавлен сенсор SC2336, драйвер собирается из исходников.
- **Fullhan OpenSDK** (`fa5eaf3`, PR #3315): поддержка SOI JX-K05 на FH885x V100, сборка из исходников.
- **sysupgrade** (`a248694`, PR #3321): `-ub` выбирает способ по `ipcinfo` и реальной разметке флеша.
- **rtl88x2cu-openipc** (`ecdf768`, PR #3299): драйвер собирается с оптимизацией под размер.
- **sysupgrade** (`b0a7804`, PR #3310): при неизвестном размере распаковки образ ставится через MMZ (1.0.103).
- **majestic-af** (`8f42cf9`, PR #3323): обновлён до `fbb9ee7`, исправлен возврат home после перезагрузки.
- **SigmaStar** (`59fa3ab`, PR #3296): SC2231 загружается как sc2235e, `gpio-motors` умеет инвертировать ось.
- **HiSilicon recorders** (`26422ad`, PR #3324): сброс boot counter U-Boot и сохранение логов падений.
- **CI matrix** (`bf25a39`, PR #3327): ночные сборки рекордеров XM85xx.

Изменения `sysupgrade` касаются всех платформ; остальные относятся к другим платформам, сенсорам и драйверам и на поведение GK7205V500 напрямую не влияют — они попали в образ потому, что форк синхронизирован с upstream.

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

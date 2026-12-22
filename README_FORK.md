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

В сборке **76b90f6** подтянуты три изменения upstream:

- **Xiongmai DVR** (`3d079f0`, PR #3309): обновлён `openxiongmai` (SDK), добавлено управление питанием USB на платформах **XM8536D** и **XM8536E**.
- **Vigil** (`95efbbd`, PR #3313): `S95vigil stop` теперь ждёт до 30 секунд, пока убитый `vigild` действительно завершится, и отдельно ждёт супервизора. Это лечит ложное «FAIL» при остановке на медленном или почти полном диске.
- **SigmaStar OpenSDK** (`be57239`, PR #3314): обновлён `opensigmastar` до `669fbe5`; задача `HDMITx_Task` выведена из load average.

Эти изменения относятся к Xiongmai, SigmaStar и Vigil и не меняют поведение GK7205V500 — они попали в образ потому, что форк синхронизирован с upstream.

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

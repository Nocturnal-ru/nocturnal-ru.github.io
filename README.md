# Nocturnal — сетевые инструменты

Вспомогательные инструменты для OpenWrt, VPS и работы с конфигурациями sing-box / Xray. Источники и генераторы списков вынесены в отдельный репозиторий [itdog-inside-russia-list-to-json](https://github.com/Nocturnal-ru/itdog-inside-russia-list-to-json).

## Конвертер VLESS / XHTTP

[Открыть VLESS-XHTTP converter для sing-box extended](https://nocturnal-ru.github.io/VLESS-XHTTP_converter_sbe.html) ([исходный HTML](VLESS-XHTTP_converter_sbe.html)).

* Обновлён для sing-box extended 1.14.1-extended-2.7.2.
* Совместимость с Xray > 26.7.28 (по описанию исходной версии).

## OpenWrt: отключение IPv6

[`owrt_tune.sh`](scripts/openwrt/owrt_tune.sh) — отдельный вспомогательный скрипт для OpenWrt. Он отключает IPv6 для LAN/WAN, DHCPv6/RA и ULA, включает фильтрацию AAAA в dnsmasq, отключает `odhcpd`, задаёт sysctl-параметры и перезапускает сеть.

> [!WARNING]
> Скрипт изменяет сетевую конфигурацию OpenWrt и перезапускает сеть. Перед использованием желательно иметь резервную копию конфигурации и локальный доступ к роутеру.

Запуск напрямую:

```sh
sh <(wget -O - https://raw.githubusercontent.com/Nocturnal-ru/nocturnal-ru.github.io/main/scripts/openwrt/owrt_tune.sh)
```

или с предварительным скачиванием:

```sh
wget -O /tmp/owrt_tune.sh https://raw.githubusercontent.com/Nocturnal-ru/nocturnal-ru.github.io/main/scripts/openwrt/owrt_tune.sh
sh /tmp/owrt_tune.sh
rm /tmp/owrt_tune.sh
```

## OpenWrt: обновление AmneziaWG

[`awg-openwrt-updater.sh`](scripts/openwrt/awg-openwrt-updater.sh) обновляет уже установленные пакеты [awg-openwrt](https://github.com/Slava-Shchipunov/awg-openwrt): сравнивает версии с GitHub Releases, проверяет зависимости перед установкой и по умолчанию сохраняет резервную копию сетевых настроек в `/root/awg-backups/`. Конфигурацию интерфейсов скрипт не меняет.

Обновление (с подтверждением и резервным копированием):

```sh
sh <(wget -O - https://raw.githubusercontent.com/Nocturnal-ru/nocturnal-ru.github.io/main/scripts/openwrt/awg-openwrt-updater.sh)
```

Проверка без установки:

```sh
sh <(wget -O - https://raw.githubusercontent.com/Nocturnal-ru/nocturnal-ru.github.io/main/scripts/openwrt/awg-openwrt-updater.sh) --check
```

Поддерживаются OpenWrt с `opkg` (`.ipk`, в частности 24.10.x); OpenWrt 25.x с `apk` пока не поддерживается. При обновлении модуля ядра рекомендуется контролируемая перезагрузка и проверка туннеля. Формат `<(…)` требует поддержки process substitution командной оболочкой, из которой запускается команда.

## VPS: WARP через WireGuard (distillium)

[`vps_warp_distillium.sh`](scripts/vps/vps_warp_distillium.sh) — упрощённый установщик нативного WARP-интерфейса для **Debian/Ubuntu с systemd** по мотивам [distillium/warp-native](https://github.com/distillium/warp-native). Используется штатный `wg-quick@distillium.service` и конфигурация `/etc/wireguard/distillium.conf`.

**Отличия от оригинала:** нет регистрации аккаунта, `wgcf`, kill switch, watchdog, изменения DNS сервера VPS или маршрута по умолчанию. Ключи и рабочий endpoint заранее получаются через [warpscout](https://github.com/vernette/warpscout). Скрипт ставит только недостающие `wireguard-tools` / `iproute2` через apt; сохраняет параметры warpscout, удаляет `DNS` и принудительно выставляет `Table = off`. Конфиги с командами `PostUp` / `PreUp` и с AmneziaWG-полями отклоняются.

### Установка

1. На компьютере с **warpscout** создай конфиг стандартного **WireGuard** (не AmneziaWG):

   ```bash
   warpscout scan -p wg -P -exclude-node DME -conf distillium.conf -table-off -no-dns
   ```

   `-p wg` принципиален: штатный `wg-quick` не поддерживает параметры `Jc/Jmin/Jmax/S1/S2/H1-H4`, которые присутствуют у `-p awg`. Если обычный WG блокируется на выбранной сети, этот установщик сам по себе блокировку не устранит. Если IPv6 на VPS полностью отключён, убери IPv6-адрес из `Address` и IPv6-префикс из `AllowedIPs` в исходном конфиге.

2. Скопируй конфиг на VPS, затем скачай и запусти скрипт **от root**:

   ```bash
   scp distillium.conf root@<VPS_IP>:/root/distillium.conf
   ```

   На VPS:

   ```bash
   curl -fsSLo /root/vps_warp_distillium.sh https://raw.githubusercontent.com/Nocturnal-ru/nocturnal-ru.github.io/main/scripts/vps/vps_warp_distillium.sh
   bash /root/vps_warp_distillium.sh --config /root/distillium.conf
   ```

   Если конфиг уже сохранён в `/etc/wireguard/distillium.conf`, можно запустить скрипт без `--config`. При замене существующего конфига другим файлом явно добавь `--replace`: будет создана резервная копия `distillium.conf.bak.*`, а при ошибке запуска прежний конфиг будет восстановлен. Исходный файл в `/root` после успешной установки лучше удалить или хранить с правами `0600`.

### Проверка и управление

```bash
systemctl status wg-quick@distillium
wg show distillium
ip -4 route show default
curl -4 --interface distillium --max-time 15 -fsS https://www.cloudflare.com/cdn-cgi/trace
```

Туннель должен быть активен, а `default route` VPS — остаться прежним. Для появления `latest handshake` нужен реальный трафик через туннель. Последняя команда проверяет выход через интерфейс, а не через обычный IP VPS. При ошибке смотри `journalctl -u wg-quick@distillium -n 100 --no-pager`.

Остановить / запустить / выключить автозапуск:

```bash
systemctl stop wg-quick@distillium
systemctl start wg-quick@distillium
systemctl disable wg-quick@distillium
```

Для **Xray-core, сервер** (3x-ui, outbound `freedom`) можно использовать привязку `sockopt.interface` к `distillium` и направлять на этот outbound только нужные домены:

```json
{
  "tag": "distillium",
  "protocol": "freedom",
  "settings": {
    "domainStrategy": "ForceIPv4"
  },
  "streamSettings": {
    "sockopt": {
      "interface": "distillium"
    }
  }
}
```

Это JSON outbound ядра Xray, **не** конфиг 3x-ui. Поскольку kill switch отсутствует, строгую гарантию отсутствия выхода вне туннеля такая схема не даёт; отдельно проверь поведение при остановке интерфейса. Скрипт не меняет сетевую конфигурацию Xray или firewall.

## OpenWrt: установщик sing-box extended (архив)

[sing-box-extended-install.sh](scripts/openwrt/sing-box-extended-install.sh) — интерактивный установщик и обновлятор бинарников sing-box extended / extended lite с механизмом rollback. Сейчас не используется; сохранён без изменения логики. Не является пакетным менеджером и может быть несовместим с актуальными версиями Podkop. Перед использованием учти, что скрипт отключает проверку TLS при загрузке.

[Подробная инструкция, требования и rollback](docs/openwrt-sing-box-extended.md).

## Списки маршрутизации

[Репозиторий списков](https://github.com/Nocturnal-ru/itdog-inside-russia-list-to-json) — пользовательские категории, JSON, GeoIP/GeoSite и генераторы.

[Domain Checker](https://nocturnal-ru.github.io/itdog-inside-russia-list-to-json/) — поиск доменов по спискам.

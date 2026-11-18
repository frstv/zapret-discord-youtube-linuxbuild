# zapret-discord-youtube для Linux

Порт [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube) на Linux. Сборка обходит DPI-блокировки Discord, YouTube и других сайтов из списков Flowseal. Внутри те же стратегии, списки доменов и Game Filter, что в Windows-версии, но вместо `winws.exe` и WinDivert работают `nfqws` из [bol-van/zapret](https://github.com/bol-van/zapret) и `nftables`.

Стратегии сконвертированы из Flowseal 1.10.4.

## Требования

- Linux на x86_64. В репозитории лежит статически собранный `nfqws` только под эту архитектуру.
- `nftables` (команда `nft`).
- `systemd`, если нужен автозапуск.
- `sudo` или права root для запуска.
- `curl` для команды `update-ipset` и `perl` для импорта стратегий. Для обычной работы они не нужны.

Обход работает только для исходящего трафика самого компьютера. Раздавать его другим устройствам через роутер или точку доступа эта сборка не умеет.

## Установка

```bash
git clone https://github.com/frstv/zapret-discord-youtube-linuxbuild.git
cd zapret-discord-youtube-linuxbuild
chmod +x zapret-linux service.sh install.sh uninstall.sh bin/nfqws tools/import-strategies.pl
```

Если `nftables` ещё не установлен:

```bash
sudo apt install nftables      # Debian, Ubuntu, Mint
sudo dnf install nftables      # Fedora
sudo pacman -S nftables        # Arch, Manjaro
```

Проверьте окружение и запустите стандартную стратегию `general`:

```bash
./zapret-linux diagnose
sudo ./zapret-linux start
./zapret-linux status
```

Чтобы выключить обход:

```bash
sudo ./zapret-linux stop
```

Включите в браузере или системе Secure DNS (DNS over HTTPS). Без него провайдер может подменять DNS-ответы, и обход не поможет.

## Команды

```text
./zapret-linux start | stop | restart | status   управление обходом
./zapret-linux run [стратегия]                   запуск в текущем терминале до Ctrl+C
./zapret-linux list                              список стратегий, текущая отмечена *
./zapret-linux select <стратегия>                выбрать стратегию
./zapret-linux game-filter <режим> [tcp] [udp]   режим: disabled, all, tcp, udp
./zapret-linux ipset-mode <none|loaded|any>      режим IPSet
./zapret-linux update-ipset                      скачать свежий IPSet от Flowseal
./zapret-linux test                              проверить все стратегии без запуска
./zapret-linux diagnose                          проверить nfqws, nftables, NFQUEUE и стратегии
```

`start`, `stop`, `restart` и `run` сами запрашивают `sudo`.

Если удобнее меню, как у `service.bat` в Windows-версии, запустите `./service.sh`.

## Как подобрать стратегию

У разных провайдеров работают разные стратегии. Всего их 22, и пробовать удобнее в терминале, без фонового запуска:

```bash
sudo ./zapret-linux run alt11
```

Откройте Discord или YouTube. Если всё грузится, остановите проверку через `Ctrl+C` и сохраните стратегию:

```bash
./zapret-linux select alt11
sudo ./zapret-linux restart
```

Если не помогло, пробуйте по порядку `general`, `alt`, `alt2` … `alt13`, потом `fake-tls-auto*`, `simple-fake*` и `exp`.

## Автозапуск

```bash
./install.sh
```

Установщик копирует сборку в `/opt/zapret-flowseal`, создаёт `zapret-flowseal.service`, включает его и запускает. После этого обход стартует вместе с системой.

```bash
systemctl status zapret-flowseal
sudo systemctl restart zapret-flowseal
journalctl -u zapret-flowseal -b
```

Сервис работает с копией в `/opt/zapret-flowseal`, а не с папкой, из которой вы ставили. Стратегию и списки после установки меняйте там:

```bash
sudo /opt/zapret-flowseal/zapret-linux select alt11
sudo systemctl restart zapret-flowseal
```

Повторный запуск `install.sh` перезапишет `/opt/zapret-flowseal` содержимым текущей папки, включая `config.env` и пользовательские списки.

Удаление сервиса:

```bash
./uninstall.sh
```

Папка `/opt/zapret-flowseal` при этом остаётся, чтобы не потерять ваши списки. Если она больше не нужна, удалите её сами:

```bash
sudo rm -rf /opt/zapret-flowseal
```

## Game Filter

Без Game Filter обход затрагивает только порты Discord и веб-трафик. Game Filter добавляет диапазоны портов, которые используют игры. Режимы те же, что в Windows-сборке:

```bash
./zapret-linux game-filter disabled                          # выключен
./zapret-linux game-filter all                               # TCP и UDP
./zapret-linux game-filter tcp 1024-1934,1936-65535          # только TCP, свои порты
./zapret-linux game-filter udp 1024-65535 1024-65535         # только UDP
sudo ./zapret-linux restart
```

Второй аргумент задаёт TCP-порты, третий UDP-порты. По умолчанию оба диапазона `1024-65535`.

## IPSet

Часть правил срабатывает не по доменам, а по IP-адресам из `lists/ipset-all.txt`. Режимы:

```bash
./zapret-linux ipset-mode none      # IP-адреса в обход не попадают (по умолчанию)
./zapret-linux ipset-mode loaded    # используется список Flowseal
./zapret-linux ipset-mode any       # под правило попадает любой адрес
./zapret-linux update-ipset         # скачать свежий список Flowseal
```

Режим `any` и широкий Game Filter могут задеть сайты и программы, которым обход не нужен. Если после их включения что-то перестало работать, верните `none` и `disabled`.

## Свои списки

Свои домены и адреса лучше добавлять в отдельные файлы, а основные списки Flowseal не трогать:

| Файл | Что в нём |
|---|---|
| `lists/list-general-user.txt` | домены, которые нужно пускать через обход |
| `lists/list-exclude-user.txt` | домены, которые обходить не нужно |
| `lists/ipset-exclude-user.txt` | IP-адреса и подсети, которые обходить не нужно |

Одна запись на строку. После правки выполните `sudo ./zapret-linux restart`.

## Как это работает

При запуске `zapret-linux` создаёт в nftables таблицу `inet zapret_flowseal`. Она отправляет в очередь NFQUEUE 200 исходящие пакеты на порты:

- TCP 80, 443, 2053, 2083, 2087, 2096, 8443;
- UDP 443, 19294–19344 и 50000–50100 (голос Discord);
- диапазоны Game Filter, если он включён.

`nfqws` забирает пакеты из очереди и меняет их по выбранной стратегии: дробит TLS ClientHello и подставляет поддельные QUIC- и UDP-пакеты из `bin/*.bin`. Остальной трафик идёт как обычно. У правил стоит флаг `bypass`, поэтому если `nfqws` упадёт, пакеты пойдут без изменений и сеть не пропадёт.

`stop` завершает `nfqws` и удаляет таблицу. Чужие правила nftables сборка не трогает.

Настройки хранятся в `config.env`. Стратегии лежат в `strategies/*.conf`, по одному аргументу `nfqws` на строку.

## Обновление стратегий из Flowseal

Когда у Flowseal выйдет новая версия, стратегии можно сконвертировать из его `.bat`-файлов:

```bash
git clone https://github.com/Flowseal/zapret-discord-youtube.git /tmp/flowseal
./tools/import-strategies.pl /tmp/flowseal strategies
./zapret-linux test
```

Скрипт знает имена стратегий из версии 1.10.4. Если появится стратегия с новым именем, он остановится с ошибкой `Unknown strategy name`. Её нужно добавить в таблицу `%aliases` в начале скрипта.

Списки из `lists/` и файлы `bin/*.bin` скрипт не обновляет, их нужно скопировать вручную.

## Если не работает

```bash
./zapret-linux diagnose
sudo nft list table inet zapret_flowseal
journalctl -u zapret-flowseal -b
```

- `Permission denied` при запуске: не выполнен `chmod +x` из раздела «Установка».
- `nfqws завершился сразу после запуска`: возможно, очередь NFQUEUE 200 уже занята другим zapret. Остановите его или поменяйте `QUEUE_NUM` в `config.env`.
- Всё запущено, но сайты не открываются: смените стратегию и проверьте, что включён DNS over HTTPS.
- После `ipset-mode any` или Game Filter перестали работать другие сайты: верните `ipset-mode none` и `game-filter disabled`.

## Лицензия и авторы

MIT, см. [LICENSE.txt](LICENSE.txt).

- [bol-van/zapret](https://github.com/bol-van/zapret): `nfqws` и сама техника обхода.
- [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube): стратегии, списки доменов и IP, файлы `bin/*.bin`.
- Linux-порт: [frstv](https://github.com/frstv).

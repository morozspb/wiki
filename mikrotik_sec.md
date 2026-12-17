
### Check update
/system package update check-for-updates
### Отключить сервисы
/ip service set telnet disabled=yes
/ip service set ftp disabled=yes
/ip service set www disabled=yes
/ip service set www-ssl disabled=yes
/ip service set winbox disabled=no
/ip service set api disabled=yes
/ip service set api-ssl disabled=no

/ip service disable telnet,ftp,www,www-ssl,api,api-ssl

### Реализация Security port на коммутаторах mikrotik.
1. Отключить на порту обучение и неизвестный одноадресный флуд.

 add bridge=BridgeMain comment=defconf interface=ether40 learn=no pvid=3718 unknown-unicast-flood=no

2. Добавить хост, обязательно указать  interface, mac, vlan.

interface bridge host add bridge=BridgeMain interface=ether40 mac-address=B0:00:00:00:00:94 vid=3718
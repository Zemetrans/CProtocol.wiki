Для того, что запустить AllJoyn standalone router с необходимыми пользователю настройками требуется:

1) Создать конфигурационный файл в формате XML. Ниже представлен пример, добавляющий к базовым настройкам способность слушать серийный интерфейс:    
    
    <busconfig>    
        <type>alljoyn</type>
        <listen>unix:abstract=alljoyn</listen>
        <listen>slap:type=can,dev=vcan0,self_can_id=0x3BA,peer_can_id=0x4BA,baud=1000000</listen>
        <listen>tcp:iface=*,port=9955</listen>
        <listen>udp:iface=*,port=9955</listen>
        <limit name="auth_timeout">20000</limit>
        <limit name="max_incomplete_connections">48</limit>
        <limit name="max_completed_connections">64</limit>
        <limit name="max_remote_clients_tcp">48</limit>
        <limit name="max_remote_clients_udp">48</limit>
    </busconfig>

2) Запустить standalone router вместе с созданным конфигурационным файлом:

`$ ./alljoyn-daemon --config-file=./SLAPconf.xml`

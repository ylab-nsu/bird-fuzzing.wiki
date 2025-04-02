# Как сбилдить bird
## Зависимости
`sudo apt update -y`  
`sudo apt install build-essential bison m4 flex -y`  
`sudo apt install libncurses5-dev libncursesw5-dev libreadline-dev libssh-dev -y`  
для документации - `sudo apt install linuxdoc-tools texlive -y`  
##
клонируем репу - `git clone https://gitlab.nic.cz/labs/bird.git`  
github зеркало - `git clone https://github.com/CZ-NIC/bird.git`  
переходим в папку bird'a - `cd bird`  
переключаемся на стабильную версию - `git checkout v2.15.1`  
`sudo apt install autoconf automake -y` -> `autoreconf` -> `./configure`  
должен быть какой-то такой вывод: 
```     
    BIRD was configured with the following options:
        Source directory:	.
        Object directory:	obj
        Iproute2 directory:	/etc/iproute2
        System configuration:	./sysdep/cf/linux.h
        Debugging:		no
        Compact tries:		no
        POSIX threads:		yes
        Routing protocols:	aggregator bfd babel bgp l3vpn mrt ospf perf pipe radv rip rpki static
        LibSSH support in RPKI:	yes
        Kernel MPLS support:	yes
        Client:			yes
```
`make`  
`sudo make install`  
`sudo bird`  
`sudo apt install btop -y`  
`btop`  
в строке filter воодим bird, если есть значит всё в рабочем состоянии
ну или `ps aux | grep bird`  
доп проверка:  
`sudo birdc` -> `show status`  


Для запуска тестов требуется clang 
`sudo apt install clang -y`
После можно воспользоваться скриптом
`./nest/fuzz/build.sh` - из корневой папки проекта
`./obj/nest/fuzz/{TEST_FILE}` - запуск тестов


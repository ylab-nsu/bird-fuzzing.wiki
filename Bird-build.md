# Как сбилдить bird
## Зависимости
`sudo apt update`  
`sudo apt install build-essential bison m4 flex`  
`sudo apt install libncurses5-dev libncursesw5-dev libreadline-dev libssh-dev`  
для документации - `sudo apt install linuxdoc-tools texlive`  
##
клонируем репу - `git clone https://gitlab.nic.cz/labs/bird.git`  
github зеркало - `git clone https://github.com/CZ-NIC/bird.git`  
переходим в папку bird'a - `cd bird`  
переключаемся на стабильную версию - `git checkout v2.15.1`  
`sudo apt install autoconf automake` -> `autoreconf` -> `./configure`  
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
`sudo apt install btop`  
`btop`  
в строке filter воодим bird, если есть значит всё в рабочем состоянии
ну или `ps aux | grep bird`  
доп проверка:  
`sudo birdc` -> `show status`  


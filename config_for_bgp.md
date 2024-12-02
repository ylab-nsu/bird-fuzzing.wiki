Для работы нам нужно создать 2 контейнера с bird, и затем подключить их в одну сеть (как это сделать смотрите в [гайде для топологии](https://github.com/ViktorPetrovichBarinov/BIRD_FUZZING_TESTING/blob/main/%D0%A2%D0%BE%D0%BF%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%8F%20%D1%81%D0%B5%D1%82%D0%B8%20%D0%B3%D0%B0%D0%B9%D0%B4%20(1).md))

затем с помощью команды

```sudo docker network inspect имя_сети```

мы знаём ip наших контейнеров, они нам нужны для прописывания конфигурации

сам файл:

```
log syslog all;

router id ip_1;  # IP-адрес контейнера bird

protocol device {
        scan time 10;
}

protocol direct {
        disabled;
}

protocol kernel {
        ipv4 {
                import none;
                export none;
        };
}

# BGP peer
protocol bgp uplink {
      local ip_1 as as_1;  # IP и AS для bird
      neighbor 1p_2 as as_2;  # IP и AS для bird2

      ipv4 {
              import filter {accept;};
              export filter {accept;};
      };
}

```

ip_1, ip_2 - айпи наших контейнеров с bird

as_1, as_2 - AS номера, as_1 = 65001, as_2 = 65002

Для другого контейнера надо соответственно поменять все эти значения, то есть ip_1 заменить на ip_2 и as_1 на as_2

Проверить работу можно через birdc show protocols, там должен быть Estabilished
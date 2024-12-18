### 0) Нужные вещи для запуска
- **Docker**
- **Docker Compose**

---

### 1) Сборка проекта
Надо перейти в корень проекта и написать:
   ```docker-compose build```
### 2) Запуск контейнеров
Для запуска всех сервисов выполните:

```docker-compose up -d```

также можно одной командой ```docker-compose up --build -d```

Здесь мы делаем следующие:

* Создаем сеть **fuzz_bird_network**.
* Запускаем два контейнера: 
**bird-container-test**
**fuzzer-container**

### may be useful
#### Вход в контейнеры
* Вход в bird-container:
```docker exec -it bird-container-test /bin/bash```
* Вход в fuzzer-container:
```docker exec -it fuzzer-container /bin/bash```

также для настройки ssh надо зайти в контейнер берда и прописать ```/usr/sbin/sshd -D &```

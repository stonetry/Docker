# **Report "Simple Docker"**

1. [Готовый докер](#part-1-готовый-докер)
2. [Операции с контейнером](#part-2-операции-с-контейнером)
3. [Мини веб-сервер](#part-3-мини-веб-сервер)
4. [Свой докер](#part-4-свой-докер)
5. [Dockle](#part-5-dockle)
6. [Базовый Docker Compose](#part-6-базовый-docker-compose)

## Part 1. Готовый докер

- Взял официальный докер-образ с nginx и выкачал его при помощи `sudo docker pull nginx`.

![](screens/Screenshot%202025-06-17%20at%208.50.52 PM.png)

- Проверил наличие докер-образа через `sudo docker images`.

![](screens/Screenshot%202025-06-20%20at%208.05.24 PM.png)

- Запустил докер-образ через `sudo docker run -d [image_id|repository]`.

![](screens/Screenshot%202025-06-20%20at%208.12.54 PM.png)

- Проверил, что образ запустился через `sudo docker ps`.

![](screens/Screenshot%202025-06-20%20at%208.13.14 PM.png)

- Посмотрел информацию о контейнере через `sudo docker inspect [container_id|container_name]`.

![](screens/Screenshot%202025-06-20%20at%208.20.09 PM.png)

![](screens/Screenshot%202025-06-20%20at%208.20.40 PM.png)

![](screens/Screenshot%202025-06-20%20at%208.20.53 PM.png)

![](screens/Screenshot%202025-06-20%20at%208.21.20 PM.png)

![](screens/Screenshot%202025-06-20%20at%208.21.36 PM.png)

![](screens/Screenshot%202025-06-20%20at%208.21.57 PM.png)

![](screens/Screenshot%202025-06-20%20at%208.22.28 PM.png)

![](screens/Screenshot%202025-06-20%20at%208.22.40 PM.png)

- По выводу команды определил и поместил в отчёт размер контейнера, список замапленных портов и ip контейнера.

  - ExposedPorts: 80 tcp

  - IPAddress: 172.17.0.2

  - Size: 67108864

- Остановил докер контейнер через `sudo docker stop [container_id|container_name]` и проверил, что контейнер остановился через `sudo docker ps`.

![](screens/Screenshot%202025-06-20%20at%208.56.56 PM.png)

- Запустил докер с портами 80 и 443 в контейнере, замапленными на такие же порты на локальной машине, через команду `sudo run`.

![](screens/Screenshot%202025-06-20%20at%209.01.59 PM.png)

- Проверил, что в браузере по адресу localhost:80 доступна стартовая страница nginx.

![](screens/Screenshot%202025-06-20%20at%209.04.21 PM.png)

- Перезапустил докер контейнер через `sudo docker restart [container_id|container_name]`.

![](screens/Screenshot%202025-06-20%20at%209.11.46 PM.png)

- Проверил через команду `sudo docker ps`, что контейнер запустился.

![](screens/Screenshot%202025-06-20%20at%209.12.00 PM.png)

![](screens/Screenshot%202025-06-20%20at%209.13.34 PM.png)

## Part 2. Операции с контейнером

- Прочитал конфигурационный файл nginx.conf внутри докер контейнера через команду `sudo docker exec`.

![](screens/Screenshot%202025-06-22%20at%201.46.28 PM.png)

![](screens/Screenshot%202025-06-22%20at%201.47.00 PM.png)

- Создал на локальной машине файл **nginx.conf**.

![](screens/Screenshot%202025-06-22%20at%201.56.31 PM.png)

- Настроил в нем по пути /status отдачу страницы статуса сервера nginx.

![](screens/Screenshot%202025-06-22%20at%202.26.55 PM.png)

- Скопировал созданный файл nginx.conf внутрь докер-образа через команду `sudo docker cp`.

![](screens/Screenshot%202025-06-22%20at%202.30.25 PM.png)

- Перезапустил nginx внутри докер-образа через команду `sudo docker exec`.

![](screens/Screenshot%202025-06-22%20at%202.45.13 PM.png)

  - Флаг -s у команды nginx означает "send signal" (отправить сигнал) процессу nginx. Он используется для управления запущенным сервером nginx, позволяя посылать ему различные сигналы для выполнения определённых действий.

- Проверил, что по адресу localhost:80/status отдается страничка со статусом сервера nginx.

![](screens/Screenshot%202025-06-22%20at%202.58.52 PM.png)

- Экспортировал контейнер в файл **container.tar** через команду `sudo export` и посмотрел через команду `ls -a`.

![](screens/Screenshot%202025-06-22%20at%203.31.55 PM.png)

- Остановил контейнер.

![](screens/Screenshot%202025-06-22%20at%203.35.16 PM.png)

- Удалил остановленный контейнер.

![](screens/Screenshot%202025-06-22%20at%203.44.01 PM.png)

- Удалил образ через `sudo docker rmi [image_id|repository]`, не удаляя перед этим контейнеры, для этого заново запустил контейнер.

![](screens/Screenshot%202025-06-22%20at%203.46.54 PM.png)

- Импортировал контейнер обратно через команду `sudo import`.

![](screens/Screenshot%202025-06-22%20at%206.40.16 PM.png)

- Запустил импортированный контейнер.

![](screens/Screenshot%202025-06-22%20at%206.42.56 PM.png)

- Проверил, что по адресу localhost:80/status отдается страничка со статусом сервера nginx.

![](screens/Screenshot%202025-06-22%20at%206.46.17 PM.png)

## Part 3. Мини веб-сервер

- Написал мини-сервер на C и FastCgi, который будет возвращать простейшую страничку с надписью Hello, World!.

![](screens/Screenshot%202025-06-23%20at%206.43.40 PM.png)

- Запустил написанный мини-сервер через spawn-fcgi на порту 8080.

![](screens/Screenshot%202025-06-30%20at%209.39.02 PM.png)

- Написал свой nginx.conf, который будет проксировать все запросы с 81 порта на 127.0.0.1:8080.

![](screens/Screenshot%202025-06-30%20at%209.49.27 PM.png)

- Запустил локально nginx с написанной конфигурацией.

![](screens/Screenshot%202025-06-30%20at%2010.17.07 PM.png)

- Проверил, что в браузере по localhost:81 отдается написанная тобой страничка.

![](screens/Screenshot%202025-06-30%20at%2010.14.50 PM.png)

- Положил файл nginx.conf по пути ./nginx/nginx.conf.

![](screens/Screenshot%202025-07-01%20at%201.55.49 PM.png)

## Part 4. Свой докер

- Написал свой докер-образ, который собирает исходники мини сервера на FastCgi из Части 3, запускает его на 8080 порту, копирует внутрь образа написанный ./nginx/nginx.conf и запускает nginx.

![](screens/Screenshot%202025-07-01%20at%204.53.38 PM.png)

- Собери написанный докер-образ через docker build при этом указав имя и тег, для этого написал скрипт **build.sh**, и запустил собранный докер-образ с маппингом 81 порта на 80 на локальной машине и маппингом папки ./nginx внутрь контейнера по адресу, где лежат конфигурационные файлы nginx'а 

![](screens/Screenshot%202025-07-01%20at%204.56.43 PM.png)

- Проверил через `sudo docker images`, что все собралось корректно.

![](screens/Screenshot%202025-07-01%20at%204.58.25 PM.png)

- Проверил, что по localhost:80 доступна страничка написанного мини сервера.

![](screens/Screenshot%202025-07-01%20at%205.07.38 PM.png)

- Дописал в ./nginx/nginx.conf проксирование странички /status, по которой надо отдавать статус сервера nginx.

![](screens/Screenshot%202025-07-01%20at%205.04.18 PM.png)

- Пересобрал докер-образ, также проверил, что теперь по localhost:80/status отдается страничка со статусом nginx.

![](screens/Screenshot%202025-07-01%20at%205.10.09 PM.png)

## Part 5. Dockle

- Установил dockle

![](screens/Screenshot%202025-07-01%20at%206.49.06 PM.png)

- Просканировал образ из предыдущего задания через `sudo dockle [image_id|repository]`.

![](screens/Screenshot%202025-07-01%20at%207.09.06 PM.png)

![](screens/Screenshot%202025-07-01%20at%207.10.11 PM.png)

- Исправил образ так, чтобы при проверке через dockle не было ошибок и предупреждений, для этого изменил скрипт dockle_check.sh, а также внес изменения в Dockerfile.

![](screens/Screenshot%202025-07-01%20at%207.21.40 PM.png)

  - Скрипт dockle_check.sh

![](screens/Screenshot%202025-07-01%20at%207.41.05 PM.png)

![](screens/Screenshot%202025-07-01%20at%207.41.16 PM.png)

  - Dockerfile

![](screens/Screenshot%202025-07-01%20at%207.40.23 PM.png)

  - Псоле исправления ошибок

## Part 6. Базовый Docker Compose

- Написал файл docker-compose.yml, с помощью которого:

  - 1) Поднял докер-контейнер из Части 5

  - 2) Поднял докер-контейнер с nginx, который будет проксировать все запросы с 8080 порта на 81 порт первого контейнера.

  ![](screens/Screenshot%202025-07-04%20at%203.58.04 PM.png)

  ![](screens/Screenshot%202025-07-04%20at%203.58.17 PM.png)
    
    - Измененный Dockerfile

  ![](screens/Screenshot%202025-07-04%20at%203.58.11 PM.png)

    - Измененный nginx.conf

- Собрал и запустил проект с помощью команд `docker-compose build` и `docker-compose up`.

![](screens/Screenshot%202025-07-04%20at%203.59.23 PM.png)

- Проверил, что в браузере по localhost:80 отдается написанная мной страничка, как и ранее.

![](screens/Screenshot%202025-07-04%20at%203.58.42 PM.png)
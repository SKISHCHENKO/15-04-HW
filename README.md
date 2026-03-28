# Домашнее задание к занятию «Оркестрация группой Docker контейнеров на примере Docker Compose»

## Задача 1 

Сценарий выполнения задачи:  

Установите docker и docker compose plugin на свою linux рабочую станцию или ВМ.  
Если dockerhub недоступен создайте файл /etc/docker/daemon.json с содержимым: {"registry-mirrors": ["https://mirror.gcr.io", "https://daocloud.io", "https://c.163.com/", "https://registry.  docker-cn.com"]}  
Зарегистрируйтесь и создайте публичный репозиторий с именем "custom-nginx" на https://hub.docker.com (ТОЛЬКО ЕСЛИ У ВАС ЕСТЬ ДОСТУП);  
скачайте образ nginx:1.29.0;  
Создайте Dockerfile и реализуйте в нем замену дефолтной индекс-страницы(/usr/share/nginx/html/index.html), на файл index.html с содержимым:  
<html>  
<head>  
Hey, Netology  
</head>  
<body>  
<h1>I will be DevOps Engineer!</h1>  
</body>  
</html>  
Соберите и отправьте созданный образ в свой dockerhub-репозитории c tag 1.0.0 (ТОЛЬКО ЕСЛИ ЕСТЬ ДОСТУП).  
Предоставьте ответ в виде ссылки на https://hub.docker.com/<username_repo>/custom-nginx/general .  

## Ответ 1

Ссылка на https://hub.docker.com/

https://hub.docker.com/repository/docker/skishchenko/custom-nginx/general


## Задача 2

Запустите ваш образ custom-nginx:1.0.0 командой docker run в соответвии с требованиями:  
имя контейнера "ФИО-custom-nginx-t2"  
контейнер работает в фоне  
контейнер опубликован на порту хост системы 127.0.0.1:8080  
Не удаляя, переименуйте контейнер в "custom-nginx-t2"  
Выполните команду date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080  ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html  
Убедитесь с помощью curl или веб браузера, что индекс-страница доступна.  
В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.  

## Ответ 2

Скриншот выполнения задания

![Задание 2](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task2_1.png)

## Задача 3

Воспользуйтесь docker help или google, чтобы узнать как подключиться к стандартному потоку ввода/вывода/ошибок контейнера "custom-nginx-t2".  
Подключитесь к контейнеру и нажмите комбинацию Ctrl-C.  
Выполните docker ps -a и объясните своими словами почему контейнер остановился.  
Перезапустите контейнер  
Зайдите в интерактивный терминал контейнера "custom-nginx-t2" с оболочкой bash.  
Установите любимый текстовый редактор(vim, nano итд) с помощью apt-get.  
Отредактируйте файл "/etc/nginx/conf.d/default.conf", заменив порт "listen 80" на "listen 81".  
Запомните(!) и выполните команду nginx -s reload, а затем внутри контейнера curl http://127.0.0.1:80 ; curl http://127.0.0.1:81.  
Выйдите из контейнера, набрав в консоли exit или Ctrl-D.  
Проверьте вывод команд: ss -tlpn | grep 127.0.0.1:8080 , docker port custom-nginx-t2, curl http://127.0.0.1:8080. Кратко объясните суть возникшей проблемы.  
Это дополнительное, необязательное задание. Попробуйте самостоятельно исправить конфигурацию контейнера, используя доступные источники в интернете. Не изменяйте конфигурацию nginx и не удаляйте контейнер. Останавливать контейнер можно. пример источника  
Удалите запущенный контейнер "custom-nginx-t2", не останавливая его.(воспользуйтесь --help или google)  
В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.  

## Ответ 3

1. Как подключиться к стандартным потокам контейнера

Для подключения к STDIN/STDOUT/STDERR работающего контейнера используется: docker attach custom-nginx-t2

2. Почему контейнер остановился после Ctrl-C

Когда я выполняю: docker attach custom-nginx-t2

то подключаюсь к основному процессу контейнера.   
У nginx-контейнера основной процесс запущен как PID 1.  
При нажатии Ctrl-C сигнал передаётся именно этому основному процессу. Если основной процесс завершается, контейнер тоже останавливается.  

![Задание 3](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task3_0.png)

 В контейнере был изменён конфигурационный файл nginx: порт прослушивания изменён с 80 на 81. Однако проброс портов Docker был задан при создании контейнера как 127.0.0.1:8080:80. После изменения конфигурации nginx продолжил слушать порт 81, а Docker по-прежнему перенаправлял входящие подключения с хоста на внутренний порт 80. Из-за этого доступ к приложению через 127.0.0.1:8080 перестал работать.  

![Задание 3](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task3_1.png)

Скриншот консоли с командами

![Задание 3](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task3_2.png)

Для удаления запущенного контейнера используется команда docker rm -f, которая принудительно завершает контейнер и сразу удаляет его. Без флага -f удалить работающий контейнер невозможно.

## Задача 4

Запустите первый контейнер из образа centos c любым тегом в фоновом режиме, подключив папку текущий рабочий каталог $(pwd) на хостовой машине в /data контейнера, используя ключ -v.  
Запустите второй контейнер из образа debian в фоновом режиме, подключив текущий рабочий каталог $(pwd) в /data контейнера.  
Подключитесь к первому контейнеру с помощью docker exec и создайте текстовый файл любого содержания в /data.  
Добавьте ещё один файл в текущий каталог $(pwd) на хостовой машине.  
Подключитесь во второй контейнер и отобразите листинг и содержание файлов в /data контейнера.  
В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.  

## Ответ 4

![Задание 4](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task4_1.png)

## Задача 5

Создайте отдельную директорию(например /tmp/netology/docker/task5) и 2 файла внутри него. "compose.yaml" с содержимым:  
version: "3"  
services:  
  portainer:  
    network_mode: host  
    image: portainer/portainer-ce:latest  
    volumes:  
      - /var/run/docker.sock:/var/run/docker.sock  
"docker-compose.yaml" с содержимым:  

version: "3"  
services:  
  registry:  
    image: registry:2  

    ports:  
    - "5000:5000"  
И выполните команду "docker compose up -d". Какой из файлов был запущен и почему? (подсказка: https://docs.docker.com/compose/compose-application-model/#the-compose-file )

Отредактируйте файл compose.yaml так, чтобы были запущенны оба файла. (подсказка: https://docs.docker.com/compose/compose-file/14-include/)

Выполните в консоли вашей хостовой ОС необходимые команды чтобы залить образ custom-nginx как custom-nginx:latest в запущенное вами, локальное registry. Дополнительная документация: https://distribution.github.io/distribution/about/deploying/  

Откройте страницу "https://127.0.0.1:9000" и произведите начальную настройку portainer.(логин и пароль адмнистратора)

Откройте страницу "http://127.0.0.1:9000/#!/home", выберите ваше local окружение. Перейдите на вкладку "stacks" и в "web editor" задеплойте следующий компоуз:

version: '3'

services:  
  nginx:  
    image: 127.0.0.1:5000/custom-nginx  
    ports:  
      - "9090:80"  
Перейдите на страницу "http://127.0.0.1:9000/#!/2/docker/containers", выберите контейнер с nginx и нажмите на кнопку "inspect". В представлении <> Tree разверните поле "Config" и сделайте скриншот от поля "AppArmorProfile" до "Driver".  

Удалите любой из манифестов компоуза(например compose.yaml). Выполните команду "docker compose up -d". Прочитайте warning, объясните суть предупреждения и выполните предложенное действие. Погасите compose-проект ОДНОЙ(обязательно!!) командой.    

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод, файл compose.yaml , скриншот portainer c задеплоенным компоузом.

## Ответ 5

### Какой файл был запущен и почему

Будет выбран compose.yaml, потому что Docker Compose по умолчанию ищет файл compose.yaml или compose.yml, а старые имена docker-compose.yaml и docker-compose.yml поддерживаются только для обратной совместимости. Если одновременно есть оба варианта, Compose предпочитает именно канонический compose.yaml.  

То есть на этом шаге стартует только сервис portainer, а registry ещё не стартует.

Консоль с командами:  
![Задание 5](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task5_1.png)

Portainer c открытым Stack list  
![Задание 5](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task5_2.png)

Portainer с открытым Container list где виден задеплоенный custom-nginx  
![Задание 5](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task5_3.png)

Cкриншот от поля "AppArmorProfile" до "Driver"  
![Задание 5](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task5_4.png)
![Задание 5](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task5_5.png)

После удаления compose.yml будет:  
WARN[0000] Found orphan containers ([task5-portainer-1]) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up.  

Compose говорит: "У тебя раньше был сервис (portainer), но сейчас его нет в compose-файле — он стал orphan (осиротевший)"  

Скриншот:  
![Задание 5](https://github.com/SKISHCHENKO/15-04-HW/blob/main/img/task5_6.png)

Ссылка на файл:  
[compose.yaml](files/compose.yaml)
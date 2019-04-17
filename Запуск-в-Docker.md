1. Склонировать репозиторий проекта
2. Перейти в папку с репозиторием
3. Собрать _docker_ образ командой

```bash
docker-compose build
```

4. Создать _volume_, в котором персистентно будут храниться данные БД с помощью команды

```bash
docker volume create nosql1h19-report-stats-data
```

5. Запустить контейнер командой

```bash
docker-compose up -d
```

6. Перейти на **localhost:5000**

7. Для остановки контейнера выполнить команду

```bash
docker-compose stop
```
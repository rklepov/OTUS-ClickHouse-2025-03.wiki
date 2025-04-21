# Установка ClickHouse

Я работаю локально через [VirtualBox](https://www.virtualbox.org/) на Linux [CentOS 9](https://www.centos.org/stream9/).

## 1. Установка _ClickHouse_ через _Docker_ ([_Podman_](https://podman.io/))

Загружаем образ контейнера c сервером _ClickHouse_ с [Docker Hub](https://hub.docker.com/r/clickhouse/clickhouse-server/), запускаем контейнер, подключаемся к серверу, работающему внутри контейнера.

```shell
docker run -d --name my-clickhouse-server --ulimit nofile=262144:262144 clickhouse/clickhouse-server

docker ps

docker exec -it my-clickhouse-server clickhouse-client
```

![Install ClickHouse from docker image][Install_ClickHouse_from_docker_image]

## 2. Загрузка тестового датасета

Здесь загружаем датасет [**New York Taxi Data**](https://clickhouse.com/docs/getting-started/example-datasets/nyc-taxi) в соответствии с инструкциями на сайте. Для проверки успешности загрузки выполняем запрос:

```sql
SELECT count() FROM nyc_taxi.trips_small where payment_type = 1;
```

![Load New York Taxi Data test dataset][Load_New_York_Taxi_Data_test_dataset]

## 3. Проверка производительности

Для проверки производительности, в соответствии с рекомендацией со слайдов презентации соответствующего занятия, используем другой тестовый датасет: [**Cell Tower**](https://clickhouse.com/docs/getting-started/example-datasets/cell-towers):

```shell
echo "SELECT * FROM default.cell_towers LIMIT 10000000 OFFSET 10000000" | clickhouse-benchmark -i 10
```

![Performance benchmark with the default server parameters][Performance_benchmark_with_the_default_server_parameters]

## 4. Конфигурация

Исследуем [конфигурацию](https://kb.altinity.com/altinity-kb-setup-and-maintenance/altinity-kb-server-config-files/) сервера _ClickHouse_.

[Install_ClickHouse_from_docker_image]: https://github.com/rklepov/OTUS-ClickHouse-2025-03/blob/main/2025-04-09_Install/hw02/01_install.png
[Load_New_York_Taxi_Data_test_dataset]: https://github.com/rklepov/OTUS-ClickHouse-2025-03/blob/main/2025-04-09_Install/hw02/02_dataset.png
[Performance_benchmark_with_the_default_server_parameters]: https://github.com/rklepov/OTUS-ClickHouse-2025-03/blob/main/2025-04-09_Install/hw02/03_benchmark_default.png

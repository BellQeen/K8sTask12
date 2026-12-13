# Домашнее задание к занятию "`Troubleshooting`" - `Булаев Максим`

### Задание. При деплое приложение web-consumer не может подключиться к auth-db. Необходимо это исправить

1. Установить приложение по команде:
```
kubectl apply -f https://raw.githubusercontent.com/netology-code/kuber-homeworks/main/3.5/files/task.yaml
```
2. Выявить проблему и описать.
3. Исправить проблему, описать, что сделано.
4. Продемонстрировать, что проблема решена.

### Проблема 1

В манифесте указан образ:
```
image: radial/busyboxplus:curl
```

В Events есть конкретная ошибка:
```
schema 1 image manifests are no longer supported
```

То есть используемый образ имеет устаревший формат Schema 1, который современный container runtime не поддерживает.  
Для исправления заменим образ на современный busybox, а команду curl сохраним, установив его через пакетный менеджер.

![alt text](img/image1.png)

![alt text](img/image2.png)

### Проблема 2

![alt text](img/image3.png)

Сервис web-consumer находится в нэймспейсе web, а сервис auth-db — в нэймспейсе data. Короткое DNS имя auth-db не разрешается между разными нэймспейсами.

Правильный адрес сервиса: auth-db.data.svc.cluster.local

После замены старого адреса на корректный в деплойменте ошибка ушла.

![alt text](img/image4.png)

![alt text](img/image5.png)

# Домашнее задание к занятию "`Troubleshooting`" - `Булаев Максим`

### Задание. При деплое приложение web-consumer не может подключиться к auth-db. Необходимо это исправить

1. Установить приложение по команде:
```
kubectl apply -f https://raw.githubusercontent.com/netology-code/kuber-homeworks/main/3.5/files/task.yaml
```
2. Выявить проблему и описать.
3. Исправить проблему, описать, что сделано.
4. Продемонстрировать, что проблема решена.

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


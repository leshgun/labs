# Отчет по лабораторной работе 00

## Цель 

Разобраться с базовыми настройками Linux, создать персональный токен и 
скинуть его в соответтствующий файл, проверить на наличие библиотек и
скачать нужное

## Ход работы

### Привязка заполнение гугл формы и гитхаба 

Результат:логин leshgun

### Проверка наличия нужных библиотек
```
$ cmake --version
$ curl --version
$ git --version
$ g++ --version
$ hub --version
$ make --version
$ subl --version
$ tree --version
$ wget --version
$ openssl --version
```
Результат: все кроме curl не найдено

### Скачивание нужных файлов
для этого я использовал команду 

```shell 
$ sudo apt install -y build-essential cmake curl git wget tree openssl
$ sudo apt install hub --classic
```
проверка:
```shell
$ g++ --version && make --version &&cmake --version && gh --version
```

Результат:
```shell
g++ (Debian 14.2.0-19) 14.2.0
Copyright (C) 2024 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

GNU Make 4.4.1
Built for aarch64-unknown-linux-gnu
Copyright (C) 1988-2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
cmake version 3.31.6

CMake suite maintained and supported by Kitware (kitware.com/cmake).
gh version 2.92.0 (2026-04-28)
https://github.com/cli/cli/releases/tag/v2.92.0
```
### Создание персонализированного токена и введение его в файл
Переходим на сайт https://github.com/settings/tokens/nеw
Создаем токен (labs)
Сохраняем токен у себя

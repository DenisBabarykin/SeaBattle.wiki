# Компиляция библиотеки jpeg9a
**Лучше отключить антивирус (avast, например)**

1. Скачиваем [mingw-get-setup.exe][mingw-get], устанавливаем в папку C:\MinGW
2. Открываем MinGW Installation Manager
3. Щёлкаем на Basic Setup
4. Выбираем msys-base, щёлкнув в checkbox слева от названия пакета, выбрав Mark for installation
5. Щёлкаем в меню Installation -> Apply Changes -> Apply, далее происходит установка
6. После установки щёлкаем Close
7. Аналогично производим установку mingw32-base
8. Качаем [fstab][fstab], копируем его в C:\MinGW\msys\1.0\etc\
9. Качаем архив с исходным кодом библиотеки [jpegsr9a.zip][jpegsr9a]
10. Распаковываем этот архив
11. Запускаем C:\MinGW\msys\1.0\msys.bat, откроется окно терминала
12. Переходим, используя терминал, в папку с исходным кодом библиотеки (cd /c/Users/<имя пользователя>/Downloads/jpegsr9a/jpeg-9a)
13. Запускаем в терминале команду ./configure --prefix=/mingw
14. Открываем в блокноте jconfig.h
15. Меняем #undef HAVE_PROTOTYPES на #define HAVE_PROTOTYPES 1, сохраняем jconfig.h
16. Запускаем в терминале make, ждём окончания компиляции
17. Копируем полученные библиотеки libjpeg-9.dll, libjpeg.a, libjpeg.dll.a из подпапки .libs
18. Копируем заголовочные файлы из src\Client\libs-dir в папку \includes компилятора.

[mingw-get]: https://mega.nz/#F!awZB1B7b!MlUiXXei1i5AAQ6ph6R1AQ
[fstab]: https://mega.nz/#F!awZB1B7b!MlUiXXei1i5AAQ6ph6R1AQ
[jpegsr9a]: http://www.ijg.org/files/jpegsr9a.zip
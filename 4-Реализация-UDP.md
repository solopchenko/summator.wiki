## Реализация

- Приложение реализовал на языке C. 

- Протокол взаимодействия клиента и сервера UDP. 



* Запуск сервера осуществляется командой server;

* Запуск клиента осуществляется командой client "IP-адрес сервера".

Исходный код: [github](https://github.com/solopchenko/summator).

Компилировал и проверял на сервере университета (компилятор gcc, операционная система FreeBSD).

## Демонстрация работы

Клиент
![Клиент](https://raw.githubusercontent.com/solopchenko/summator/master/pics/client.png)

Сервер
![Сервер](https://raw.githubusercontent.com/solopchenko/summator/master/pics/server.png)

Тест проверок на клиенте:

Ошибка при вводе уже существующего числа.
![Ошибка при вводе уже существующего числа](https://raw.githubusercontent.com/solopchenko/summator/master/pics/error_2.png)

Ошибка при вводе чего-либо, отличного от целого числа.
![Ошибка при вводе чего-либо, отличного от целого числа](https://raw.githubusercontent.com/solopchenko/summator/master/pics/error_1.png)


## Список источников

Для реализации тестового задания пользовался следующими источниками информации:

* [Лабораторные работы по курсу "Операционные системы"](http://fet.aics.ru/os_lab.html);
* [Полный справочник по C](http://lord-n.narod.ru/download/books/walla/programming/Spr_po_C/main.htm).
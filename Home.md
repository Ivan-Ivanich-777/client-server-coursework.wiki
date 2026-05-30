# MathSolver Project

## Авторы проекта

| Имя | Роль | GitHub |
|-----|------|--------|
| Гусев Иван | Разработчик | [@Ivan-Ivanich-777](https://github.com/Ivan-Ivanich-777) |

## О проекте
Клиент-серверное приложение для построения графиков кусочно-заданной функции.

## Технологии
C++, Qt6, TCP, SQLite, Docker, Doxygen

## Год
2026
# Архитектура (MVC)
## Сервер
myserver.cpp - TCP интерфейс | servercore.cpp - логика | dbmanager.cpp - БД (Singleton)
## Клиент
authform - вход | taskform - задание | dashboardform - график | socketmanager - TCP (Singleton)
## Протокол
Разделитель: & | auth/reg/verify/forgot/reset/check/calc_table
# Сборка
Qt6 + MinGW64 + qmake
cd Server && qmake Server.pro && make
cd Client && qmake Client.pro && make
# Docker
docker build -t mathsolver-server .
docker run -p 33333:33333 mathsolver-server
# Math Solver

Клиент-серверное приложение для построения графиков кусочно-заданной функции.
f(x) = { x^2 (x<0); x^3-3x (0<=x<2); x^4-4x^3+4x^2 (x>=2) }

## Особые точки
Минимум: (0,0) | Максимум: (-1/√3, 2/(3√3)) | Перегиб: (1,1)

## Технологии
Сервер: C++ Qt6 TCP:33333 | Клиент: Qt6 Widgets | БД: SQLite | Почта: Gmail SMTP
# Протокол обмена (разделитель &)
auth&login&pass -> auth+/auth-
reg&login&pass&email -> code_sent -> verify&email&code -> reg+
forgot&login -> code_sent -> reset&login&code&newpass -> reset+
check&task&x&y -> check+/check-
calc_table&a&b&c -> table_data&...
![alt](url)
![alt](url)
# Введение

SWAT - дословно, в переводе - простое тестирование web приложений.

Фактически это DSL для написания smoke тестов и консольный клиент для их запуска.

Отличительными особенностями SWAT является простота использования и минимальный набор зависимостей, из которых только curl является условно непредустановленным пакетом для линукс систем.

SWAT был придуман как _практическая_ утилита, которой смогут воспользоваться как системные администраторы, далекие от глубин языка PERL, так и собственно разработчики web приложений.

DSL SWAT в первом приближении очень прост  в освоении, посудите сами:

Пусть у нас есть web приложение myapp.com  с набором роутов  _/hello_ и _/hello/world_ ,  доступных для запроса, требуется проверить что все они возвращают успешный http статус 200 OK.

С помощью SWAT это делается так:

Создать структуру проекта и описать роуты:

```
$ mkdir  myapp # создать папку для проекта
$ mkdir myapp/hello # создать роуты
$ mkdir myapp/hello/world
```

Определить ожидаемый контент:

```
$ echo 200 OK >> myapp/hello/get.txt
$ echo 200 OK >> myapp/hello/world/get.txt
```

Согласитесь, достаточно просто? Не трудно догадаться, что SWAT во время прогона тестов сделает два запроса  GET /hello и GET hello/world  и проверит что они вернули HTTP статус 200 OK.

Покажем все это на практике:

```
$ swat ./myapp http://myapp.com
/home/vagrant/.swat/reports/http://myapp.com/hello/00.t ........
# start swat for http://myapp.com//hello | is swat package 0
# swat version v0.1.19 | debug 0 | try num 2 | ignore http errors 0
ok 1 - successfull response from GET http://myapp.com/hello
# data file: /home/vagrant/.swat/reports/http://myapp.com//hello/content.GET.txt
ok 2 - GET /hello returns 200 OK
1..2
ok
/home/vagrant/.swat/reports/http://myapp.com/hello/world/00.t ..
# start swat for http://myapp.com//hello/world | is swat package 0
# swat version v0.1.19 | debug 0 | try num 2 | ignore http errors 0
ok 1 - successfull response from GET http://myapp.com/hello/world
# data file: /home/vagrant/.swat/reports/http://myapp.com//hello/world/content.GET.txt
ok 2 - GET /hello/world returns 200 OK
1..2
ok
All tests successful.
Files=2, Tests=4,  0 wallclock secs ( 0.02 usr  0.00 sys +  0.02 cusr  0.00 csys =  0.04 CPU)
Result: PASS

```

Однако, при всей кажущейся простоте SWAT обладает достаточно мощными средствами для расширения. Основой алгоритм, как вы уже могли  достаться достаточно прост. Определил роуты, определил, что должно вернуться в ответе  и прогнал тесты.

Ho здесь есть приятные сюрпризы, которые ожидают пользователя. Перечислю их:

 - использование perl регэкспов для валидации возвращаемого контента
 - динамическая генерация проверочных утверждений
 - влияние на логику проверки посредством выполнения встраиваемого perl кода


Поясню все вышесказанное на примерах.

# Использование perl регэкспов

Помимо обычно plain текстовых проверок можно задавать проверки с помощью регулярных выражений. Пусть у нас есть роут **/version** возвращающий версию приложения в виде `version Foo.Bar.Baz` , где каждый из элементов -  целое число.

Несложно написать проверку с помощью SWAT для такого кейса:

```
$ cat myapp/version/get.txt
 
200 OK
regexp: version (\d+\.\d+\.\d+)

$ swat myapp/ 127.0.0.1
/home/vagrant/.swat/reports/127.0.0.1/version/00.t ..
# start swat for 127.0.0.1//version | is swat package 0
# swat version v0.1.19 | debug 0 | try num 2 | ignore http errors 0
ok 1 - successfull response from GET 127.0.0.1/version
# data file: /home/vagrant/.swat/reports/127.0.0.1//version/content.GET.txt
ok 2 - GET /version returns 200 OK
ok 3 - GET /version returns data matching version (\d+\.\d+\.\d+)
# line found: 1.2.4
1..3
ok
All tests successful.
Files=1, Tests=3,  0 wallclock secs ( 0.02 usr  0.00 sys +  0.01 cusr  0.00 csys =  0.03 CPU)
Result: PASS

```

# динамическая генерация проверочных утверждений

В самом простом случае SWAT получает проверочные утверждения, считывая их из текстового файла:

```
$ cat get.txt
FOO
BAR
BAZ

```

При таком подходе проверочные данные детерминированы на этапе запуска тестов. А что если захочется генерить эти данные динамически? Тут нам помогут SWAT генераторы. 

SWAT генераторы - это куски perl кода, которые возвращают ссылку на массив строк, это единственное требование к ним. Массив строк, как вы наверное могли догадаться - есть массив сирелизоанных SWAT объектов или проверочных утверждений. Поясню все, как обычно на примере:

Пусть у нас есть некий роут GET /ABC возвращающий  все буквы английского алфавита от A до Z : 

```
$ GET /ABC

A
B
C
D
...

```

Давайте напишем для данного роута SWAT тест. При решении "в лоб" можно просто перечислить все буквы английского алфавита в swat файле, но это согласитесь не очень элегантное решение. Можно также использовать perl regexp и написать так:

```
regexp:  ^[A-Z]$
```

Уже лучше, а что если хочется соблюсти компактность кода, но при этом не мучится с регэкспами, которые в определенных случаях могут быть достаточно сложными ? Давайте просто сгенерим массив проверочных утвержденрий:

```
$ cat ABC/get.txt

generator:  [ ('A' .. 'Z') ]

```
Это и есть SWAT генератор. Хочется отметить, что данный пример тривиальный, но ничто не останавливает вас от использования любого валидного perl кода для генерации SWAT тестов. Пусть мы хотим проверить что отданный нам контент - список пользователей содержится в некой sqlite базе, можно написать так:
```
$ cat USERS/get.txt

use DBI;                                                                \
my $dbh = DBI->connect("dbi:SQLite:dbname=/app/data/users.db","","");   \
my $sth = $dbh->prepare("SELECT name from users");                      \
$sth->execute();                                                        \
my $results = $sth->fetchall_arrayref;                                  \

[ map { $_->[0] } @${results} ]

```
Заметил символы `\' ? Да, в SWAT разрешены многострочные выражения при написании генераторов и perl выражений, о которых пойдет речь в следующем блоке.

# Perl выражения - управление проверочной логикой   
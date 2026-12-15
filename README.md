# QscriptDocumentation
Это Документация для языка Qscript она сильно связана с стандартной библиотекой qsrt

# Qscript

## Установка

### Основное
Перед началом работы с языком Qscript необходимо установить Installer.exe из последнего [релиза](https://github.com/Qrell1/Qscript/releases/).
Если возникнут трудности при установке перейдите к разделу [Возможные проблемы]
`После установки вы сможете использовать команды:`
- `qsr update` - обновление локального списка библиотек
- `qsr create <name>` - создать новый проект
- `qsr install <proj> <name>` - установка библиотеки
- `qsr out` - скомпилировать проект
- `qsr build` - сборка через компилятор
- `qsr run` - собрать через FASM + запуск
- `qsr info` - информация о qsr

### Возможные проблемы
- Если после успешной установки команда qsr не доступна необходимо добавить папку с компилятором в переменные среды PATH [гайд](https://learn.microsoft.com/ru-ru/previous-versions/office/developer/sharepoint-2010/ee537574(v=office.14))
место нахождения компилятора по умолчанию "C:\\ProgramData\\" 


## База знаний

*Знания этого раздела являются основными в понимании языка.
Более подробно некоторые темы раскрываются в следующих главах*

### Типы данных
*Для получения размера типа данных используется `typeof.T` где T является любым типом.*

#### Примитивные
Примитивные типы данных - это базовые не делимые данные (размером от 8-1 байт): целые числа, дробные числа, указатели, логические числа
1. `int32` - базовый тип для x32 размером 4 байта.
2. `int64` - базовый тип для x64 размером 8 байт в компиляции под x32 равен `int32`.
3. `long` - в компиляции под x32 равен int32, в компиляции под x64 равен int64. 
4. `int16`, `short` - тип размером 2 байта.
5. `int8`, `byte`, `char` - тип размером 1 байт.
6. `half` - в компиляции под x32 равен 2-ум байтам, в компиляции под x64 равен 4 байтам.
7. `bool` - тип размером 1 байт хранит true(1) или false(0).
8. `float` - тип размером 4 байта хранит дробное число в формате IEEE 754.
9. `string*` - указатель это сслыка на данные в *Qscript* строки хранят как указатели на статичные объекты в секции данных. 
Сами строки представляют из себя последовательность UTF-16 wchar символов в конце `'\0'`.

#### Структуры
Для определения структуры существует ключевое слово struct. В теле структуры разреженно только объявление полей без присваивания им значений. Поумолчанию все поля структуры равны нулю.
```c
struct Person
{
    int32 Id
    int32 Age
    string* Name
}
```

#### Классы
Классы это структуры содержащие в себе методы. Методы это функции принимающии в конце скрытый параметр this - указатель на объект класса метода.
```c
class Person
{
    int32 Id
    int32 Age
    string* Name
    
    int32 GetId ()
    {
        return this.Id
    }

    int32 GetAge ()
    {
        return this.Age
    }

    string* GetName ()
    {
        return this.Name
    }
}
```

#### Перечисления 
Перечисления - это пользовательский тип данных, который объединяет набор именованных целочисленных констант. 
Получить количество ключе перечисления можно оператором `enumof.VKEY`.
```c
enum VKEY {
    W, A, S, D, // равны 0,1,2,3
    NUM0 = 48, // если нужно задать ключу точное значение
    F11, F12  // 5, 6
}
```

## Литералы
### Строковые литералы
- Строчки "Hello", 'Hi'
- Перевод на новую строку "Hello\n"
- Табуляция "\\tTab"
### Числовые литералы
- Числа 12, 13, 14.
- Hex-числа 0xFF, 0xC2, 0x1F числа представленные в шестнадцатеричной системе счисления формата *Big-endian*. 
- LitHex-числа 0lFF00 числа представленные в шестнадцатеричной системе счисления формата *Little-endian*.
- Числа с плавающей точкой 1.4, 12.4f, 65f

## Переменные
*Перменные - это ячейки хранящие данные.*
*Для полученния размера переменной используется оператор `sizeof.T` где T имя переменной*
### Объявление 
```c
int32 x // простое объявление переменной x с примитивным типом int32
short y = 10 // объявление с присвоением значения
let z = 10 // объявление с присвоением значения при котором из задого значение выводится тип переменной

struct Car
{
    int32 Speed
    int32 Id
}

Car car? // статичное объявление структур и классов пишется с указанием ? после имени переменной
car.Speed = 10 // доступ к полям объектов происходит через точку
```

## Арифметика
*Арифметика происходит по средствам математических вырожений-формул приоретит операции обозначяется скобками (). 
В формулах можно использовать литералы, вызовы, переменные, поля, адресса.*
### Простая
Вычисления проходят благодаря операторам * - умножение, / - деление, + - сложение, - - вычитание, % - деление с остатком. 
При этом приоритет операций умножения, деления и деления с остатком выше сложения и вычитания.
```c
int32 a = 10
int32 b = 25
int32 r1 = a + b // В сумме даст 35
int32 r2 = a + a * b // 260
int32 r3 = (a + a) * b // 500
int32 r4 = b / a // поскольку операция целочисленная результат будет 2
```
### Битовая
Используются >> - сдвиг вправо на указанное число бит, << - cдвиг влево, & - выполняет побитовую логическую операцию И, | - выполняет побитовую логическую операцию ИЛИ.
Приоритет выполнения у них одинаковый выше сложения и вычитания.
```c
int32 a = 1
int32 b = 2
int32 c = 4
int32 r1 = a & b // 0
int32 r2 = a | b // 3
int32 r3 = b << 1 | 1 // 5
int32 r4 = b << 2 // 8 
int32 r5 = c >> 1 // 2
```
### Арифметика указателей
При математических вычислений с указателями например сложения ptr + 5 это сложение указателя и 5 байт не зависимо от типа указателя.

## Условия
*Условия нужны для ветвления кода. Для сравнения используются ==, !=, >=, <=, <, >. Для обозначения И - && ИЛИ - ||.*
```c
int32 x = 10
if x >= 10 // если переменная x больше или равна 10 условие истина
{} // блок который будет исполнен если условие истина

int32 y = 5
if y == 6 {} // если условие y равно 6 ложно код пойдёт в следующий else-if блок
else-if y == 4 {} // else-if используется если нужно использовать условие
else {} // else используется в случае если все условия до ложны
```

## Циклы
*Циклы - это конструкции, которые многократно повторяют один и тот же блок кода (тело цикла).*
### Основа
1. rept `rept 10 {}` - копирует тело цикла несколько указаное количество раз принимает ТОЛЬКО число.
1. iter `iter 10 {}` - выполняет тело цикла несколько раз принимает любое вырожение.
1. enumerator `enumerator int32 i, 10 {}` - цикл интерируется заданное количество раз записывая текущую итерацию в переменную i.
1. while `while 10 == 10 {}` - цикл итерируется пока условие равно истина.
1. loop `loop {}` - бесконечный цикл `loop ..10 {}` - цикл с заданным количеством раз `loop .2 ..10` - цикл с диапозоном выполнится 10-2=8 раз
### Операторы переходов циклов
- break - прерывает цикл.
- continue - переходит к следующей итерации цикла.

## Метки
*Метки нужны для прыжков по коду*
```c
jump tage // jump безусловный прыжок на метку tage
int32 a = 12 + 12 // код вычисления значения переменной a не будет выполнен
.tage: // объявление метки
```
## Функции
*Функции - это подпрограммы, которые выполняют определённый код, принимают аргументы и могут возвращать результат.*
*Чтобы получить указатель на функцию используется унарный оператор `&()T` T - имя функции*
### Объявление
```c
void MyFunc (int32 a, int32 b) { int32 r = a + b } // ничего не возвращает с типом void
MyFunc(10, 10) // Вызов

function MyGetS (int32 a) { return a * a } // function используется для автоматического вывода типа функции
int32 s = MyGetS(10)

int32 MySum (int32 x, int32 y) { return x + y }
int32 result = MySum(15, 20) // result = 35

struct CarObject
{
    int32 Id
    int32 Speed
}

CarObject CreateCar ()
{
    CarObject obj? { // Объявление локальной структуры
        Id = 11,
        Speed = 50
    }
    return obj // Возвращает копию локального объекта obj
}

CarObject newcar = CreateCar() // в newcar копируется результат функции CreateCar

CarObject* CreateCarPtr ()
{
    CarObject* obj = malloc (typeof.CarObject) // аллоцирование объекта на куче
    obj.Id = 12
    obj.Speed = 55
}

CarObject* newcarptr = CreateCarPtr()
function createCarPtr = &()
```
### Анонимные функции
Лямбда функции объявляются с ключевым словом `lambda` без указания имени и возвращаемого типа.
```c
// Складываем 10 и 20 результат кладём в переменную result
let result = lambda (10, 20) 
             -> (int32 a, int32 b) 
             => { return a + b }

// Сохраняем аннонимные функции в переменные (тип переменных function)
let sum = lambda -> (int32 a, int32 b) => return a + b
let mul = lambda -> (int32 a, int32 b) => return a * b

int32 r1 = sum(10, 10) // 20
int32 r2 = mul(12, 12) // 144
```

# QSRT

## Установка

```bash
qsr install <proj> qsrt
```

Подключение в коде:
```c
include "\qsrt\qsr.qh"
```

## Инициализация

Перед использованием стандартной библиотеки необходимо инициализировать пул:

```c
// Константы
POOL_1mb     // 1 Мегабайт
POOL_4mb     // 4 Мегабайт
POOL_16mb    // 16 Мегабайт
POOL_64mb    // 64 Мегабайт
POOL_96mb    // 96 Мегабайт

// Инициализация
qsr.init(POOL_96mb)

// Или
qsr.init(1024*1024*128) // 128 Мегабайт
```

---

## Работа с памятью

### malloc(размер)

Выделяет блок памяти указанного размера в байтах.

```c
int32* ptr = malloc(100)        // выделить 100 байт
int32* array = malloc(4 * 10)   // выделить массив из 10 int32
```

### mfree(указатель)

Освобождает ранее выделенный блок памяти.

```c
int32* data = malloc(64)
mfree(data)
```

### mcopy(источник, назначение, количество-байт)

Копирует указанное количество байт из одного места в другое.

```c
int32* src = malloc(40)
int32* dst = malloc(40)
src[0] = 100
mcopy(src, dst, 40)  // скопировать 40 байт
```

### mset(источник, количество-байт, значение 0-255 для заполнения)

По байтово заполняет указанную область памяти заданным значением.

```c
int32* buffer = malloc(1024)
mset(buffer, 1024, 144)
```

---

## Ввод/вывод

### printq(значение)

Выводит значение в консоль без переноса строки.

```c
printq @string("Hello ")
printq @int32(42)
printq @string("\n")
```

### print(значение)

Функция print имеет несколько форм принимающих int32, byte, float, string*

```c
byte b = 255
print (b)
print ("Hello, World")
print (123456)
print (12.28f)
```

### Console.endl()

Выводит перевод строки.

```c
printq @string("Line 1")
Console.endl()  // переходим на новую строку
printq @string("Line 2")
```

### read_lineq()

Читает строку из консоли (до нажатия Enter). Возвращает указатель на строку. **Строку нужно освободить через mfree()!**

```c
printq(@string("Enter your name: ")
string* name = read_lineq()
printq @string("Hello, " + name + "!\n")
mfree(name)  // не забываем освободить!
```

### Console.getch()

Читает один символ из консоли без ожидания Enter.

```c
printq @string("Press any key to continue...")
Console.getch()
```

---

## Работа со строками

### Операции со строками (ОСТОРОЖНО может утекать память)

```c
string* s1 = "Hello"
string* s2 = "World"
string* result = s1 + " " + s2  // конкатенация через +
printq(result)
mfree(result)
```

### StringToInt(строка)

Преобразует строку в целое число.

```c
string* numStr = "12345"
int32 value = ConvertStringToInt(numStr)
printq @int32(value)  // 12345
mfree(numStr)
```

### strif(строка1, строка2)

Сравнивает две строки. Возвращает 1 если равны, 0 если нет.

```c
if strif(name, "admin") == 1 {
    printq @string("Welcome, admin!\n")
}
```

### strof(строка, начало, количество)

Извлекает подстроку.

```c
string* text = "Hello World"
string* sub = strof(text, 0, 5)  // "Hello"
printq @string (sub)
mfree(sub)
```

### replace(строка, старая, новая)

Заменяет все вхождения подстроки.

```c
string* text = "Hello World"
string* result = replace(text, "World", "Q")
printq @string (result)  // "Hello Q"
mfree(result)
```


### qsr.string_len(строка)

Возвращает длину строки в символах.

```c
string* s = "Hello"
int32 len = strlen(s)  // 5
```

---

## Массивы

### Одномерные массивы

```c
int32* arr = malloc(4 * 5)  // массив из 5 элементов

arr[0] = 10
arr[1] = 20
arr[2] = 30

enumerator int32 i, 5
    arr[i] = i * 10;
}

mfree(arr)
```

### Двумерные массивы

```c
int32 rows = 10
int32 cols = 10
int32* matrix = malloc(4 * rows)

enumerator int32 i, rows {
    matrix[i] = malloc(4 * cols)
    enumerator int32 j, cols {
        matrix[i][j] = i * cols + j
    }
}

// Использование
printq @int32(matrix[5][3])  // 53

// Освобождение
enumerator int32 i, rows {
    mfree(matrix[i])
}
mfree(matrix)
```

---

## Циклы и управление

### iter (фиксированный цикл)

```c
// 10 итераций
iter 10 {
    printq @string("Hello\n")
}
```

### enumerator (цикл с переменной)

```c
enumerator int32 i, 10 {
    printq @string(@int i + " ")
}
// Вывод: 0 1 2 3 4 5 6 7 8 9
```

### while

```c
int32 i = 0;
while (i < 10) {
    printq @string(@int i + " ")
    i = i + 1
}
```

### for

```c
for (int32 i = 0; i < 10; i = i + 1) {
    printq @string(@int i + " ")
}
```

### break / continue

```c
iter 10 {
    if (i == 5) break      // выход из цикла
    if (i % 2 == 0) continue // пропуск чётных
    printq @string(@int i + " ")
}
```

---

## Условные операторы

### if / else

```c
int32 x = 10;

if (x > 5) {
    printq @string("x больше 5\n")
} else if (x == 5) {
    printq @string("x равен 5\n")
} else {
    printq @string("x меньше 5\n")
}
```

### Логические операторы

```c
if (x > 0 && x < 100) {
    printq @string("x в диапазоне (0, 100)\n")
}

if (x == 10 || x == 20) {
    printq @string("x равен 10 или 20\n")
}
```

---

## Работа с файлами

### File.Create(путь)

Создаёт новый файл. Возвращает структуру FileStream.

```c
FileStream* file = File.Create("test.txt")
if (file.handle != 0) {
    printq(@string("Файл создан\n"))
}
```

### File.Open(путь)

Открывает существующий файл для чтения.

```c
FileStream* file = File.Open("data.txt")
```

### File.ReadAll(file)

Читает содержимое файла в память.

```c
FileStream* file = File.Open("test.txt")
if (file.handle != 0) {
    File.ReadAll(file)
}
File.Close(file)
```

### File.Close(file)

Закрывает файл.

```c
File.Close(file)
```

### File.Delete(путь)

Удаляет файл.

```c
File.Delete("temp.txt")
```

### WriteFile(
  хендел файла
  строка,
  количество байт для записи,
  указатель на переммую куда будет записано количество записанных байт,
  0
)
```
FileStream* file = File.Create("test.txt")
if (file.handle != 0) {
    printq @string("Файл создан\n")
    int32 bytes_written
    WriteFile(file.handle, "Hello!", qsr.len_string("Hello!") * typeof.char, &bytes_written, 0)
}
```

---

## Системные функции

### qsr.getTick()

Возвращает количество миллисекунд с момента запуска системы.

```
int32 start = qsr.getTick()
int32 elapsed = qsr.getTick() - start
printq @string("Elapsed: " + @int elapsed + " ms\n"))
```

### qsr.exit(код)

Завершает программу с указанным кодом возврата.

```c
if (error) {
    qsr.exit(1)
}
```

### qsr.PoolPrint()

Выводит отладочную информацию о пуле памяти.

```c
qsr.PoolPrint()
// Вывод:
// PoolPtr = 7450656
// PoolTotalSize = 576
// PoolMaxSize = 16777216
// PoolItemCount = 12
```

---

## Примеры программ

### Пример 1: Калькулятор

```c
include "\qsrt\qsr.qh";

qsr.init(POOL_1mb)

printq @string("Calculator\n")
printq @string("Enter first number: ")
int32 a = ConvertStringToInt(read_lineq())

printq @string("Enter second number: ")
int32 b = ConvertStringToInt(read_lineq())

printq @string("Sum: " + @int (a + b)) Console.endl()
printq @string("Diff: " + @int (a - b)) Console.endl()
printq @string("Mul: " + @int (a * b)) Console.endl()
if (b != 0) {
    printq @string("Div: " + @int (a / b)) Console.endl()
}

Console.getch()
```

### Пример 2: Таблица умножения

```c
include "\qsrt\qsr.qh";

qsr.init(POOL_1mb);

enumerator int32 i, 10 {
    enumerator int32 j, 10 {
        printq @string(@int32 (i * j) + "\t")
    }
    Console.endl();
}

Console.getch();
```

### Пример 3: Приветствие

```c
include "\qsrt\qsr.qh";

qsr.init(POOL_1mb)

printq @string("What is your name? ")
string* name = read_lineq()

printq @string("Hello, " + name + "!\n")
printq @string("How old are you? ")
int32 age = ConvertStringToInt(read_lineq())

printq @string("You are " + @int age + " years old\n")

mfree(name)
Console.getch()
```

---



---


## Авторы

- **Qrell1* — разработка и поддержка

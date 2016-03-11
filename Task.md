Внимание! Читать строго последовательно!

Общая задача — дописать проект.

## Список задач (первая часть)
1. [Реализовать отображение количества мин вокруг](#1-%D0%A0%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-%D0%BE%D1%82%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BE%D0%BB%D0%B8%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%B0-%D0%BC%D0%B8%D0%BD-%D0%B2%D0%BE%D0%BA%D1%80%D1%83%D0%B3)
2. [Сделать так, чтобы отображались только открытые клетки](#2-%D0%A1%D0%B4%D0%B5%D0%BB%D0%B0%D1%82%D1%8C-%D1%82%D0%B0%D0%BA-%D1%87%D1%82%D0%BE%D0%B1%D1%8B-%D0%BE%D1%82%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B0%D0%BB%D0%B8%D1%81%D1%8C-%D1%82%D0%BE%D0%BB%D1%8C%D0%BA%D0%BE-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D1%8B%D0%B5-%D0%BA%D0%BB%D0%B5%D1%82%D0%BA%D0%B8)
3. [Закрашивать закрытые клетки серым прямоугольником](#3-%D0%97%D0%B0%D0%BA%D1%80%D0%B0%D1%88%D0%B8%D0%B2%D0%B0%D1%82%D1%8C-%D0%B7%D0%B0%D0%BA%D1%80%D1%8B%D1%82%D1%8B%D0%B5-%D0%BA%D0%BB%D0%B5%D1%82%D0%BA%D0%B8-%D1%81%D0%B5%D1%80%D1%8B%D0%BC-%D0%BF%D1%80%D1%8F%D0%BC%D0%BE%D1%83%D0%B3%D0%BE%D0%BB%D1%8C%D0%BD%D0%B8%D0%BA%D0%BE%D0%BC)
4. [Центрировать текст клетки](#4-%D0%A6%D0%B5%D0%BD%D1%82%D1%80%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-%D1%82%D0%B5%D0%BA%D1%81%D1%82-%D0%BA%D0%BB%D0%B5%D1%82%D0%BA%D0%B8)
5. [Открытие соседних клеток.](#5-%D0%9E%D1%82%D0%BA%D1%80%D1%8B%D1%82%D0%B8%D0%B5-%D1%81%D0%BE%D1%81%D0%B5%D0%B4%D0%BD%D0%B8%D1%85-%D0%BA%D0%BB%D0%B5%D1%82%D0%BE%D0%BA)

## Дополнительная информация для выполнения работы

### Ключевое слово static
Ключевое слово static будем разбирать на следующем занятии.
Для понимания и выполения текущей практики достаточно знать, что переменная, объявленная как static, задаётся при первом использовании, остаётся в памяти после выхода из функции и сохраняет своё последнее значение.

Пример:
```cpp
#include <iostream>

void fun()
{
    static int a = 5;
    std::cout << a << std::endl;
    ++a;
}

int main(int argc, char *argv[])
{
    fun();
    fun();
    fun();

    return 0;
}
```
Вывод:
```
5
6
7
```

Ещё один пример:
```cpp

void fun()
{
    static const int size = 10;
    std::cout << size << std::endl;
}
```
В данном случае компилятор разместит <s>переменную</s> константу size в доступной только на чтение области данных, то есть программе не придётся создавать её при каждом входе в функцию fun().

### Range-based for
В стандарте C++11 добавлена новая форма для оператора for, позволяющая перебирать элементы контейнера без итерационной переменной.

#### Синтаксис
```
for (ТипПеременной переменная : контейнер) {
    операторы, действия над переменной;
}
```
#### Примеры
```cpp
for (Cell *cell : m_cells) {
    cell->open();
}
```
#### Сравнение с обычным синтаксисом for ()
```cpp
for (int i = 0; i < m_cells.count(); ++i) {
    m_cells.at(i)->open();
}
```

### foreach
foreach — это "искусственный" оператор Qt, который использовался для того же перебора элементов контейнера без итерационной переменной до появления стандарта C++11. Лучше использовать range-based for, но в уже написанном коде может попадаться использование foreach, поэтому будет неплохо ознакомиться и с его синтаксисом.

#### Синтаксис
```
foreach (ТипПеременной переменная, контейнер) {
    операторы, действия над переменной;
}
```
#### Примеры
```cpp
foreach (Cell *cell, m_cells) {
    cell->open();
}
```
#### Сравнение с обычным for ()
```cpp
QVector<int> ints;
for (int i = 0; i < ints.count(); ++i) {
    cout << ints[i] << endl;
}
```
то же самое

```cpp
QVector<int> ints;
foreach (int number, ints) {
    cout << number << endl;
}
```

### new/delete
Память, выделенная с помощью оператора ```new```, должна быть освобождена с помощью оператора ```delete```.
(допишу позже)

### Graphics View Framework
Описание: http://doc.qt.io/qt-5/graphicsview.html

## Первая часть задания

### 1. Реализовать отображение количества мин вокруг
Задача [#14](/UrFU-Programming/Mines/issues/14)

QGraphicsSimpleTextItem::setText() принимает QString. Для того, чтобы получить строку с целым числом, можно воспользоваться статическим методом QString::number().
Что-то вроде ```m_text->setText(QString::number(99));```

Ожидаемая статистика изменений:
```
 CellItem.cpp | 2 ++
 1 file changed, 2 insertions(+)
```

### 2. Сделать так, чтобы отображались только открытые клетки
Задача [#15](/UrFU-Programming/Mines/issues/15)

Ожидаемая статистика изменений:
```
 CellItem.cpp | 10 ++++++----
 1 file changed, 6 insertions(+), 4 deletions(-)
```
### 3. Закрашивать закрытые клетки серым прямоугольником
Задача [#16](/UrFU-Programming/Mines/issues/16)

Изменения:
```diff
diff --git a/CellItem.cpp b/CellItem.cpp
index 3192f04..d57672c 100644
--- a/CellItem.cpp
+++ b/CellItem.cpp
@@ -35,12 +35,15 @@ void CellItem::paint(QPainter *painter, const QStyleOptionGraphicsItem *option,
 
     painter->drawRect(0, 0, cellSize, cellSize);
 
+    static const int border = 4;
     if (m_cell->isOpen()) {
         if (m_cell->haveMine()) {
             m_text->setText("+");
         } else if (m_cell->minesAround() > 0) {
             m_text->setText(QString::number(m_cell->minesAround()));
         }
+    } else {
+        painter->fillRect(border, border, cellSize - border * 2, cellSize - border * 2, Qt::lightGray);
     }
 }
```

### 4. Центрировать текст клетки.
Задача [#17](/UrFU-Programming/Mines/issues/17)

Воспользоваться следующими методами:
- QGraphicsItem::setPos()
- QGraphicsSimpleTextItem::boundingRect()
- QRectF::width()
- QRectF::height()

Ожидаемая статистика изменений:
```
 CellItem.cpp | 1 +
 1 file changed, 1 insertion(+)
```

### 5. Открытие соседних клеток.
Задача [#6](/UrFU-Programming/Mines/issues/6)

#### Предварительная задача
Сейчас клетки можно открывать сколько угодно раз (то есть тело функции open() полностью выполняется при каждом вызове). Для того, чтобы при открытие соседних клеток не вызывало бесконечный цикл (и не "пробивало" стек), нужно в начале метода open() проверять, была ли данная клетка уже открыта.
Итого: добавляем в начало Cell::open(): если клетка открыта — выходить из функции.

Ожидаемая статистика изменений:
```
 Cell.cpp | 4 ++++
 1 file changed, 4 insertions(+)
```

#### Основная задача
При открытии клетки: если рядом с клеткой нет мин — открывать все соседние клетки.

Ожидаемая статистика изменений:
```
 Cell.cpp | 6 ++++++
 1 file changed, 6 insertions(+)
```

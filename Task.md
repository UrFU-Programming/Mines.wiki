Внимание! Читать строго последовательно!

Общая задача — дописать проект.

## Список задач (первая часть)
[Нулевое задание](#0-%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-%D1%81%D0%BB%D1%83%D1%87%D0%B0%D0%B9%D0%BD%D1%8B%D0%B5-%D1%87%D0%B8%D1%81%D0%BB%D0%B0) (местная вики автоматически нумерует от единицы и не даёт вставить пункт с номером ноль)

1. [Реализовать отображение количества мин вокруг](#1-%D0%A0%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-%D0%BE%D1%82%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BE%D0%BB%D0%B8%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%B0-%D0%BC%D0%B8%D0%BD-%D0%B2%D0%BE%D0%BA%D1%80%D1%83%D0%B3)
2. [Сделать так, чтобы отображались только открытые клетки](#2-%D0%A1%D0%B4%D0%B5%D0%BB%D0%B0%D1%82%D1%8C-%D1%82%D0%B0%D0%BA-%D1%87%D1%82%D0%BE%D0%B1%D1%8B-%D0%BE%D1%82%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B0%D0%BB%D0%B8%D1%81%D1%8C-%D1%82%D0%BE%D0%BB%D1%8C%D0%BA%D0%BE-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D1%8B%D0%B5-%D0%BA%D0%BB%D0%B5%D1%82%D0%BA%D0%B8)
3. [Закрашивать закрытые клетки серым прямоугольником](#3-%D0%97%D0%B0%D0%BA%D1%80%D0%B0%D1%88%D0%B8%D0%B2%D0%B0%D1%82%D1%8C-%D0%B7%D0%B0%D0%BA%D1%80%D1%8B%D1%82%D1%8B%D0%B5-%D0%BA%D0%BB%D0%B5%D1%82%D0%BA%D0%B8-%D1%81%D0%B5%D1%80%D1%8B%D0%BC-%D0%BF%D1%80%D1%8F%D0%BC%D0%BE%D1%83%D0%B3%D0%BE%D0%BB%D1%8C%D0%BD%D0%B8%D0%BA%D0%BE%D0%BC)
4. [Центрировать текст клетки](#4-%D0%A6%D0%B5%D0%BD%D1%82%D1%80%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-%D1%82%D0%B5%D0%BA%D1%81%D1%82-%D0%BA%D0%BB%D0%B5%D1%82%D0%BA%D0%B8)
5. [Открытие соседних клеток.](#5-%D0%9E%D1%82%D0%BA%D1%80%D1%8B%D1%82%D0%B8%D0%B5-%D1%81%D0%BE%D1%81%D0%B5%D0%B4%D0%BD%D0%B8%D1%85-%D0%BA%D0%BB%D0%B5%D1%82%D0%BE%D0%BA)

## Дополнительная информация для выполнения работы

### 1. Ключевое слово static
Ключевое слово static будем разбирать на следующем занятии. Всё же, для текущей практики вам нужно понять как минимум следующее:

#### 1.1 Использование static при объявлении переменной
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

#### 1.2 Использование static при объявлении метода класса
Метод класса, объявленный как static, не привязан ни к какому объекту, то есть у него нет указателя this и нет доступа к полям.

Сокращённый, но реальный пример использования:
```cpp
class CBinder
{
public:
    static CBinder *bindProperties(QObject *source, const QString &sourceProperty,
                                   QObject *target, const QString &targetProperty)
    {
        if (!source || !target) {
            return 0;
        }

        if (!source->haveProperty(sourceProperty)) {
            return 0;
        }
        
        if (!target->haveProperty(targetProperty)) {
            return 0;
        }

        return new CBinder(source, sourceProperty, target, targetProperty);
    }

protected:
    explicit CBinder(QObject *source, const QString &sourceProperty,
                     QObject *target, const QString &targetProperty);

};

int main(int argc, char *argv[])
{
    QObject *source = getSomeSource();
    QString sourceProperty = getSomeProperty();
    QObject *target = getSomeTarget();
    QString targetProperty = getSomeTargetProperty();
    
    // Ошибка компиляции: конструктор CBinder не доступен (не public)
    CBinder binder(source, sourceProperty, target, targetProperty);
    
    // То же самое
    CBinder *binder = new CBinder(source, sourceProperty, target, targetProperty);
    
    // А вот это - сработает.
    CBinder *binder = CBinder::bindProperties(source, sourceProperty, target, targetProperty);
    
    return 0;
}
```

##### 1.2.1 QString
В классе QString есть метод ```static QString number(int n, int base = 10);```
Для того, чтобы получить строку str с целым числом 99, можно написать
```cpp
QString str = QString::number(99);
```

Чтобы получить строку hexStr с шестнадцатиричным представлением целого числа 255, можно написать
```cpp
QString str = QString::number(255, 16);
```

А вообще - смотрите [справку](http://doc.qt.io/qt-5/qstring.html#number) (такая же справка доступна в Qt Creator по клавише F1).

### 2 Range-based for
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

### 3 foreach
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

### 4 new/delete
Память, выделенная с помощью оператора ```new```, должна быть освобождена с помощью оператора ```delete```.
(допишу позже)

### 5 Graphics View Framework
Описание: http://doc.qt.io/qt-5/graphicsview.html

[Полное описание](http://doc.qt.io/qt-5/qgraphicsitem.html) QGraphicsItem.
Неожиданно, нашлось описание на русском:
http://doc.crossplatform.ru/qt/4.7.x/qgraphicsitem.html#details
http://doc.crossplatform.ru/qt/4.7.x/graphicsview.html

Нужные для выполнения задания функции QGraphicsItem:
- setPos() - задаёт позицию элемента *относительно родителя*.
  - У CellItem родителя нет (мы сами так написали)
  - Текстовому элементу в качестве родительского мы передаём наш CellItem.
- boundingRect() - определяет прямоугольник, описывающий область, в которой происходит отрисовка элемента.
  - В CellItem мы возвращаем прямоугольник, соответствующий размеру клетки
  - QGraphicsSimpleTextItem возвращает прямоугольник, описывающий заданный текст.

***

## Первая часть задания

### 0. Синхронизировать случайные числа

Функция qsrand(int) позволяет задать начальное число для генератора псевдослучайных чисел, который используется в qrand().

В начало метода Field::generate() добавьте строчку
```cpp
    qsrand(10);
```

Теперь у всех будет генерироваться одинаковое поле, что упростит проверку работоспособности.

### 1. Реализовать отображение количества мин вокруг
Задача [#14](/UrFU-Programming/Mines/issues/14)

QGraphicsSimpleTextItem::setText() принимает QString.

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

Смотрите [описание методов QGraphicsItem](#5-graphics-view-framework)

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

***

## Вторая часть задания

Вторую часть предлагаю пока не делать. Я напишу пояснения, тогда и начнём.

### 6. Добавить возможность начать игру заново
Задача [#7](/UrFU-Programming/Mines/issues/7)

#### 6.1 Добавляем действия
Читаем, как добавлять на форму [меню](http://doc.qt.io/qt-5/designer-creating-mainwindows.html#menus) и [пункты меню](http://doc.qt.io/qt-5/designer-creating-mainwindows.html#creating-a-menu).

Добавляем меню "Game" с пунктами "New game" и "Exit".

В списке действий делаем двойной щелчок на действии "New game".
В открывшемся окне меняем имя объекта (object name) на actionNewGame (просто мне так больше нравится) и задаём комбинацию клавиш (shortcut) Ctrl+N.
Аналогично для действия Exit задаём комбинацию клавиш Ctrl+Q.

#### 6.2 Добавляем начальную реализацию перезапуска игры

В списке действий делаем нажимаем правую кнопку на действии "New game" и выбираем пункт "перейти к слоту" (Go to slot). По-умолчанию выбран сигнал triggered(), он нам и нужен. ОК.
Открылся редактор кода с методом on_actionNewGame_triggered.

Добавляем в MainWindow публичный метод void newGame() и вызываем его в слоте on_actionNewGame_triggered(). (да, мы ещё не разбирались, что такое сигналы и слоты. Пока достаточно знать, что это особые методы, которые можно связывать друг с другом).

Добавляем в Cell публичный метод reset(), который будет сбрасывать m_haveMine и m_open в false.
Добавляем в Field публичный метод prepare(), который будет обходить все клетки и вызывать у них метод reset().

В методе MainWindow::newGame() вызываем у поля сначала метод prepare(), а потом метод generate().
Qt пытается по максимуму экономить ресурсы, потому перерисовка сцены происходит только при изменении сцены. В нашей реализации класс Cell никак не сообщает CellItem'у о том, что у него изменились значения open и haveMine, поэтому в этом же методе MainWindow::newGame() нужно добавить принудительную перерисовку сцены:```m_scene->update()```.

Последний штрих — начинать новую игру при запуске приложения. Для этого добавим вызов newGame() в конец конструктора MainWindow().

Запускаем и пробуем начать новую игру через пункт меню.

#### 6.3 Отрисовка количества мин в соседних клетках
<s>Радуемся, что всё работает.</s>Исправляем некорректную отрисовку количества мин после запуска новой игры.
Есть два способа:
- задавать пустой текст, если текст не нужен. Метод setText(QString).
- скрывать текстовый элемент, если текст не нужен и отображать, когда нужен. Методы hide(), show(), setVisible(bool).

### 7. Генерация поля с учётом первой открытой клетки
Задача [#3](/UrFU-Programming/Mines/issues/3)

Мы не можем предугадать, какую клетку откроет игрок, но мы может отложить генерацию поля до открытия первой клетки.
План такой: при начале новой игры поле сбрасывается (Field::prepare()). При открытии клетки происходит проверка, сгенерированно ли поле. Если да — всё как обычно, если нет — запускаем генерацию поля с координатами первой открываемой клетки.

#### 7.1 Добавляем свойство поля generated

Добавляем в класс Field поле ```bool m_generated``` и метод ```bool isGenerated() const```, возвращающий значение этого поля.
Сбрасываем значение в false при подготовке поля (функция Field::prepare()) и выставляем в true при генерации (метод Field::generate()).

#### 7.2 Модифицируем код открытия клетки.

В метод Cell::open() добавляем проверку поля. Если поле не сгенерированно, вызываем m_field->generate(), дальше всё как обычно.

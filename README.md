# Языки программирования
## Лабораторная работа 12

### Задание 1.

```cpp
#include <iostream>

class box {
private:
    double length;
    double widht;
    double height;

public:
    box(double l, double w, double h):
        length(l), widht(w), height(h) {}
};

int main() {
    box b(2.0, 3.0, 4.0);

    std::cout << "Размер объекта box: " << sizeof(b) << " байт\n";
    return 0;
}
```

Размер объекта будет 24 байта. Точное значение зависит от реализации и выравнивания данных на платформе. Поля закрытые (`private`), поэтому обратиться к ним напрямую из `main` нельзя — это и есть один из способов инкапсуляции.

---

### Задание 2.

```cpp
#include <iostream>

class box {
private:
    double length;
    double widht;
    double height;

public:
    box(double l, double w, double h):
        length(l), widht(w), height(h) {}

    double volume() const {
        return length * widht * height;
    }

    double surface_area() const {
        return 2 * (length * widht + length * height + widht * height);
    }
};

int main() {
    box b(2.0, 3.0, 4.0);

    std::cout << "Объём: " << b.volume() << '\n';
    std::cout << "Площадь поверхности: " << b.surface_area() << '\n';
    std::cout << "Размер объекта: " << sizeof(b) << " байт\n";

    return 0;
}
```

**Изменился ли размер объекта?** Нет. Методы класса не хранятся внутри каждого объекта: при вызове метод получает указатель `this` на конкретный объект. Поэтому добавление методов не увеличивает объём памяти, занимаемый его полями. Размер по-прежнему определяется данными объекта и возможным выравниванием.

---

### Задание 3.

```cpp
#include <iostream>

class box {
private:
    double length;
    double widht;
    double height;

public:
    box(double l, double w, double h)
        : length(l), widht(w), height(h) {}

    double volume() const {
        return length * widht * height;
    }

    double surface_area() const {
        return 2 * (length * widht + length * height + widht * height);
    }
};

int main() {
    box *x = new box(2.0, 3.0, 4.0);
    box *y = new box(1.0, 5.0, 2.0);

    std::cout << "Коробка x:\n";
    std::cout << "Объём: " << x->volume() << '\n';
    std::cout << "Площадь поверхности: " << x->surface_area() << "\n\n";

    std::cout << "Коробка y:\n";
    std::cout << "Объём: " << y->volume() << '\n';
    std::cout << "Площадь поверхности: " << y->surface_area() << '\n';

    delete x;
    delete y;

    return 0;
}
```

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

# laba14

## Условия задания:

Задан набор целых чисел (данные вводятся из файла). Создать вектор, заполненный этим набором данных. Определить: 1. Сколько раз встречается среди заданных чисел число n (n вводится с клавиатуры), определить позиции, на которых находится заданный элемент. 2. Найти количество четных элементов и вывести номера этих элементов. Если количество четных элементов больше количества нечетных, найти сумму четных, в противном случае, найти сумму всех элементов. 3. Отсортировать данные и вывести на экран исходный и отсортированные наборы данных. 4. Переставить местами первый и последний элемент. Вывести полученный вектор на экран.

## Код программы

```cpp
#include <iostream>
#include <fstream>
#include <vector>
#include <algorithm>
using namespace std;

bool evenCheck(int num) {
    return num % 2 == 0;
}

void showVec(const vector<int>& vec, const string& title) {
    cout << title;
    for (size_t i = 0; i < vec.size(); ++i)
        cout << vec[i] << " ";
    cout << endl;
}

int main() {
    ifstream fin("12345.txt");
    if (!fin.is_open()) {
        cout << "Cannot open 12345.txt" << endl;
        return 1;
    }

    vector<int> data;
    int value;
    while (fin >> value)
        data.push_back(value);
    fin.close();

    if (data.size() == 0) {
        cout << "No data in file" << endl;
        return 1;
    }

    showVec(data, "Source data: ");

    int n;
    cout << "\nInput n: ";
    cin >> n;

    int cnt = count(data.begin(), data.end(), n);
    cout << "Found " << cnt << " times" << endl;

    cout << "Indexes: ";
    vector<int>::iterator it = find(data.begin(), data.end(), n);
    while (it != data.end()) {
        cout << (it - data.begin()) << " ";
        ++it;
        it = find(it, data.end(), n);
    }
    cout << endl;

    int evenQty = count_if(data.begin(), data.end(), evenCheck);
    int oddQty = data.size() - evenQty;

    cout << "\nEven elements: " << evenQty << endl;

    cout << "Even indexes: ";
    vector<int>::iterator eit = find_if(data.begin(), data.end(), evenCheck);
    while (eit != data.end()) {
        cout << (eit - data.begin()) << " ";
        ++eit;
        eit = find_if(eit, data.end(), evenCheck);
    }
    cout << endl;

    long long total = 0;
    if (evenQty > oddQty) {
        for (size_t i = 0; i < data.size(); ++i)
            if (evenCheck(data[i]))
                total += data[i];
        cout << "Even more than odd. Sum of even: " << total << endl;
    }
    else {
        for (size_t i = 0; i < data.size(); ++i)
            total += data[i];
        cout << "Even not more than odd. Sum of all: " << total << endl;
    }

    vector<int> asc = data;
    sort(asc.begin(), asc.end());

    showVec(data, "\nBefore sort: ");
    showVec(asc, "After sort:  ");

    swap(data[0], data[data.size() - 1]);

    showVec(data, "\nAfter swap:  ");

    return 0;
}
```

файл txt

5 12 7 8 3 10 4 7 2 9

## Реализация и вывод:

<img width="362" height="303" alt="image" src="https://github.com/user-attachments/assets/44c64326-cd22-4ddb-a46f-5b33708a2029" />

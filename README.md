# Algorithmic Problem Solutions (Java)

A collection of solutions to algorithmic and data structure problems implemented in **Java**.

## Problem List

| File | Problem & Description | Algorithms & Data Structures | Time Complexity |
| :--- | :--- | :--- | :--- |
| [`A.java`](A.java) | **First Word in Crossword**<br>Given an $R \times C$ grid of lowercase letters and `#` separators, find the lexicographically smallest word of length $\ge 2$ read horizontally (left-to-right) or vertically (top-to-bottom). | 2D arrays, string parsing, `TreeSet` | $O(R \cdot C \log(R \cdot C))$ |
| [`B.java`](B.java) | **Subarrays with Given Median**<br>Given an array of $N$ distinct integers and a target integer $B$, count the number of non-empty contiguous subarrays of odd length where $B$ is the median. | Prefix sums (balance method), `HashMap` | $O(N)$ |
| [`C.java`](C.java) | **Synchronizing Three Sequences**<br>Given three sequences of $N$ integers (columns of a table), find the minimum number of columns to remove so that the sets of unique elements in all three rows become identical. | Sets (`HashSet`), `ArrayList`, simulation | $O(N^2)$ |
| [`D.java`](D.java) | **Bracket Sequence Restoration**<br>Given a string of length $N$ containing `()`, `[]`, `{}` and `?` wildcards, count the number of ways to form a valid bracket sequence modulo $10^9 + 7$. | Interval Dynamic Programming | $O(N^3)$ |

## How to Run
All solutions read input from `input.txt` in the root directory:
```bash
javac A.java && java A
```

---

# Решения алгоритмических задач (Java)

Репозиторий содержит решения задач на алгоритмы и структуры данных, реализованные на **Java**.

## Список задач

| Файл | Название и суть задачи | Алгоритмы и структуры данных | Сложность |
| :--- | :--- | :--- | :--- |
| [`A.java`](A.java) | **Первое слово в кроссворде**<br>Дана матрица размером $R \times C$ из строчных букв и разделителей `#`. Найти лексикографически наименьшее слово длиной $\ge 2$ по горизонтали (слева направо) или вертикали (сверху вниз). | Двумерные массивы, строковый парсинг, `TreeSet` | $O(R \cdot C \log(R \cdot C))$ |
| [`B.java`](B.java) | **Подмассивы с заданной медианой**<br>Дан массив из $N$ различных чисел и число $B$. Найти количество непустых непрерывных подмассивов нечетной длины, медианой которых является элемент $B$. | Префиксные суммы (метод баланса), `HashMap` | $O(N)$ |
| [`C.java`](C.java) | **Синхронизация трех последовательностей**<br>Даны три последовательности по $N$ чисел (столбцы таблицы). Найти минимальное количество столбцов, которые нужно удалить, чтобы наборы уникальных элементов во всех трех строках совпали. | Множества (`HashSet`), `ArrayList`, симуляция | $O(N^2)$ |
| [`D.java`](D.java) | **Восстановление скобочной последовательности**<br>Дана строка длины $N$ из скобок `()`, `[]`, `{}` и знаков `?` (любая скобка). Найти количество способов получить правильную скобочную последовательность по модулю $10^9 + 7$. | Динамическое программирование на подотрезках (Interval DP) | $O(N^3)$ |

## Запуск
Все решения принимают входные данные из файла `input.txt` в корне проекта:
```bash
javac A.java && java A
```

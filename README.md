# Лабораторная работа N17
## Задания
1) Реализовать функции сортировки массива целых чисел по алгоритму
2) Разработать программный комплекс для проведения вычислительных экспериментов по оценке эффективности алгоритмов.
3) Провести вычислительный эксперимент по одному из вариантов
### Алгоритм и блок-схема
### Алгоритм
1. Начало
2. Ввод данных
3. Составления условия и программы
4. Конец
### Блок-схема
нет
## Реализация программы
```c #define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <locale.h>
#include <stdlib.h>
#include <time.h>

int* full_array(int* ptrarr, int n);
int put_array(int* ptrarr, int n);
void sort_bubble(int* ptrarr, int n);
void sort_kokteil(int* ptrarr, int n);
void sort_select(int* ptrarr, int n);
void sort_insert(int* ptrarr, int n);
double measure(void (*sort)(int*, int), const int* src, int* work, int n);
void sort_shell_gaps(int* ptrarr, int n, const int* gaps, int gaps_count);
void sort_shell(int* ptrarr, int n);

int main(void)
{
    srand((unsigned)time(NULL));
    setlocale(LC_CTYPE, "RUS");
    int size;

    printf("Введите размер массива: ");
    if (scanf("%d", &size) != 1 || size <= 0)
    {
        printf("неверный размер\n");
        return 1;
    }

    int* ptrarr = (int*)malloc(size * sizeof(int));
    int* work = (int*)malloc(size * sizeof(int));
    if (ptrarr == NULL || work == NULL)
    {
        printf("ошибка\n");
        free(ptrarr);
        free(work);
        return 1;
    }

    full_array(ptrarr, size);

    if (size <= 20)
    {
        printf("Исходный массив:\n");
        put_array(ptrarr, size);
    }

    double t_bubble = measure(sort_bubble, ptrarr, work, size);
    double t_kokt = measure(sort_kokteil, ptrarr, work, size);
    double t_select = measure(sort_select, ptrarr, work, size);
    double t_insert = measure(sort_insert, ptrarr, work, size);
    double t_shell = measure(sort_shell, ptrarr, work, size);

    if (size <= 20)
    {
        printf("Отсортированный массив:\n");
        put_array(work, size);
    }

    printf("\nРазмер массива: %d\n", size);
    printf("Пузырьковая:    %.6f с\n", t_bubble);
    printf("Шейкерная:      %.6f с\n", t_kokt);
    printf("Выбором:        %.6f с\n", t_select);
    printf("Вставками:      %.6f с\n", t_insert);
    printf("Шелла:          %.6f с\n", t_shell);
    free(ptrarr);
    free(work);
    return 0;
}

int* full_array(int* ptrarr, int n)
{
    for (int i = 0; i < n; i++)
        ptrarr[i] = rand() % 2001 - 1000;
    return ptrarr;
}

int put_array(int* ptrarr, int n)
{
    for (int i = 0; i < n; i++)
        printf("arr[%d] = %d\n", i, ptrarr[i]);
    return n;
}

void sort_bubble(int* ptrarr, int n)
{
    for (int i = 0; i < n - 1; i++)
    {
        int swapped = 0;
        for (int j = 0; j < n - 1 - i; j++)
        {
            if (ptrarr[j] > ptrarr[j + 1])
            {
                int tmp = ptrarr[j];
                ptrarr[j] = ptrarr[j + 1];
                ptrarr[j + 1] = tmp;
                swapped = 1;
            }
        }
        if (!swapped)
            break;
    }
}

void sort_kokteil(int* ptrarr, int n)
{
    int left = 0, right = n - 1;
    int swapped = 1;

    while (left < right&& swapped)
    {
        swapped = 0;

        for (int i = left; i < right; i++)
        {
            if (ptrarr[i] > ptrarr[i + 1])
            {
                int tmp = ptrarr[i];
                ptrarr[i] = ptrarr[i + 1];
                ptrarr[i + 1] = tmp;
                swapped = 1;
            }
        }
        right--;

        for (int i = right; i > left; i--)
        {
            if (ptrarr[i - 1] > ptrarr[i])
            {
                int tmp = ptrarr[i];
                ptrarr[i] = ptrarr[i - 1];
                ptrarr[i - 1] = tmp;
                swapped = 1;
            }
        }
        left++;
    }
}

void sort_select(int* ptrarr, int n)
{
    for (int i = 0; i < n - 1; i++)
    {
        int min_index = i;
        for (int j = i + 1; j < n; j++)
        {
            if (ptrarr[j] < ptrarr[min_index])
                min_index = j;
        }
        if (min_index != i)
        {
            int tmp = ptrarr[i];
            ptrarr[i] = ptrarr[min_index];
            ptrarr[min_index] = tmp;
        }
    }
}

void sort_insert(int* ptrarr, int n)
{
    for (int k = 1; k < n; k++)
    {
        int key = ptrarr[k];
        int j = k - 1;
        while (j >= 0 && ptrarr[j] > key)
        {
            ptrarr[j + 1] = ptrarr[j];
            j--;
        }
        ptrarr[j + 1] = key;
    }
}

double measure(void (*sort)(int*, int), const int* src, int* work, int n)
{
    for (int i = 0; i < n; i++)
        work[i] = src[i];

    clock_t t = clock();
    sort(work, n);
    return (clock() - t) * 1. / CLOCKS_PER_SEC;
}

//сортировка Шелла
void sort_shell_gaps(int* ptrarr, int n, const int* gaps, int gaps_count)
{
    for (int g = 0; g < gaps_count; g++)
    {
        int h = gaps[g];
        for (int i = h; i < n; i++)
        {
            int key = ptrarr[i];
            int j = i;
            while (j >= h && ptrarr[j - h] > key)
            {
                ptrarr[j] = ptrarr[j - h];
                j -= h;
            }
            ptrarr[j] = key;
        }
    }
}

void sort_shell(int* ptrarr, int n)
{
    int gaps[32];
    int cnt = 0;
    long long h = 1;

    while (h < n && cnt < 32)
    {
        gaps[cnt++] = (int)h;
        h = 3 * h + 1;
    }

    for (int i = 0; i < cnt / 2; i++)
    {
        int tmp = gaps[i];
        gaps[i] = gaps[cnt - 1 - i];
        gaps[cnt - 1 - i] = tmp;
    }

    sort_shell_gaps(ptrarr, n, gaps, cnt);
}
    return sum / PEOPLE;
}

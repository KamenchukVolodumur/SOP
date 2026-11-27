# SOP1 • Лабораторія 3 (L3): Потоки, м'ютекси та сигнали

> 📚 **Матеріали:** [Сторінка завдання L3 (MiNI PW)](https://sop.mini.pw.edu.pl/pl/sop1/lab/l3/)

> [!NOTE]
> Цей конспект побудований так, щоб швидко орієнтуватися під час підготовки та на самій лабі: тут є готовий стартовий шаблон, розбір кожної функції людською мовою, типові пастки та повний шаблон послідовності дій.

---

## 📑 Зміст
1. [Стартовий шаблон коду (Копіюй-Вставляй)](#01-стартовий-шаблон-коду)
2. [Потік vs Процес: як це працює](#02-потік-vs-процес-як-це-працює)
3. [Основні функції: `pthread_create`, `pthread_join`, `pthread_equal`](#03-основні-функції)
4. [Чому Купа (`malloc`), а не Стек](#04-чому-купа-malloc-а-не-стек)
5. [Повний покроковий шаблон (Послідовність подій)](#05-повний-покроковий-шаблон)

---

## 01. Стартовий шаблон коду

Усе необхідне для старту **L3** (потоки, м'ютекси, семафори, сигнали, таймери):

```c
#define _POSIX_C_SOURCE 200809L
#define _XOPEN_SOURCE 500

#include <errno.h>
#include <fcntl.h>
#include <pthread.h>
#include <semaphore.h>
#include <signal.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/stat.h>
#include <time.h>
#include <unistd.h>

#define ERR(source) (perror(source), fprintf(stderr, "%s:%d\n", __FILE__, __LINE__), exit(EXIT_FAILURE))
#define HANDLE_ERR(func)                                                             \
    ({                                                                               \
        int __result = func;                                                         \
        if (__result)                                                                \
        {                                                                            \
            fprintf(stderr, #func);                                                  \
            fprintf(stderr, ": %s %s:%d\n", strerror(__result), __FILE__, __LINE__); \
            exit(EXIT_FAILURE);                                                      \
        }                                                                            \
    })

static void usage(char* name)
{
    fprintf(stderr, "USAGE: %s <args>\n", name);
    exit(EXIT_FAILURE);
}

static void msleep(int ms)
{
    struct timespec time = {.tv_sec = ms / 1000, .tv_nsec = (ms % 1000) * 1000000L};
    nanosleep(&time, NULL);
}

int main(int argc, char** argv)
{
    if (argc < 2)
        usage(argv[0]);

    return EXIT_SUCCESS;
}
```

> [!IMPORTANT]
> **Обробка помилок: `ERR` vs `HANDLE_ERR`**  
> * **`ERR(source)`** — для звичайних системних функцій (`open`, `malloc`, `read`), які пишуть код помилки в глобальну змінну `errno`.  
> * **`HANDLE_ERR(func)`** — спеціально для функцій **`pthread_*`** (`pthread_create`, `pthread_join`, `pthread_mutex_lock` тощо). Вони **НЕ чіпають `errno`**, а повертають код помилки напряму (`0` — ок, `!= 0` — помилка).
> 
> Макрос `HANDLE_ERR` сам перевірить результат і при помилці роздрукує точну назву виклику + текст через `strerror`:
> ```c
> HANDLE_ERR(pthread_create(&tids[i], NULL, worker, &args[i]));
> ```

---

## 02. Потік vs Процес: як це працює

* **`fork()` (Процес):** ОС копіює весь процес. У батька й дитини **різна пам'ять** — зміна змінної в одному процесі не впливає на інший.
* **`pthread_create()` (Потік):** Новий виконавець живе **всередині того самого процесу**.
  * **Спільне:** глобальні змінні, пам'ять з `malloc` (купа), відкриті файли.
  * **Власне у кожного потоку:** свій курсор виконання (де він зараз у коді) і свій **стек** (локальні змінні всередині функції).

### Як уявляти це в коді
У коді потік виглядає як **звичайна функція** `void* worker(void* arg)`:
* Функція `worker` — це один спільний «рецепт».
* 5 потоків — це 5 кухарів, які **одночасно** готують за цим рецептом: у кожного свій локальний стіл (локальні змінні та свій `arg`), але спільний холодильник (купа і глобальні змінні).
* `main` при виклику `pthread_create` **не чекає** завершення функції, а одразу біжить далі.

---

## 03. Основні функції

### 1. `pthread_create` — запуск потоку
```c
int pthread_create(pthread_t *thread,
                   const pthread_attr_t *attr,
                   void *(*start_routine)(void*),
                   void *arg);
```

| Аргумент | Що передавати | Пояснення |
| :--- | :--- | :--- |
| **`thread`** | `&tids[i]` | Адреса змінної, куди система запише ID нового потоку («квитанцію» для `join`). |
| **`attr`** | `NULL` | Налаштування потоку (стек, `detached` тощо). `NULL` = стандартні налаштування. |
| **`start_routine`** | `worker` | Назва функції, яку виконуватиме потік. Сигнатура завжди: `void* func(void* arg)`. |
| **`arg`** | `&args[i]` або `NULL` | Один універсальний вказівник `void*` на дані для потоку (зазвичай структура). |

> [!CAUTION]
> **Класична пастка в циклі `for`:**  
> Ніколи не передавай `&i` (`pthread_create(&tids[i], NULL, worker, &i)`).  
> Поки новий потік прокинеться, цикл у `main` уже встигне змінити `i`, і кілька потоків прочитають однакове (останнє) значення з тієї самої адреси! Завжди виділяй під кожен потік окрему структуру `args[i]` і передавай `&args[i]`.

---

### 2. `pthread_join` — очікування завершення потоку
```c
int pthread_join(pthread_t thread, void **value_ptr);
```
Аналог `waitpid()` для потоків. Блокує поточний потік (зазвичай `main`), поки вказаний потік не завершиться.

* **1-й аргумент (`thread`)**: значення `tids[i]` (без `&`). Не можна чекати на «будь-який» потік — треба явно джоїнити кожен конкретний потік (зазвичай у циклі `for`).
* **2-й аргумент (`value_ptr`)**:
  * Якщо потік повертає `NULL` і результат не потрібен $\rightarrow$ передавай **`NULL`**: `pthread_join(tids[i], NULL)`.
  * Якщо потік повертає вказівник (наприклад, `int*`) $\rightarrow$ передавай адресу змінної `void* res_ptr`: `pthread_join(tids[i], &res_ptr)`.

> [!WARNING]
> Якщо `main` дійде до `return 0;` раніше за потоки (без `pthread_join`), уся програма завершиться і миттєво вб'є всі активні потоки!

---

### 3. `pthread_t` та допоміжні функції
`pthread_t` — це непрозорий системний тип (на Linux це `unsigned long`, на macOS — вказівник на структуру).
* **Не порівнюй** два ID через `==`. Для цього є:
  ```c
  if (pthread_equal(t1, t2)) { ... } // не 0, якщо це той самий потік
  ```
* **Дізнатися свій власний ID** всередині потоку: `pthread_self()`.
* **Для зрозумілої нумерації (0, 1, 2...)** у логах і логіці просто передавай свій `int id` у структурі `args[i]`.
* **`pthread_exit(res)`** — завершує потік і віддає `res` у `pthread_join` (працює так само, як `return res;` з функції потоку).
* **`pthread_detach(tid)`** — від'єднує потік, щоб ОС сама прибрала його ресурси після завершення (тоді `pthread_join` робити не потрібно і не можна).

---

## 04. Чому Купа (`malloc`), а не Стек

| Що алокуємо | Де тримати | Чому |
| :--- | :--- | :--- |
| **Результат потоку** (`return res;`) | **Тільки Купа (`malloc`)** | Якщо створити локальну змінну в `worker` і повернути `&res`, при виході з функції стек потоку знищиться — `main` отримає сміття (AddressSanitizer впаде). |
| **Аргументи (`args`) та ID (`tids`)** | **Купа (`malloc`)** | Кількість потоків `n` часто приходить з `argv`, до того ж потоки можуть створюватись у допоміжній функції, чий стек помре раніше за потоки. |

**Запам'ятай дві ролі:**
* `tids` (`pthread_t*`) — «квитанції» для `main`, щоб потім зробити `pthread_join`. Самі потоки туди не лізуть.
* `args` (`thread_arg_t*`) — «рюкзаки» з твоїми даними для кожного потоку (туди кладеш усе, що сам придумаєш для задачі: `id`, `seed` для `rand_r`, вказівник на спільну пам'ять, м'ютекс тощо).

---

## 05. Повний покроковий шаблон

Послідовність дій, яка працює для більшості задач:

1. **Виділяємо на купі** масив `tids` і масив `args`.
2. **Заповнюємо** кожен `args[i]` (унікальний `id`, свої дані).
3. **Запускаємо** потоки в циклі через `pthread_create`.
4. **У `worker`**: кастуємо `arg`, виконуємо задачу, результат виділяємо через `malloc` і робимо `return`.
5. **У `main` після запуску**: у циклі чекаємо кожен потік через `pthread_join`, забираємо результат, робимо `free(res)`. Наприкінці робимо `free(args)` і `free(tids)`.

### Готовий приклад коду

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define ERR(source) (perror(source), fprintf(stderr, "%s:%d\n", __FILE__, __LINE__), exit(EXIT_FAILURE))
#define HANDLE_ERR(func)                                                             \
    ({                                                                               \
        int __result = func;                                                         \
        if (__result)                                                                \
        {                                                                            \
            fprintf(stderr, #func);                                                  \
            fprintf(stderr, ": %s %s:%d\n", strerror(__result), __FILE__, __LINE__); \
            exit(EXIT_FAILURE);                                                      \
        }                                                                            \
    })

// Твоя власна структура з усім, що потрібно потоку
typedef struct {
    int id;
    unsigned int seed;
} thread_arg_t;

void* worker(void* arg) {
    // 1. Розпаковуємо аргумент
    thread_arg_t* data = (thread_arg_t*)arg;

    // 2. Робимо роботу (приклад з потокобезпечним rand_r)
    int roll = rand_r(&data->seed) % 100;
    printf("Потік #%d викинув %d\n", data->id, roll);

    // 3. Якщо треба повернути значення — алокуємо на купі!
    int* result = malloc(sizeof(int));
    if (result == NULL)
        ERR("malloc");

    *result = roll;
    return result; // або pthread_exit(result);
}

int main(int argc, char** argv) {
    int n = 4;

    // Крок 1: виділяємо пам'ять на купі під ID та аргументи
    pthread_t* tids = malloc(sizeof(pthread_t) * n);
    thread_arg_t* args = malloc(sizeof(thread_arg_t) * n);
    if (!tids || !args)
        ERR("malloc");

    // Крок 2 і 3: пакуємо дані і запускаємо потоки
    for (int i = 0; i < n; i++) {
        args[i].id = i;
        args[i].seed = (unsigned int)(time(NULL) ^ (i * 1337));

        HANDLE_ERR(pthread_create(&tids[i], NULL, worker, &args[i]));
    }

    // Крок 4 і 5: чекаємо завершення кожного потоку, забираємо результат і прибираємо
    int total_sum = 0;
    for (int i = 0; i < n; i++) {
        void* res_ptr = NULL;
        HANDLE_ERR(pthread_join(tids[i], &res_ptr));

        int* res = (int*)res_ptr;
        total_sum += *res;
        free(res); // обов'язково звільняємо пам'ять, виділену всередині worker!
    }

    printf("Загальна сума: %d\n", total_sum);

    free(args);
    free(tids);
    return EXIT_SUCCESS;
}
```

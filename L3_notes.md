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
6. [Від'єднані потоки (`detached`)](#06-відєднані-потоки-detached)
7. [Синхронізація: М'ютекс (`pthread_mutex_t`) та шаблон `shared_t`](#07-синхронізація-мютекс-та-шаблон-shared_t)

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


---

## 06. Від'єднані потоки (`detached`)

Звичайний (`joinable`) потік після завершення **не зникає повністю** — він тримає ресурси в системі, поки ти не викличеш `pthread_join`.

**`detached`-потік** каже ОС: *«Я не буду викликати `pthread_join`. Коли потік закінчиться — просто прибери за ним сама».*

* **Мінуси:** не можна викликати `pthread_join`, і не можна повернути результат через `return res;` (дані можна віддати лише через спільну пам'ять під м'ютексом).
* **Плюси:** не треба тримати масив `tids` і чекати на конкретний потік, пам'ять ОС чистить автоматично.

### Два способи зробити потік `detached`

#### Спосіб 1: Через атрибути `pthread_attr_t` (ДО запуску — найчистіший спосіб)
```c
pthread_attr_t attr;
HANDLE_ERR(pthread_attr_init(&attr)); // створює/заповнює налаштування (може робити malloc під капотом!)
HANDLE_ERR(pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED));

pthread_t tid;
HANDLE_ERR(pthread_create(&tid, &attr, worker, arg));

HANDLE_ERR(pthread_attr_destroy(&attr)); // обов'язково чистимо після pthread_create
```
> [!NOTE]
> **Чому потрібні `init` і `destroy`?**  
> Більшість налаштувань лежить на стеку всередині `pthread_attr_t`, але для великих/змінних параметрів (наприклад, маски ядер процесора) бібліотека може робити `malloc`. Викликати `destroy` можна **одразу після `pthread_create`**, бо потік вже скопіював налаштування.

#### Спосіб 2: Через `pthread_detach` (ПІСЛЯ запуску)
```c
pthread_t tid;
HANDLE_ERR(pthread_create(&tid, NULL, worker, arg));
HANDLE_ERR(pthread_detach(tid));
```
Або сам потік всередині `worker` може від'єднати себе:
```c
void* worker(void* arg) {
    HANDLE_ERR(pthread_detach(pthread_self()));
    // ...
    return NULL;
}
```
> [!CAUTION]
> * **Не від'єднуй потік двічі!** Якщо створив через `PTHREAD_CREATE_DETACHED` і ще викликав `pthread_detach` — це **UB**.
> * **Якщо потік встиг завершитись ДО `pthread_detach(tid)`** — нічого страшного, ОС побачить `pthread_detach` і миттєво прибере залишки потоку.
> * **Пам'ять для аргументів:** якщо `main` не робить `join`, він не знає, коли потік закінчить читати свій `arg`. Тому для `detached`-потоків кожен `arg` виділяй окремим `malloc`, а **`free(arg)` роби всередині самого `worker`!**

---

## 07. Синхронізація: М'ютекс та шаблон `shared_t`

### Чому без м'ютекса все ламається (Race Condition)
Навіть простий рядок `sum += 1;` процесор виконує в **3 кроки**:
1. Прочитати `sum` з пам'яті (`0`).
2. Додати `1` (`1`).
3. Записати `1` назад у пам'ять.

Якщо 2 потоки зроблять це одночасно — обидва прочитають `0` і обидва запишуть `1`. Замість `2` отримаємо `1`.

### Як м'ютекс працює під капотом (CPU + ОС)
* **Чому не замінити все на атомарні інструкції (`<stdatomic.h>`)?**  
  Атомарні інструкції CPU вміють змінювати лише **одну маленьку змінну** (4–8 байтів). Перевірити умову + змінити масив чи оновити 2 змінні разом однією командою неможливо. Плюс очікування в циклі на атомарках (spinlock) спалює 100% CPU.
* **Що робить м'ютекс (`pthread_mutex_t`)**:  
  1. Використовує апаратну атомарну інструкцію CPU, щоб перевірити, чи замок вільний (`0` $\rightarrow$ `1`).
  2. Якщо зайнятий — через системний виклик Linux **`futex`** присипляє потік у черзі ядра ОС (0% навантаження CPU), доки власник не зробить `unlock`.

### Основні функції м'ютекса
```c
pthread_mutex_t mtx;
HANDLE_ERR(pthread_mutex_init(&mtx, NULL)); // 1. Створюємо (у main до запуску потоків)

pthread_mutex_lock(&mtx);                   // 2. Беремо ключ (блокує потік, якщо зайнято)
// ... критична секція (робота зі спільними даними) ...
pthread_mutex_unlock(&mtx);                 // 3. Повертаємо ключ

HANDLE_ERR(pthread_mutex_destroy(&mtx));    // 4. Знищуємо (коли ВСІ потоки вже закінчились)
```

> [!WARNING]
> **3 золоті правила м'ютексів:**
> 1. **Коротка критична секція:** ніколи не клади `msleep()`, `rand_r()` або важкі обчислення між `lock` і `unlock` — інакше всі інші потоки стоять і чекають, паралельність зникає.
> 2. **Не залоч сам себе (Deadlock):** подвійний `lock` того самого м'ютекса в одному потоці або `return`/`break` перед `unlock` намертво зупинить програму.
> 3. **Хто замкнув — той і відмикає:** не можна робити `unlock` з іншого потоку (це UB).

---

### Золотий шаблон для лаби: єдина структура `shared_t`

Щоб **не плутатися у вказівниках** (`*` і `&`), збирай **усі спільні дані + м'ютекс** в одну структуру `shared_t`, а кожному потоку в його особистий рюкзак `thread_arg_t` передавай **один вказівник** `shared_t* shared`.

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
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

// 1. Усе СПІЛЬНЕ між потоками (лежить в 1 екземплярі в main)
typedef struct {
    pthread_mutex_t mtx;
    int total_sum;
    int finished_count;
} shared_t;

// 2. Особистий "рюкзак" для КОЖНОГО потоку
typedef struct {
    int id;
    unsigned int seed;
    shared_t* shared; // один вказівник на спільну структуру!
} thread_arg_t;

void* detached_worker(void* arg) {
    thread_arg_t* data = (thread_arg_t*)arg;

    // Усю важку / довгу роботу робимо ДО lock()!
    int local_val = rand_r(&data->seed) % 100;
    printf("Потік #%d порахував %d\n", data->id, local_val);

    // Заходимо в коротку критичну секцію: беремо адресу &data->shared->mtx
    pthread_mutex_lock(&data->shared->mtx);
    data->shared->total_sum += local_val;
    data->shared->finished_count++;
    pthread_mutex_unlock(&data->shared->mtx);

    free(data); // бо потік detached, тож сам чистить свій рюкзак!
    return NULL;
}

int main(void) {
    int n = 5;

    // Ініціалізуємо спільні дані + м'ютекс
    shared_t shared = { .total_sum = 0, .finished_count = 0 };
    HANDLE_ERR(pthread_mutex_init(&shared.mtx, NULL));

    // Готуємо атрибути для detached-потоків
    pthread_attr_t attr;
    HANDLE_ERR(pthread_attr_init(&attr));
    HANDLE_ERR(pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED));

    for (int i = 0; i < n; i++) {
        // Для detached-потоків кожному виділяємо свій окремий malloc
        thread_arg_t* arg = malloc(sizeof(thread_arg_t));
        if (!arg) ERR("malloc");

        arg->id = i;
        arg->seed = (unsigned int)(time(NULL) ^ (i * 997));
        arg->shared = &shared;

        pthread_t tid;
        HANDLE_ERR(pthread_create(&tid, &attr, detached_worker, arg));
    }

    HANDLE_ERR(pthread_attr_destroy(&attr));

    // Оскільки потоки detached (join не можна), чекаємо через прапорець під м'ютексом
    while (1) {
        pthread_mutex_lock(&shared.mtx);
        int done = shared.finished_count;
        pthread_mutex_unlock(&shared.mtx);

        if (done == n)
            break;

        struct timespec ts = {.tv_sec = 0, .tv_nsec = 10000000L}; // 10 мс
        nanosleep(&ts, NULL);
    }

    printf("Підсумок: %d\n", shared.total_sum);

    // Знищуємо м'ютекс тільки коли ВЖЕ ТОЧНО всі потоки закінчились
    HANDLE_ERR(pthread_mutex_destroy(&shared.mtx));
    return EXIT_SUCCESS;
}
```

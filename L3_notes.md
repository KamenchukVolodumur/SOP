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
8. [Сигнали і потоки: надсилання, маски та `sigwait`](#08-сигнали-і-потоки-надсилання-маски-та-sigwait)
9. [Шаблон роботи з сигналами та підводні камені (`prog19.c`)](#09-шаблон-роботи-з-сигналами-та-підводні-камені-prog19c)
10. [Скасування потоків (`pthread_cancel`) та Cleanup Handlers](#10-скасування-потоків-pthread_cancel-та-cleanup-handlers)
11. [Шаблон скасування з cleanup та підводні камені (`prog20.c`)](#11-шаблон-скасування-з-cleanup-та-підводні-камені-prog20c)
12. [Шпаргалка «Uwagi i pytania» (Сигнали + Скасування)](#12-шпаргалка-uwagi-i-pytania-сигнали--скасування)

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


---

## 08. Сигнали і потоки: надсилання, маски та `sigwait`

**Сигнали** — це асинхронний механізм сповіщення про події в Unix (`SIGINT`, `SIGTERM`, `SIGQUIT`, `SIGUSR1`, `SIGALRM` тощо; повний список і дії за замовчуванням: `man 7 signal`).

### Як це працює в багатопотоковому процесі
* **Обробники сигналів (дії)** — спільні для всього процесу, але **маска заблокованих сигналів — власна (локальна) у кожного потоку**.
* Коли сигнал приходить **процесу** (`kill(pid, sig)` або `Ctrl+C`), ОС доставляє його **одному довільному потоку**, який цей сигнал **не заблокував** (або який чекає на нього в `sigwait`).
* Якщо хоча б один потік не заблокував сигнал і немає обробника — він виконає **дію за замовчуванням** (для більшості сигналів це **завершення всього процесу**!).

### Чому на лабі НЕ використовують `sigaction` і `sigprocmask`
* **`sigprocmask()`** у багатопотоковій програмі має **невизначену поведінку (UB)** — завжди використовуй **`pthread_sigmask()`**.
* **Асинхронні signal handlers (`sigaction`)** переривають потік у випадковий момент: ламають сисколи (`read`, `write`, `nanosleep`) з `errno == EINTR`, усередині handler'а не можна безпечно викликати `printf`, `malloc`, `pthread_mutex_lock`, і доводиться використовувати глобальні змінні.
* **Правильний підхід (L3):**
  1. Заблокувати потрібні сигнали **в усіх потоках** (у `main` **ДО** викликів `pthread_create`).
  2. Створити **один окремий потік** спеціально для обробки сигналів.
  3. У цьому потоці синхронно чекати на сигнали через **`sigwait()`** і передавати команди іншим потокам через спільні змінні під м'ютексом.

---

### Ключові функції для роботи з сигналами

#### 1. `kill` — надіслати сигнал процесу або групі процесів (`man 3p kill`)
```c
int kill(pid_t pid, int sig);
```
* **Повертає:** `0` при успіху, **`-1` при помилці** і ставить **`errno`** (`EINVAL`, `EPERM`, `ESRCH`) $\rightarrow$ перевіряємо через **`ERR("kill")`**.
* **Варіанти `pid`:**
  * `pid > 0` — конкретному процесу з PID = `pid` (напр., `kill(getpid(), SIGUSR1)` — самому собі).
  * `pid == 0` — усій групі процесів відправника (**включно із самим собою**).
  * `pid == -1` — усім процесам у системі, на які є права (на лабах не використовуємо!).
  * `pid < -1` — групі процесів із PGID = `|pid|`.
* **Варіанти `sig`:**
  * Макрос із `<signal.h>` (`SIGTERM`, `SIGKILL`, `SIGUSR1` тощо).
  * **`0`** — сигнал реально **не надсилається**, ОС лише перевіряє, чи існує процес і чи є права (перевірка «чи живий процес»).

#### 2. `pthread_kill` — надіслати сигнал конкретному потоку (`man 3p pthread_kill`)
```c
int pthread_kill(pthread_t thread, int sig);
```
* **Повертає:** `0` при успіху або **код помилки напряму** (`ESRCH`, `EINVAL`), **`errno` НЕ ставить** $\rightarrow$ перевіряємо через **`HANDLE_ERR(...)`**.
* **Особливість:** сигнал отримує **тільки** потік `thread`. Якщо в ньому сигнал заблокований, сигнал не губиться — він стає у чергу очікування (**pending**) і буде отриманий одразу після зняття блоку або у `sigwait`.
* Так само підтримує `sig == 0` (перевірка, чи ще існує потік `thread`).

> [!WARNING]
> Навіть якщо надіслати `SIGTERM`/`SIGINT` через `pthread_kill(tid, SIGTERM)` потоку, де цей сигнал **не** заблокований і немає `sigwait`, дія за замовчуванням уб'є **весь процес**, а не лише цей потік!

#### 3. Операції з набором сигналів `sigset_t`
```c
int sigemptyset(sigset_t *set);            // Очистити набір (ОБОВ'ЯЗКОВО перед використанням!)
int sigfillset(sigset_t *set);             // Додати всі сигнали
int sigaddset(sigset_t *set, int signo);   // Додати конкретний сигнал
int sigdelset(sigset_t *set, int signo);   // Видалити конкретний сигнал
```
* **Повертають:** `0` при успіху, `-1` + `errno` при помилці (`ERR`).

#### 4. `pthread_sigmask` — налаштування маски потоку (`man 3p pthread_sigmask`)
```c
int pthread_sigmask(int how, const sigset_t *restrict set, sigset_t *restrict oset);
```
* **Повертає:** `0` при успіху або **код помилки напряму** (`HANDLE_ERR`).
* **Успадкування:** кожен новий потік **успадковує маску** від потоку, який його створив (`pthread_create`).

| Аргумент | Значення / Пояснення |
| :--- | :--- |
| **`how`** | `SIG_BLOCK` — **додати** сигнали з `set` до заблокованих (`нова = стара ∪ set`).<br>`SIG_UNBLOCK` — **прибрати** сигнали з `set` (`нова = стара \ set`).<br>`SIG_SETMASK` — **повністю замінити** маску на `set`. |
| **`set`** | Вказівник на підготовлений `sigset_t` (може бути `NULL`, якщо хочемо лише прочитати поточну маску в `oset`). |
| **`oset`** | Куди зберегти **стару** маску (щоб потім відновити через `SIG_SETMASK`), або **`NULL`**, якщо стара маска не потрібна. |

#### 5. `sigwait` — синхронне очікування сигналу (`man 3p sigwait`)
```c
int sigwait(const sigset_t *restrict set, int *restrict sig);
```
* **Повертає:** `0` при успіху або **код помилки напряму** (`HANDLE_ERR` — **не ставить `errno`!**).
* **Аргументи:**
  * `set` — набір сигналів, на які чекаємо (**вони ОБОВ'ЯЗКОВО мають бути заблоковані** через `pthread_sigmask`!).
  * `sig` — вихідний параметр (`&signo`), куди запишеться номер отриманого сигналу.

---

## 09. Шаблон роботи з сигналами та підводні камені (`prog19.c`)

**Ідея завдання `prog19.c`:** `main` щосекунди друкує масив чисел `1..k`. Окремий потік чекає на сигнали: `SIGINT` (`Ctrl+C`) видаляє випадкове число з масиву, `SIGQUIT` (`Ctrl+\`) ставить прапорець `STOP` і завершує роботу.

### Універсальний шаблон (Signal-потік + `shared_t`)

```c
typedef struct {
    pthread_mutex_t mtx;
    int stop;
    // ... інші спільні дані (напр. масив) ...
} shared_t;

typedef struct {
    shared_t* shared;
    sigset_t* mask;
    unsigned int seed;
} sig_args_t;

void* signal_handler_thread(void* void_arg) {
    sig_args_t* args = (sig_args_t*)void_arg;
    int signo;

    while (1) {
        HANDLE_ERR(sigwait(args->mask, &signo));

        switch (signo) {
            case SIGINT:
                // Безпечно беремо м'ютекс, бо ми у звичайному потоці!
                pthread_mutex_lock(&args->shared->mtx);
                // ... реакція на SIGINT ...
                pthread_mutex_unlock(&args->shared->mtx);
                break;

            case SIGQUIT:
                pthread_mutex_lock(&args->shared->mtx);
                args->shared->stop = 1;
                pthread_mutex_unlock(&args->shared->mtx);
                return NULL; // виходимо з потоку обробки сигналів

            default:
                fprintf(stderr, "Unexpected signal %d\n", signo);
                exit(EXIT_FAILURE);
        }
    }
    return NULL;
}

int main(void) {
    shared_t shared = { .stop = 0 };
    HANDLE_ERR(pthread_mutex_init(&shared.mtx, NULL));

    // 1. Блокуємо сигнали в main ДО створення будь-яких потоків!
    sigset_t mask, oldmask;
    sigemptyset(&mask);
    sigaddset(&mask, SIGINT);
    sigaddset(&mask, SIGQUIT);
    HANDLE_ERR(pthread_sigmask(SIG_BLOCK, &mask, &oldmask));

    // 2. Запускаємо окремий потік для сигналів
    pthread_t sig_tid;
    sig_args_t sig_args = { .shared = &shared, .mask = &mask, .seed = (unsigned int)time(NULL) };
    HANDLE_ERR(pthread_create(&sig_tid, NULL, signal_handler_thread, &sig_args));

    // 3. Тут створюємо робочі потоки (вони автоматично успадкують mask!)
    // ...

    // 4. Основний цикл / очікування робочих потоків
    while (1) {
        pthread_mutex_lock(&shared.mtx);
        int should_stop = shared.stop;
        pthread_mutex_unlock(&shared.mtx);
        if (should_stop)
            break;
        sleep(1);
    }

    // 5. Якщо робочі потоки закінчились самі (без SIGQUIT), розбуди signal-потік!
    // Варіант А: pthread_kill(sig_tid, SIGQUIT); (ігноруючи ESRCH)
    // Варіант Б: pthread_cancel(sig_tid);        (ігноруючи ESRCH, бо sigwait — точка скасування)
    HANDLE_ERR(pthread_join(sig_tid, NULL));

    HANDLE_ERR(pthread_mutex_destroy(&shared.mtx));
    HANDLE_ERR(pthread_sigmask(SIG_SETMASK, &oldmask, NULL));
    return EXIT_SUCCESS;
}
```

> [!CAUTION]
> **Коли цей шаблон спрацює НЕПРАВИЛЬНО (усі нюанси):**
> 1. **Поставив `pthread_sigmask` ПІСЛЯ `pthread_create`:** робочі потоки встигли успадкувати стару (незаблоковану) маску $\rightarrow$ `Ctrl+C` влучить у робочий потік і вб'є весь процес замість `sigwait`.
> 2. **Забув `sigemptyset(&mask)`:** `mask` на стеку містить випадкове сміття $\rightarrow$ UB або блокування випадкових сигналів.
> 3. **Зависання на `pthread_join(sig_tid, NULL)`:** якщо задача завершилась сама (без сигналу `SIGQUIT`), `signal_handler_thread` лишається **вічно спати в `sigwait`**. Перед `pthread_join(sig_tid, NULL)` його треба або розбудити через `pthread_kill(sig_tid, SIGQUIT)`, або скасувати через `pthread_cancel(sig_tid)` (обробивши можливий `ESRCH`, якщо потік уже вийшов!).
> 4. **Злипання сигналів (Coalescing):** звичайні сигнали (`SIGUSR1`, `SIGINT`) **не мають лічильника черги**. Якщо надіслати `SIGUSR1` 5 разів підряд, поки потік зайнятий, `sigwait` може прокинутися лише 1 раз.
> 5. **`SIGKILL` і `SIGSTOP`:** їх неможливо заблокувати або перехопити в `sigwait`.
> 6. **Плутанина `ERR` vs `HANDLE_ERR`:** `sigwait`, `pthread_sigmask` і `pthread_kill` повертають код помилки **напряму** (`HANDLE_ERR`), а `kill` ставить `errno` (`ERR`).
> 7. **Видалення з масиву в `prog19.c`:** при видаленні елементів не зсувають весь масив, а позначають видалений елемент як `DELETED_ITEM (-1)` і зменшують `arrayCount`. Якщо `arrayCount == 0`, не роби `rand() % arrayCount` (буде ділення на нуль!).

---

## 10. Скасування потоків (`pthread_cancel`) та Cleanup Handlers

Коли потік заснув надовго (`nanosleep`, `sleep`, `read`, `sigwait`) і не може перевірити прапорець `stop = 1`, його можна примусово зупинити через **`pthread_cancel`**.

### Ключові функції скасування

#### 1. `pthread_cancel` — надіслати запит на скасування (`man 3p pthread_cancel`)
```c
int pthread_cancel(pthread_t thread);
```
* **Повертає:** `0` при успіху або код помилки напряму (`ESRCH`, якщо потік уже не існує).
* **Важливо:** функція **не чекає**, поки потік завершиться — вона лише виставляє йому запит на скасування. Щоб дочекатись фактичного завершення, потрібен `pthread_join`.

#### 2. `pthread_setcancelstate` та `pthread_setcanceltype`
```c
int pthread_setcancelstate(int state, int *oldstate);
int pthread_setcanceltype(int type, int *oldtype);
```
* **Повертають:** `0` або код помилки напряму (`HANDLE_ERR`). `oldstate`/`oldtype` можна передати як `NULL`.
* **Стан (`state`):**
  * `PTHREAD_CANCEL_ENABLE` *(за замовчуванням)* — потік реагує на скасування.
  * `PTHREAD_CANCEL_DISABLE` — потік тимчасово ігнорує скасування (запит чекає, поки знову не ввімкнуть `ENABLE`).
* **Тип (`type`):**
  * `PTHREAD_CANCEL_DEFERRED` *(за замовчуванням і рекомендований)* — потік зупиняється **тільки на найближчій точці скасування (cancellation point)**: `nanosleep`, `sleep`, `read`, `write`, `pthread_join`, `sigwait`, `pthread_cond_wait` тощо (повний список: `man 7 pthreads`).
  * `PTHREAD_CANCEL_ASYNCHRONOUS` — зупиняється миттєво в будь-якій інструкції. **Небезпечно:** може обірвати `malloc`/`printf` або не встигнути прибрати ресурси.
* **Явна точка скасування:** `void pthread_testcancel(void);` — якщо потік крутиться в циклі без блокуючих функцій, додай цей виклик, щоб `pthread_cancel` міг його зупинити.

#### 3. Cleanup Handlers (`man 3p pthread_cleanup_push`, `pthread_cleanup_pop`)
Якщо потік скасують під час сну, коли він тримає м'ютекс, виділив пам'ять або збільшив лічильник — без прибирання виникне **deadlock** або **витік/зламаний лічильник**.

```c
void pthread_cleanup_push(void (*routine)(void*), void *arg);
void pthread_cleanup_pop(int execute);
```
* **Не повертають значення** (`void` — насправді реалізовані як макроси з `{` та `}`).
* Сигнатура функції-прибиральника: `void cleanup_func(void *arg);`.
* **Порядок виклику:** **LIFO** (як стек — остання додана функція виконається першою).
* **Коли спрацьовує `routine(arg)`:**
  1. Потік скасували через `pthread_cancel`.
  2. Потік викликав `pthread_exit()`.
  3. Потік дійшов до **`pthread_cleanup_pop(1)`** (будь-яке ненульове `execute` виконує `routine` і при звичайному проходженні коду; `0` — лише знімає зі стека без виконання).
  * *(При звичайному `return` із функції потоку cleanup handlers **НЕ** викликаються!)*

#### 4. Очікування скасованого потоку (`pthread_join`)
```c
void* res = NULL;
HANDLE_ERR(pthread_join(tid, &res));
if (res == PTHREAD_CANCELED) {
    // Потік був саме скасований!
}
```

#### 5. Вимірювання часу (`clock_gettime`, `man 7 time`)
```c
int clock_gettime(clockid_t clk_id, struct timespec *tp);
```
* **Повертає:** `0` при успіху, `-1` + `errno` (`ERR`).
* Використовуй **`CLOCK_MONOTONIC`** (не стрибає при зміні системного часу) або `CLOCK_REALTIME` (як у `prog20.c`).

---

## 11. Шаблон скасування з cleanup та підводні камені (`prog20.c`)

**Ідея завдання `prog20.c`:** `n <= 100` потоків-студентів проходять 1 $\rightarrow$ 2 $\rightarrow$ 3 курс (по 1 с на кожному) $\rightarrow$ інженери. `main` протягом 4 секунд кожні 100–300 мс відраховує (`pthread_cancel`) випадкового студента. Якщо студента відрахували під час сну на курсі, cleanup handler має відняти його з лічильника цього курсу.

### Чистий шаблон (з виправленням пасток `prog20.c`)

```c
#define YEARS_COUNT 4
#define ENGINEERS_IDX 3

typedef struct {
    int values[YEARS_COUNT];
    pthread_mutex_t mutexes[YEARS_COUNT];
} year_counters_t;

typedef struct {
    year_counters_t* counters;
    int current_year;
} student_args_t;

// Cleanup handler: безпечно зменшує лічильник поточного курсу
void decrement_counter(void* void_arg) {
    student_args_t* args = (student_args_t*)void_arg;
    int y = args->current_year;

    pthread_mutex_lock(&args->counters->mutexes[y]);
    args->counters->values[y]--;
    pthread_mutex_unlock(&args->counters->mutexes[y]);
}

void* student_work(void* void_arg) {
    // Можна передавати тільки year_counters_t*, а student_args_t тримати на стеку потоку!
    student_args_t args = { .counters = (year_counters_t*)void_arg, .current_year = 0 };

    for (args.current_year = 0; args.current_year < ENGINEERS_IDX; args.current_year++) {
        int y = args.current_year;

        pthread_mutex_lock(&args.counters->mutexes[y]);
        args.counters->values[y]++;
        pthread_mutex_unlock(&args.counters->mutexes[y]);

        // push і pop ОБОВ'ЯЗКОВО парні в одному блоці { ... }!
        pthread_cleanup_push(decrement_counter, &args);
        msleep(1000);           // nanosleep — точка скасування!
        pthread_cleanup_pop(1); // 1 = виконати decrement_counter і при переході, і при cancel
    }

    // Дійшов до інженерів
    pthread_mutex_lock(&args.counters->mutexes[ENGINEERS_IDX]);
    args.counters->values[ENGINEERS_IDX]++;
    pthread_mutex_unlock(&args.counters->mutexes[ENGINEERS_IDX]);
    return NULL;
}
```

### Як безпечно викликати `pthread_cancel` і `pthread_join` у `main`:
```c
// 1. Скасування: ігноруємо ESRCH, бо потік міг уже завершитись сам (став інженером за 3с!)
int err = pthread_cancel(tids[idx]);
if (err != 0 && err != ESRCH)
    HANDLE_ERR(err);

// 2. Збір результатів після завершення 4 секунд:
int expelled = 0;
for (int i = 0; i < n; i++) {
    void* res = NULL;
    HANDLE_ERR(pthread_join(tids[i], &res));

    if (res == PTHREAD_CANCELED) {
        expelled++;
    } else if (res != NULL) {
        // ТІЛЬКИ якщо потік повернув malloc-пам'ять, і це НЕ PTHREAD_CANCELED!
        free(res);
    }
}
```

> [!CAUTION]
> **Коли цей шаблон спрацює НЕПРАВИЛЬНО (усі нюанси):**
> 1. **`free(res)` на `PTHREAD_CANCELED`:** `PTHREAD_CANCELED` — це спецконстанта (часто `(void*)-1`), а не адреса купи! Якщо зробити `free(res)` без перевірки `res != PTHREAD_CANCELED` $\rightarrow$ миттєвий **Segfault**.
> 2. **Непарні `pthread_cleanup_push` / `pthread_cleanup_pop` або `return`/`break` між ними:** вони розкриваються в `{` і `}`. Вони **мусять** стояти в одному лексичному блоці `{ ... }`, і не можна робити `return` чи `break` між ними (інакше код не скомпілюється або отримаєш UB).
> 3. **`HANDLE_ERR(pthread_cancel(tid))` на потоці, який уже сам завершився:** якщо потік закінчився до виклику `pthread_cancel` (напр., студент закінчив навчання за 3с, а цикл іде 4с), `pthread_cancel` може повернути **`ESRCH`**, і `HANDLE_ERR` вб'є всю програму! Завжди перевіряй `if (err != 0 && err != ESRCH)`.
> 4. **Точка скасування всередині заблокованого м'ютекса:** `pthread_mutex_lock` сам **не є** точкою скасування, але якщо **після** `lock` і **до** `unlock` викликати `nanosleep`/`read`/`printf` без cleanup handler'а для `pthread_mutex_unlock` $\rightarrow$ при скасуванні м'ютекс залишиться заблокованим назавжди (**deadlock**)!
> 5. **Потік без точок скасування:** якщо в потоці є `while (1)` лише з обчисленнями (без `nanosleep`/`read`/`sigwait`), `pthread_cancel` у режимі `DEFERRED` **ніколи його не зупинить**. Треба додати `pthread_testcancel();`.
> 6. **Логічний баг із випадковим вибором у `prog20.c`:** цикл `do { idx = rand() % count; } while (removed[idx]);` починає дуже довго крутитися, коли лишилось мало активних студентів (і зависне навічно, якщо не перевірити `present == 0`). Краще вибирати `target = rand() % active_count` і пройтися циклом по невідрахованих (гарантовано $O(n)$).
> 7. **`nanosleep` у `msleep`:** якщо в програмі є ще й сигнали (напр. `SIGALRM` або `EINTR`), `nanosleep(&req, &rem)` поверне `-1` з `errno == EINTR`! Якщо ти написав `if (nanosleep(...) == -1) ERR(...)` без перевірки `errno == EINTR`, програма впаде. Правильно: `while (nanosleep(&req, &req) == -1 && errno == EINTR);`.

---

## 12. Шпаргалка «Uwagi i pytania» (Сигнали + Скасування)

Короткі відповіді на контрольні питання з туторіалу (часто трапляються на тесті/варштаті):

1. **Скільки потоків у `prog19.c`?**
   **Два:** головний потік (`main`, створений ОС разом із процесом) + один створений нами потік `signal_handling`.
2. **Чому в `prog19.c` очікування раз на секунду — це не поганий busy waiting (на відміну від `prog18.c`)?**
   Бо вивід раз на секунду — це частина умови задачі; якби її не було, ми б просто чекали завершення через `pthread_join`.
3. **Чому в прикладах `prog19.c`/`prog20.c` не перевіряють помилки `pthread_mutex_lock`/`unlock`?**
   Стандартний (default) тип м'ютекса не виконує додаткових перевірок і не повертає помилки в типових ситуаціях (на відміну від `PTHREAD_MUTEX_ERRORCHECK`, який розглядають на SOP2).
4. **Скільки м'ютексів у `prog20.c` і що вони захищають?**
   **4 м'ютекси** — по одному на кожен зі спільних лічильників (1, 2, 3 курс та інженери).
5. **Чи мусить `current_year` передаватись із `main`?**
   **Ні** — його зручніше тримати як локальну (автоматичну) змінну всередині функції потоку (як у шаблоні вище), передаючи в потік лише вказівник на `year_counters_t`.
6. **Які функції в `student_life` (`prog20.c`) є точками скасування і звідки це знати?**
   Тільки **`nanosleep`** (усередині `msleep`). Повний список точок скасування — у **`man 7 pthreads`**.
7. **Коли зменшується лічильник курсу в `prog20.c`?**
   У двох випадках: **під час скасування** потоку (cleanup handler) і **при знятті** handler'а через `pthread_cleanup_pop(1)` (звичайний перехід на наступний курс).
8. **Як альтернативно можна відміряти 4 секунди в `prog20.c` замість `clock_gettime`?**
   Викликати `alarm(4)` і заблокувати `SIGALRM` у всіх потоках, а в окремому потоці чекати `SIGALRM` через `sigwait` і виставляти прапорець завершення.

# SOP1 — Lab 3 (L3): Потоки, м'ютекси та сигнали

[Завдання на сайті](https://sop.mini.pw.edu.pl/pl/sop1/lab/l3/)

## Стартовий шаблон коду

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

## Sygnały

**Maska**

```c
sigset_t mask, oldmask;
sigemptyset(&mask);
sigaddset(&mask, SIGUSR1);
pthread_sigmask(SIG_BLOCK, &mask, &oldmask);
```

**Czekanie**

```c
// przy bledzie nie zwraca -1 tylko numer błedu
int sigwait(const sigset_t *restrict set, int *restrict sig);


int sigtimedwait(const sigset_t *restrict set, siginfo_t *restrict info,
  const struct timespec *restrict timeout);
```

**Wysyłanie**

```c
int kill(pid_t pid, int sig);
int pthread_kill(pthread_t thread, int sig);
```

`SIGINT` - `C-c`
`SIGQUIT` - `C-\`

- pid > 0 - sygnał jest wysyłany do procesu o PID równym pid
- pid = 0 - sygnał wysyłany jest do procesów należących do grupy procesów nadawcy (nadawca również otrzymuje sygnał)
- pid = -1 - sygnał wysyłany do wszystkich procesów, do których nadawca ma uprawnienia (w tym do samego siebie)
- pid < -1 - sygnał wysyłany jest do procesów o identyfikatorze grupy równym co do modułu pid

## Anulowanie wątków

```c
int pthread_setcancelstate(int state, int *oldstate);
int pthread_setcanceltype(int type, int *oldtype);
```

`PTHREAD_CANCEL_DISABLE`
`PTHREAD_CANCEL_ENABLE`

```c
void pthread_cleanup_push(void (*routine)(void*), void *arg);
```

> [!IMPORTANT]
> Na każde wywołanie pthread_cleanup_push musi przypadać odpowiadające mu pthread_cleanup_po

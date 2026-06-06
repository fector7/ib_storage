# Домашнее задание к занятию «2.2. Системы хранения данных: кеши, очереди, файловая система» - Лунев Федор Владимирович

## Часть 2: Отключение `default`
Вывод команд:
**ACL WHOAMI:**
```
(error) NOAUTH Authentication required.
```

**ACL LIST:**
```
(error) NOAUTH Authentication required.
```

**AUTH default:**
```
(error) WRONGPASS invalid username-password pair or user is disabled.
```

---

## Часть 3: Добавление пользователя `app`
Пароль был восстановлен из хеша: `secret`
После выполнения `AUTH app secret`:

**ACL WHOAMI:**
```
(error) NOPERM this user has no permissions to run the 'acl' command or its subcommand
```

**ACL LIST:**
```
(error) NOPERM this user has no permissions to run the 'acl' command or its subcommand
```

---

## Часть 4: Включение `default` обратно

**ACL WHOAMI:**
```
"default"
```

**ACL LIST:**
```
1) "user app on #2bb80d537b1da3e38bd30361aa855686bde0eacd7162fef6a25fe97bf527a25b ~* &* -@all +@write +@read"
2) "user default on nopass ~* &* +@all"
```

---

## Необязательная задача (ACL LOG)
Были сгенерированы два события:
1. Ошибка авторизации (ввод неверного пароля для `default`).
2. Ошибка доступа (попытка выполнения `CONFIG GET` пользователем `app`).

**ACL LOG (вывод из живой сессии):**
```
1)  1) "count"
    2) (integer) 1
    3) "reason"
    4) "command"
    5) "context"
    6) "toplevel"
    7) "object"
    8) "config"
    9) "username"
   10) "app"
...
2)  1) "count"
    2) (integer) 1
    3) "reason"
    4) "auth"
    5) "context"
    6) "toplevel"
    7) "object"
    8) "AUTH"
    9) "username"
   10) "default"
```

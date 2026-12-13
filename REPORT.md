\<div dir="rtl">

# گزارش پروژهٔ اول اصول سیستم‌های عامل

## پیاده‌سازی فراخوانی سیستمی `getppid` در H4X

تابع `getppid()` شناسهٔ والد پردازهٔ جاری را از هسته می‌گیرد. در آزمایش روی QEMU، این تابع برای شِل اصلی مقدار ۱ و برای شِل تو‌در‌تو مقدار ۲ را برگرداند. هر دو مقدار با ستون `PPID` در خروجی `ps` مطابقت داشتند.

## تغییرات کد

| فایل               | تغییر و دلیل آن                                                                                                                                         |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kernel/syscall.h` | شمارهٔ ۲۴ به `SYS_getppid` اختصاص یافت. اندازهٔ جدول `NSYSCALL` به ۲۵ افزایش یافت تا خانهٔ ۲۴ در دسترس باشد.                                            |
| `kernel/syscall.c` | تابع `sys_getppid` معرفی و در خانهٔ ۲۴ جدول `handlers` ثبت شد تا هسته درخواست را به تابع مربوط برساند.                                                  |
| `kernel/sysproc.c` | تابع `sys_getppid` با `myproc()` پردازهٔ جاری را پیدا می‌کند و مقدار `parent_pid` آن را برمی‌گرداند. اگر پردازهٔ جاری وجود نداشته باشد، خروجی `-1` است. |
| `user/user.h`      | اعلان `int getppid(void);` اضافه شد تا برنامه‌های کاربر بتوانند تابع را فراخوانی کنند.                                                                  |
| `user/ulib.c`      | تابع `getppid()` با استفاده از `usyscall` درخواست را به هسته می‌فرستد و نتیجه را به برنامه برمی‌گرداند.                                                 |
| `user/sh.c`        | دستور `getppid` به شِل و راهنمای `help` اضافه شد. شِل تابع را مستقیماً فراخوانی و نتیجه را چاپ می‌کند.                                                  |

## مسیر درخواست و پاسخ

\<div dir="ltr">

```mermaid
flowchart TD
    A["Shell · getppid()"] --> B["usyscall · a7 = 24"]
    B -->|ecall| C["uservec → usertrap"]
    C --> D["syscall(tf) → handlers[24]"]
    D --> E["sys_getppid(tf)"]
    E --> F["myproc() → parent_pid"]
    F --> G["tf->a0 = parent_pid"]
    G --> H["userret · restore a0"]
    H -->|sret| I["getppid() → Shell · print PPID"]
```

\</div>

۱. با وارد کردن دستور `getppid`، شِل تابع `getppid()` را صدا می‌زند. تابع `usyscall` شمارهٔ ۲۴ را در ثبات `a7` قرار می‌دهد و دستور `ecall` را اجرا می‌کند.

۲. پردازنده وارد هسته می‌شود. `uservec` ثبات‌ها را در `trapframe` ذخیره می‌کند و `usertrap` پس از تشخیص فراخوانی سیستمی، `syscall(tf)` را صدا می‌زند.

۳. تابع `syscall` شماره را از `tf->a7` می‌خواند، `sys_getppid` را از جدول انتخاب می‌کند و نتیجه را در `tf->a0` قرار می‌دهد. هنگام بازگشت، `userret` مقدار را در ثبات `a0` بازیابی می‌کند و شِل آن را چاپ می‌کند.

## ساخت و آزمایش

پروژه با اجرای سه دستور زیر در اوبونتو از نو ساخته و در QEMU اجرا شد.

\<div dir="ltr">

```bash
make clean
make
make qemu
```

\</div>

### شِل اصلی

دستور `help` گزینهٔ جدید `getppid` را در بخش `Processes and time` نمایش داد. سپس با اجرای `ps` مشخص شد که شِل با شناسهٔ ۲ در حال اجراست و والد آن پردازهٔ `init` با شناسهٔ ۱ است.

\<div dir="ltr">

```text
H4X[1]:/$ ps
PID  STATE      NAME  PPID
1    SLEEPING   init  0
2    RUNNING    sh    1
H4X[1]:/$ getppid
1
```

\</div>

### شِل تو‌در‌تو

با دستور `shell` شِل دوم ایجاد شد. دستور `history` شناسهٔ شِل‌های سطح اول و دوم را به‌ترتیب ۲ و ۳ نشان داد.

\<div dir="ltr">

```text
H4X[1]:/$ shell
Entering shell level 2 (pid 3). Type exit to return.
Type 'help' for commands.
H4X[2]:/$ ps
PID  STATE      NAME  PPID
1    SLEEPING   init  0
2    SLEEPING   sh    1
3    RUNNING    sh    2
H4X[2]:/$ history
Active shell levels: 2
  level 1  shell pid 2
  level 2  shell pid 3
H4X[2]:/$ getppid
2
```

\</div>

در ردیف پردازهٔ ۳، مقدار ستون `PPID` برابر ۲ است. این عدد هم با خروجی `getppid` و هم با شناسهٔ شِل سطح اول در `history` برابر است. در این آزمایش، دستورهای قبلی `help`، `ps`، `shell` و `history` نیز به‌درستی اجرا شدند.

\</div>

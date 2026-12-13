# گزارش پروژهٔ اول اصول سیستم‌های عامل

## پیاده‌سازی فراخوانی سیستمی `getppid` در H4X

تابع <span dir="ltr">getppid()</span> شناسهٔ والد پردازهٔ جاری را از هسته می‌گیرد. در آزمایش روی QEMU، این تابع برای شِل اصلی مقدار ۱ و برای شِل تو‌در‌تو مقدار ۲ را برگرداند. هر دو مقدار با ستون PPID در خروجی ps مطابقت داشتند.

## تغییرات کد

<table dir="rtl">
<thead>
<tr>
<th align="right">فایل</th>
<th align="right">تغییر و دلیل آن</th>
</tr>
</thead>
<tbody>
<tr>
<td dir="ltr">kernel/syscall.h</td>
<td dir="rtl" align="right">شمارهٔ ۲۴ به SYS_getppid اختصاص یافت. اندازهٔ جدول NSYSCALL به ۲۵ افزایش یافت تا خانهٔ ۲۴ در دسترس باشد.</td>
</tr>
<tr>
<td dir="ltr">kernel/syscall.c</td>
<td dir="rtl" align="right">تابع sys_getppid معرفی و در خانهٔ ۲۴ جدول handlers ثبت شد تا هسته درخواست را به تابع مربوط برساند.</td>
</tr>
<tr>
<td dir="ltr">kernel/sysproc.c</td>
<td dir="rtl" align="right">تابع sys_getppid با <span dir="ltr">myproc()</span> پردازهٔ جاری را پیدا می‌کند و مقدار parent_pid آن را برمی‌گرداند. اگر پردازهٔ جاری وجود نداشته باشد، خروجی <span dir="ltr">-1</span> است.</td>
</tr>
<tr>
<td dir="ltr">user/user.h</td>
<td dir="rtl" align="right">اعلان <span dir="ltr">int getppid(void);</span> اضافه شد تا برنامه‌های کاربر بتوانند تابع را فراخوانی کنند.</td>
</tr>
<tr>
<td dir="ltr">user/ulib.c</td>
<td dir="rtl" align="right">تابع <span dir="ltr">getppid()</span> با استفاده از usyscall درخواست را به هسته می‌فرستد و نتیجه را به برنامه برمی‌گرداند.</td>
</tr>
<tr>
<td dir="ltr">user/sh.c</td>
<td dir="rtl" align="right">دستور getppid به شِل و راهنمای help اضافه شد. شِل تابع را مستقیماً فراخوانی و نتیجه را چاپ می‌کند.</td>
</tr>
</tbody>
</table>

## مسیر درخواست و پاسخ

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

۱. با وارد کردن دستور getppid، شِل تابع <span dir="ltr">getppid()</span> را صدا می‌زند. تابع usyscall شمارهٔ ۲۴ را در ثبات a7 قرار می‌دهد و دستور ecall را اجرا می‌کند.

۲. پردازنده وارد هسته می‌شود. uservec ثبات‌ها را در trapframe ذخیره می‌کند و usertrap پس از تشخیص فراخوانی سیستمی، <span dir="ltr">syscall(tf)</span> را صدا می‌زند.

۳. تابع syscall شماره را از <span dir="ltr">tf-&gt;a7</span> می‌خواند، sys_getppid را از جدول انتخاب می‌کند و نتیجه را در <span dir="ltr">tf-&gt;a0</span> قرار می‌دهد. هنگام بازگشت، userret مقدار را در ثبات a0 بازیابی می‌کند و شِل آن را چاپ می‌کند.

## ساخت و آزمایش

پروژه با اجرای سه دستور زیر در اوبونتو از نو ساخته و در QEMU اجرا شد.

```bash
make clean
make
make qemu
```

### شِل اصلی

دستور help گزینهٔ جدید getppid را در بخش Processes and time نمایش داد. سپس با اجرای ps مشخص شد که شِل با شناسهٔ ۲ در حال اجراست و والد آن پردازهٔ init با شناسهٔ ۱ است.

```text
H4X[1]:/$ ps
PID  STATE      NAME  PPID
1    SLEEPING   init  0
2    RUNNING    sh    1
H4X[1]:/$ getppid
1
```

### شِل تو‌در‌تو

با دستور shell شِل دوم ایجاد شد. دستور history شناسهٔ شِل‌های سطح اول و دوم را به‌ترتیب ۲ و ۳ نشان داد.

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

برای بررسی درستی نتیجه، خروجی getppid را با خروجی ps و history مقایسه کردم. مقدار برگشتی برای شِل دوم برابر ۲ بود که با مقدار ستون PPID در خروجی ps و شناسهٔ شِل اول در خروجی history مطابقت داشت. همچنین دستورهای help، ps، shell و history مانند قبل به‌درستی کار می‌کردند.

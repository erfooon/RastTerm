# RastTerm

Lightweight UTF-8 Persian and mixed-direction text formatting for Windows, macOS, and Linux terminals.

[انتشار در مخزن‌ها](PUBLISHING.md) · [مجوز MIT](LICENSE)

`persian-rtl` یک فیلتر خط‌به‌خط C++ برای خروجی متنی CLIهاست. ورودی و خروجیِ pipe یا فایل UTF-8 هستند. در هر خط، اولین نویسهٔ جهت‌دار جهت پایه را تعیین می‌کند و الگوریتم Unicode جای بخش‌های فارسی، انگلیسی و اعداد را مشخص می‌کند. ICU فرم متصل حروف فارسی را هم آماده می‌کند.

وقتی خروجی مستقیم به ترمینال می‌رود، خط‌های راست‌به‌چپ تا عرض ترمینال راست‌چین می‌شوند. برای خروجیِ منتقل‌شده به فایل یا pipe، `--width 80` عرض را صریحاً تعیین می‌کند. گزینهٔ `--width 0` فاصله‌گذاری را غیرفعال می‌کند و `--no-shape` فقط شکل‌دهی حروف را غیرفعال می‌کند.

برای دیدن نتیجه بعد از نصب، این نمونه را در Bash، Zsh یا Fish اجرا کنید.

```sh
printf '%s\n' 'سلام، نسخه API 123 آماده است.' | persian-rtl --width 60
```

در PowerShell همین نمونه را با ماژول اجرا کنید.

```powershell
'سلام، نسخه API 123 آماده است.' | Format-PersianTerminal -Width 60
```

در هر دو نمونه، خط در عرض ۶۰ ستون راست‌چین می‌شود و `API 123` به ترتیب اصلی‌اش خوانده می‌شود.

## نصب با یک فرمان

پس از انتشار اولین GitHub Release، در نمونه‌ها `OWNER` را با نام حساب GitHub صاحب مخزن `rastterm` جایگزین کنید. هر نصب‌کننده بستهٔ همان سیستم را از GitHub Releases می‌گیرد و SHA-256 آن را بررسی می‌کند. اجرای دوبارهٔ فرمان، آخرین نسخهٔ منتشرشده را نصب می‌کند.

**Debian 12 و 13 یا Ubuntu 22.04، 24.04 و 26.04 روی x64 و ARM64**

```sh
sh -c 'repo=OWNER/rastterm; f=$(mktemp) || exit; curl -fsSL "https://github.com/$repo/releases/latest/download/install-linux.sh" -o "$f" && sh "$f" "$repo"; result=$?; rm -f "$f"; exit "$result"'
```

نصب‌کننده بستهٔ `.deb` را با APT نصب می‌کند و در صورت شناسایی Bash، Zsh یا Fish تنظیم راه‌اندازی را به پروفایل کاربر اضافه می‌کند. می‌توانید بستهٔ مناسب سیستم را هم مستقیماً از Releases بگیرید و با `sudo apt install ./نام-فایل.deb` نصب کنید. نصب صرف با `sudo apt install rastterm` به ثبت بسته در یک مخزن APT و افزودن آن مخزن روی سیستم کاربر نیاز دارد.

**Windows 10 نسخهٔ 1903 به بعد روی x64 یا Windows 11 روی ARM64، با PowerShell 5.1 یا 7**

```powershell
& { $repo='OWNER/rastterm'; $f=Join-Path $env:TEMP ('rastterm-' + [guid]::NewGuid().ToString('N') + '.ps1'); try { Invoke-WebRequest -UseBasicParsing "https://github.com/$repo/releases/latest/download/install-windows.ps1" -OutFile $f -ErrorAction Stop; & $f -Repository $repo } finally { Remove-Item -LiteralPath $f -ErrorAction SilentlyContinue } }
```

نسخهٔ ویندوز را در هر نسخهٔ PowerShell که می‌خواهید فعال باشد اجرا کنید. فایل‌ها در `%LOCALAPPDATA%\RastTerm` نصب می‌شوند و با باز کردن تب جدید، ماژول از پروفایل همان شل بارگذاری می‌شود.

**macOS 15 به بعد، یا نصب کاربری روی لینوکس و FreeBSD**

```sh
sh -c 'repo=OWNER/rastterm; f=$(mktemp) || exit; curl -fsSL "https://github.com/$repo/releases/latest/download/install-unix-user.sh" -o "$f" && sh "$f" "$repo"; result=$?; rm -f "$f"; exit "$result"'
```

در macOS، نصب‌کننده فایل اجرایی مناسب Intel یا Apple Silicon را می‌گیرد و برای ICU از Homebrew استفاده می‌کند. در لینوکس و FreeBSD، فیلتر را از سورس می‌سازد و به CMake، کامپایلر C++17 و بستهٔ توسعهٔ ICU نیاز دارد. فایل‌ها در `~/.local` نصب می‌شوند. کاربران Fedora و openSUSE می‌توانند RPM مناسب سیستم را هم در Releases پیدا کنند.

## انتشار در GitHub

فایل‌های پروژه را در مخزن عمومی `rastterm` قرار دهید. با ارسال تگ نسخه، گردش‌کار GitHub Actions بسته‌ها را می‌سازد، نصبشان را آزمایش می‌کند و فایل‌ها و checksumها را به یک Release اضافه می‌کند. اجرای دستی گردش‌کار از تب Actions امکان بررسی ساخت بدون انتشار را فراهم می‌کند.

```sh
git tag v0.1.0
git push origin v0.1.0
```

مسیر ثبت در WinGet، Homebrew، Debian و Ubuntu، Fedora، openSUSE، Arch، Alpine، Nix و مخزن‌های دیگر در [راهنمای انتشار](PUBLISHING.md) آمده است. RastTerm تحت [مجوز MIT](LICENSE) است.

## ویندوز

اگر فایل آمادهٔ x64 در `build/persian-rtl.exe` موجود است، مستقیماً از `Import-Module` شروع کنید. فایل اجرایی از ICU داخلی Windows 10 نسخهٔ 1903 به بعد و Windows 11 استفاده می‌کند. برای ساخت از سورس، CMake و ابزارهای C++ ویژوال استودیو با Windows SDK نسخهٔ 10.0.18362 یا جدیدتر را نصب کنید.

```powershell
cmake -S . -B build
cmake --build build --config Release
Import-Module ./PersianTerminal.psm1
'سلام API 123، نسخه آماده است' | Format-PersianTerminal -Width 60
Get-Content -Encoding utf8 ./report.txt | Format-PersianTerminal
my-cli 2>&1 | Format-PersianTerminal
```

ماژول در Windows PowerShell 5.1 و PowerShell 7 کار می‌کند. آن را می‌توانید همراه `persian-rtl.exe` در یک پوشه بگذارید یا فایل اجرایی را روی `PATH` قرار دهید. خود فایل اجرایی از CMD هم قابل اجراست.

برای بارگذاری نسخهٔ جدید ماژول، از پوشهٔ پروژه `Import-Module ./PersianTerminal.psm1 -Force` را اجرا کنید. اگر فایل ماژول را به پوشهٔ دیگری کپی کرده‌اید، ابتدا نسخهٔ آن پوشه را با فایل جدید جایگزین کنید. برای به‌روزرسانی‌ای که فقط فایل ماژول را تغییر می‌دهد، ساخت دوبارهٔ فایل اجرایی لازم نیست.

## لینوکس

در Debian و Ubuntu، بسته‌های `build-essential`، `cmake` و `libicu-dev` را نصب کنید. سپس در پوشهٔ پروژه اجرا کنید.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
printf '%s\n' 'سلام API 123، نسخه آماده است' | ./build/persian-rtl
my-cli 2>&1 | ./build/persian-rtl
```

برای نصب فایل اجرایی در حساب کاربری از `cmake --install build --prefix "$HOME/.local"` استفاده کنید. در PowerShell روی لینوکس هم می‌توانید ماژول را با `Import-Module ./PersianTerminal.psm1` بارگذاری کنید.

## راه‌اندازی خودکار

در هر نسخهٔ PowerShell یک بار از پوشهٔ پروژه اجرا کنید. نصب‌کننده یک بخش به پروفایل کاربری همان نسخه اضافه می‌کند و باز کردن تب جدید آن را فعال می‌کند.

```powershell
./Install-PersianTerminalProfile.ps1
```

در Bash، Zsh و Fish پس از نصب با CMake، مطمئن شوید `$HOME/.local/bin` در `PATH` است و خط مربوط به شل خود را به فایل راه‌اندازی تعاملی آن اضافه کنید.

| شل | فایل متداول | خط راه‌اندازی |
| --- | --- | --- |
| Bash | `~/.bashrc` | `eval "$(persian-terminal-run --init bash)"` |
| Zsh | `~/.zshrc` | `eval "$(persian-terminal-run --init zsh)"` |
| Fish | `~/.config/fish/config.fish` | `if status is-interactive; persian-terminal-run --init fish \| source; end` |

حالت خودکار خروجی متنی `codex exec`، `claude -p`، `gemini -p`، `agy -p`، فرمان‌های `gcloud info`، `gcloud version` و چند فرمان فهرست‌کردن Google Cloud را پوشش می‌دهد. ابزارهای متنی رایج مانند `ping`، `whoami` و `uname` هم در فهرست پیش‌فرض هستند. حالت تعاملی این CLIها، درخواست‌های JSON و خروجی هدایت‌شده به فایل یا pipeline از فیلتر خودکار عبور نمی‌کنند.

- در PowerShell، نصب‌کننده فهرست را با `-CommandName` می‌گیرد. فهرست جدید جایگزین فهرست قبلی می‌شود. در تب تعاملی، تغییرات روی فرمان ساده‌ای که با Enter پذیرفته می‌شود اعمال می‌شوند. Enter سفارشی یا حالت Vi حفظ می‌شود. تاریخچه ممکن است دستور آماده‌شده با فیلتر را ذخیره کند. برای اجرای مستقیم می‌توان از مسیر کامل فایل اجرایی استفاده کرد.
- در Bash و Zsh، برای افزودن CLI متنی، می‌توانید `alias my-cli='persian-terminal-run my-cli'` را کنار خط راه‌اندازی بگذارید. معادل Fish آن `alias my-cli 'persian-terminal-run my-cli'` است. پیش‌فرض‌ها alias و function موجود را حفظ می‌کنند. برای یک اجرا بدون فیلتر از `command my-cli` استفاده کنید.
- در شل‌های دیگر، خود فیلتر از طریق pipe کار می‌کند. در لینوکس می‌توانید از `persian-terminal-run my-cli` هم استفاده کنید. راه‌اندازی خودکار به یکپارچه‌سازی شل وابسته است.
- متغیر محیطی `PERSIAN_TERMINAL_DISABLE=1` فیلتر خودکار را برای نشست جاری خاموش می‌کند. برای توقف بارگذاری در نشست‌های بعدی، بخش `PersianTerminal startup` را از پروفایل PowerShell یا خط راه‌اندازی را از تنظیمات شل لینوکس بردارید.

## محدودهٔ کاربرد

- فیلتر برای خروجی متنی و ترمینال‌هایی است که ترتیب بصری را از چپ به راست نمایش می‌دهند. در ترمینالی که خودش BiDi را اجرا می‌کند، فیلتر را کنار بگذارید تا متن دوبار مرتب نشود.
- خط‌هایی که tab، کد رنگ ANSI یا نویسهٔ کنترلی دارند دست‌نخورده عبور می‌کنند. برای اصلاح متن رنگی، اگر CLI پشتیبانی می‌کند، گزینهٔ `--no-color` یا متغیر `NO_COLOR` را به کار ببرید.
- برنامه‌های تمام‌صفحه، ویرایش خط فرمان و نوار پیشرفت مبتنی بر جابه‌جایی مکان‌نما خارج از محدودهٔ فیلتر هستند.
- خروجی به ترتیب بصری ذخیره می‌شود. برای جست‌وجو، کپی متن اصلی یا پردازش JSON و CSV، خروجی اصلی را نگه دارید. نتیجهٔ شکل‌دهی به فونت ترمینال وابسته است و محاسبهٔ عرض برخی توالی‌های ایموجی تقریبی است.

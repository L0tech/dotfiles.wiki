### Завантажити драйвери

`yay -Sy --noconfirm epson-inkjet-printer-escpr`

У разі будь-якої проблеми та для отримання додаткової інформації див.: AUR epson-inkjet-printer-escpr .

* * *

### Завантажити CUPS

`` `sudo pacman -Sy cups cups-pdf` ``

* * *

### Запустити CUPS

`sudo systemctl start org.cups.cupsd.service`

`sudo systemctl enable org.cups.cupsd.service`

* * *

### Налаштування принтера

В браузері ввести URL:

`localhost:631/admin`

* * *

Джерело: *https://tutorialforlinux.com/2020/03/10/step-by-step-driver-epson-l3050-l3060-l3070-manjaro-gnu-linux-installation/2/*
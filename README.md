# ESQ Service

Сервисные программы ООО «Элком» для оборудования ESQ (Modbus RTU / TCP, Windows). С версии 2.13.0 — две программы:

| Программа | Оборудование | Установщик | Руководство |
|---|---|---|---|
| **ESQ Service НВ** | низковольтные ПЧ ESQ-500/600, ESQ-770, ESQ F790, ESQ F190S, ESQ-230 | [`releases/ESQ_Service_Setup.exe`](releases/ESQ_Service_Setup.exe) | [`README_user.txt`](README_user.txt) |
| **ESQ Service ВВ** | ВВ ПЧ ESQ F ME800, ME800-R, ME800S, УПП ESQ F HVS | [`releases/ESQ_HV_Service_Setup.exe`](releases/ESQ_HV_Service_Setup.exe) | [`hv/README_user.txt`](hv/README_user.txt) |

**Установка:** скачайте и запустите установщик нужной программы — он загрузит и установит последнюю версию. Дальше программа обновляется сама: «Связь и настройки» → «Обновление программы». Прежние установки ESQ Service обновляются до «ESQ Service НВ»; для высоковольтного оборудования установите «ESQ Service ВВ» — настройки и пароль она перенесёт сама.

**Без интернета:** архив из [`releases/`](releases/) распакуйте поверх папки программы: `ESQ_ME800_Update_x.y.z.zip` — для «ESQ Service НВ», `ESQ_HV_Update_x.y.z.zip` — для «ESQ Service ВВ».

В программе руководство открывается клавишей F1.

Это репозиторий раздачи: в нём только готовые файлы программ. www.elcomspb.ru

# РГР з дисципліни «Операційні системи»

**Тема:** Розгортання WordPress веб-аплікації із використанням Docker Compose  
**Виконав:** ст. гр. ПП-24 Прилуцький Денис (НУ «Львівська політехніка», кафедра САП)

## Склад сервісів (`docker-compose.yml`)
- `db-prylutskyi` — MySQL 8.0 (`dbdata:/var/lib/mysql`)
- `wordpress-prylutskyi` — WordPress 5.1.1 PHP-FPM Alpine (`wordpress:/var/www/html`)
- `webserver-prylutskyi` — Nginx 1.15.12 Alpine (порти `80` та `443`, редірект HTTP → HTTPS, OpenSSL сертифікат для `denys-prylutskyi.local`)

## Запуск
1. Додайте до файлу `hosts` рядок `127.0.0.1 denys-prylutskyi.local www.denys-prylutskyi.local`.
2. Створіть файл `.env` із змінними `MYSQL_DATABASE`, `MYSQL_ROOT_PASSWORD`, `MYSQL_USER`, `MYSQL_PASSWORD` (файл `.env` виключено з репозиторію через `.gitignore`).
3. Виконайте:
   ```bash
   docker compose up -d
   ```

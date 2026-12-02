# Дикая природа

Одностраничная фотогалерея на HTML и CSS. Traefik принимает внешний трафик на портах `80` и `443`, перенаправляет HTTP на HTTPS и передаёт запросы к сайту во внутренний контейнер Nginx. Nginx отдаёт файлы из `site/`. Фотографии хранятся в проекте.

## Запуск на сервере

1. Направьте DNS-запись `A` вашего домена на публичный IPv4 сервера. Если используете `AAAA`, она должна указывать на доступный IPv6 этого же сервера. Откройте входящие TCP-порты `80` и `443`.
2. Скопируйте `.env.example` в `.env`. Укажите свой домен в `SITE_DOMAIN` без `https://` и пути, а в `ACME_EMAIL` укажите контактный email.
3. Из папки проекта выполните:

   ```sh
   docker compose up -d
   docker compose logs -f traefik
   ```

Откройте `https://<ваш-домен>` после выпуска сертификата. Traefik получает и продлевает сертификат Let's Encrypt через HTTP-01. Именованный том `acme-data` хранит сертификаты и ключи между перезапусками. [Документация Traefik](https://doc.traefik.io/traefik/reference/install-configuration/tls/certificate-resolvers/acme/)

## Локальный просмотр

Откройте `site/index.html` в браузере.

## Фотографии

- Морское Око — [Pavel Keyzik](https://unsplash.com/photos/a-large-body-of-water-surrounded-by-mountains-3cRY2JBuYMs).
- Горы — [Maximilian Brand](https://unsplash.com/photos/jagged-mountain-peaks-with-clouds-and-pine-trees-1InrYesblt4).
- Лес — [Bessonov Olexy](https://unsplash.com/photos/looking-up-through-green-forest-canopy-towards-sunlight-hqgNPDaYpTs).
- Побережье — [Adriel Sand](https://unsplash.com/photos/a-man-standing-on-top-of-a-cliff-next-to-the-ocean-B9OsMOnARRs).

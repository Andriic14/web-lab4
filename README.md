# Каталог фільмів та серіалів: ЛР4

Навчальний проєкт з дисципліни «Клієнтські технології Web-програмування».
Лабораторна робота №4: вебформи та елементи керування.

## Словник полів моделі

Назви полів (`name`) у форматі camelCase використовуються без змін
у розмітці, валідації засобами JavaScript, TypeScript-інтерфейсах і JSON API.

### Елемент каталогу (форми додавання та редагування)

| name | Опис | Елемент керування | Тип даних | Обмеження |
|---|---|---|---|---|
| id | Ідентифікатор (лише редагування) | input type="hidden" | number | – |
| title | Назва | input type="text" | string | required, minlength 2, maxlength 100 |
| code | Код каталогу | input type="text" | string | required, pattern `(MOV\|SER)-[0-9]{4}` |
| type | Тип | input type="radio" | "movie" \| "series" | required |
| genre | Жанр | select | string | required, перший пункт порожній |
| premiereDate | Дата прем'єри | input type="date" | string (РРРР-ММ-ДД) | required, min 1895-12-28, max 2030-12-31 |
| duration | Тривалість фільму, хв | input type="number" | number \| null | min 1, max 600, step 1 |
| episodes | Кількість серій | input type="number" | number \| null | min 1, max 200, step 1 |
| poster | Постер | input type="file" | string (шлях) | accept image/jpeg, image/webp, image/avif |
| plot | Короткий сюжет | textarea | string | maxlength 500 |
| watched | Переглянуто | input type="checkbox" | boolean | – |

### Відгук відвідувача (сторінка деталей)

| name | Опис | Елемент керування | Тип даних | Обмеження |
|---|---|---|---|---|
| filmCode | Код фільму | input type="hidden" | string | – |
| reviewerName | Ім'я | input type="text" | string | maxlength 60, autocomplete="name" |
| email | Електронна пошта | input type="email" | string | required, autocomplete="email" |
| phone | Телефон | input type="tel" | string \| null | pattern `\+380[0-9]{9}`, autocomplete="tel" |
| rating | Оцінка | input type="radio" | 1 \| 2 \| 3 \| 4 \| 5 | required |
| companions | З ким дивилися | input type="text" + datalist | string | maxlength 40 |
| comment | Коментар | textarea | string | minlength 10, maxlength 1000 |
| agreement | Згода з правилами публікації | input type="checkbox" | boolean | required |

## Примітки

- `duration` заповнюють для фільмів, `episodes` для серіалів. Умовну
  обов'язковість засобами HTML задати неможливо, її додаватиме JavaScript.
- Непозначений прапорець (`watched`, `agreement`) не надсилається.
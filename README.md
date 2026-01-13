# DQl


### Домашнее задание: SQL-запросы (DQL)

**Задание 1**
> Получите уникальные названия районов из таблицы с адресами, которые начинаются на “K” и заканчиваются на “a” и не содержат пробелов.

Для выборки использовался оператор `DISTINCT` для уникальности и `LIKE` с шаблоном `K%a` для фильтрации.

```sql
SELECT DISTINCT district
FROM address
WHERE district LIKE 'K%a' 
  AND district NOT LIKE '% %';
  ```


Задание 2

Получите информацию по платежам с 15 по 18 июня 2005 года включительно, сумма которых превышает 10.00.
Фильтрация выполнена по диапазону дат и пороговому значению суммы.

```
SELECT *
FROM payment
WHERE payment_date >= '2005-06-15 00:00:00'
  AND payment_date <= '2005-06-18 23:59:59'
  AND amount > 10.00;

  ```




Задание 3

Получите последние пять аренд фильмов.
Использована сортировка по дате аренды в обратном порядке (DESC) и ограничение выборки (LIMIT).

```
SQL
SELECT *
FROM rental
ORDER BY rental_date DESC
LIMIT 5;

``


Задание 4

Получите активных покупателей (Kelly или Willie), переведите имя/фамилию в нижний регистр и замените 'll' на 'pp'.
Для преобразования строк использованы функции LOWER и REPLACE. Условие фильтрации объединяет проверку активности и выбор имен через оператор OR.

code
SQL
SELECT 
    REPLACE(LOWER(first_name), 'll', 'pp') AS processed_first_name,
    LOWER(last_name) AS processed_last_name
FROM customer
WHERE active = 1 
  AND (first_name = 'Kelly' OR first_name = 'Willie');
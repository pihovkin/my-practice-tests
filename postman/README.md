# Postman API tests - jsonplaceholder

Практика тестових скриптів у Postman на публічному API [jsonplaceholder](https://jsonplaceholder.typicode.com).
Колекція перевіряє не тільки статус-код, а й дані у відповіді, і передає змінні між запитами.

## Що перевіряється

| Запит | Метод | Перевірки |
|---|---|---|
| Get user 1 | GET /users/1 | статус 200, `id = 1`, `email` містить `@` |
| Get posts of user (variable) | GET /posts?userId={{userId}} | 10 постів, усі `userId` дорівнюють змінній з попереднього запиту |
| Get post | GET /posts/1 | статус 200, поля відповіді |
| Get missing post | GET /posts/99999 | негативний кейс: статус 404, тіло `{}`, немає поля `id` |
| Get user | GET /users/{{userId}} | статус 200 |
| Get posts of user | GET /posts?userId={{userId}} | статус 200 |
| Create post | POST /posts | статус 201, тіло відповіді містить надіслані дані |
| Update post | PUT /posts/1 | статус 200, оновлені поля |

## Змінні

- `baseUrl` - https://jsonplaceholder.typicode.com
- `userId` - виставляється скриптом у запиті "Get user 1" через `pm.collectionVariables.set("userId", user.id)` і далі підставляється в наступні запити.

## Як запустити

1. Імпортувати `postman-collection.json` у Postman (Import → File).
2. Відкрити колекцію → Run (Collection Runner) → Run.
3. Або з командного рядка через [newman](https://learning.postman.com/docs/collections/using-newman-cli/command-line-integration-with-newman/):

```
npx newman run postman-collection.json
```

## Що це показує

- перевірка статус-кодів і негативний кейс (404: статус, тіло і відсутність поля `id`)
- перевірка полів JSON-відповіді
- перевірка колекції даних (forEach по масиву)
- звʼязування запитів через змінні колекції

Test cases POST_create_user - https://petstore.swagger.io/#/user/createUsersWithListInput
1. POST_CreateSingleUser_ValidData_Returns200_AndUserIsCreated (Створення одного користувача з валідними даними → 200 і користувач створений)
   Передумови: Підготовлено валідне тіло запиту – масив з 1 користувача з усіма полями, типи даних відповідають моделі (id: integer, userStatus: integer, решта: string).
   Кроки:
     1) Надіслати POST /user/createWithList з масивом з 1 юзера.
     2) Виконати GET /user/{username} створеного юзера.
   Очікуваний результат:
     - Статус-код POST = 200.
     - У відповіді POST: code = 200, type = "unknown", message = "ok".
     - Статус-код GET = 200, повертаються дані створеного користувача.

2. POST_CreateMultipleUsers_TwoValidUsers_Returns200_ButUsersNotCreated (Спроба створити двох валідних користувачів → 200, але користувачі не створені)
   Передумови: Валідне тіло запиту – масив з 2 різними валідними користувачами (різні id та username).
   Кроки:
     1) Надіслати POST /user/createWithList з масивом з 2 користувачів.
     2) Для кожного з двох username виконати GET /user/{username}.
   Очікуваний результат:
     - Статус-код POST = 200; у відповіді code = 200, message = "ok".
     - Обидва GET повертають помилку "User not found" (юзери фактично не створені) – зафіксувати як фактичну поведінку демо-API.

3. POST_CreateUser_EmptyArray_Returns200_NoUsersCreated (Порожній масив користувачів → 200, але жодного користувача не створено)
   Передумови: Тіло запиту = [] (порожній масив).
   Кроки:
     1) Надіслати POST /user/createWithList з порожнім масивом.
   Очікуваний результат:
     - Статус-код POST = 200; code = 200, message = "ok".
     - Нові користувачі не створені (немає username для подальшої перевірки; поведінка нелогічна з точки зору бізнес-логіки, але відповідає демо-API).

4. POST_CreateUser_MissingOptionalFields_EmailAndPhone_Ok (Відсутні необов’язкові поля email і phone → 200, користувач створений)
   Передумови: У тілі користувача присутні обов’язкові поля (наприклад, id, username, firstName, lastName, password, userStatus), поля email і phone відсутні.
   Кроки:
     1) Надіслати POST /user/createWithList з масивом з 1 користувача без полів email і phone.
     2) Виконати GET /user/{username}.
   Очікуваний результат:
     - Статус-код POST = 200.
     - У відповіді POST: code = 200, message = "ok".
     - Статус-код GET = 200; користувач існує, поля email/phone можуть бути відсутні.

5. POST_CreateUser_MissingUsername_ShouldFail_BySpec_ButPetstoreMayReturn200 (Відсутній username → за специфікацією має бути помилка, але Petstore повертає 200)
   Передумови: У тілі користувача відсутній username, інші поля (id, firstName, lastName, email, password, phone, userStatus) заповнені коректно.
   Кроки:
     1) Надіслати POST /user/createWithList з об’єктом без поля username.
     2) Якщо можливо, спробувати виконати GET /user/{username}, якщо очікуваний username відомий (або пропустити цей крок).
   Очікуваний результат:
     - Очікуваний результат для коректного API: статус-код POST = 4xx, помилка валідації.
     - Фактичний результат демо-Petstore: статус-код POST = 200; користувач або не створений, або створений із некоректними даними – зафіксувати фактичну поведінку.

6. POST_CreateUser_InvalidEmailFormat_StillReturns200 (Некоректний формат email → 200, email зберігається як є)
   Передумови: У полі email значення "not-an-email" (відсутній @, домен тощо).
   Кроки:
     1) Надіслати POST /user/createWithList з масивом з 1 користувача, де email = "not-an-email".
     2) Виконати GET /user/{username}.
   Очікуваний результат:
     - Статус-код POST = 200; code = 200, message = "ok".
     - Статус-код GET = 200; поле email у відповіді дорівнює "not-an-email" (валідація формату email не виконується).

7. POST_CreateUser_StringId_InsteadOfInteger (Рядок замість integer у полі id)
   Передумови: У полі id вказано значення "abc123" (тип string замість integer).
   Кроки:
     1) Надіслати POST /user/createWithList з масивом з 1 користувача, де id = "abc123".
   Очікуваний результат:
     - Статус-код POST = 500.
     - "message": "something bad happened"

8. POST_CreateUser_NegativeId_StillReturns200 (Негативний id → 200, некоректне значення приймається)
   Передумови: id = -1, інші поля валідні.
   Кроки:
     1) Надіслати POST /user/createWithList з id = -1.
     2) Виконати GET /user/{username}.
   Очікуваний результат:
     - Статус-код POST = 200 (некоректна реалізація)

9. POST_CreateUser_MaxInt64Id_HandledCorrectly (Граничне значення id типу int64 → 200 і користувач створений)
   Передумови: id = 9223372036854775807 (максимальне значення int64).
   Кроки:
     1) Надіслати POST /user/createWithList з масивом з 1 користувача з таким id.
     2) Виконати GET /user/{username}.
   Очікуваний результат:
     - Статус-код POST = 200.
     - Статус-код GET = 200; id у відповіді зовсім інший.

10. POST_CreateUser_InvalidUserStatusType_StringInsteadOfInt (Рядок замість integer у полі userStatus)
    Передумови: userStatus = "active" (string).
    Кроки:
      1) Надіслати POST /user/createWithList з масивом з 1 користувача, де userStatus = "active".
      2) Виконати GET /user/{username}.
    Очікуваний результат:
      - Статус-код POST = 500.
      - "message": "something bad happened"

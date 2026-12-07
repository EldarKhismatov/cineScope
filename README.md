# CineScope — автотесты онлайн-кинотеатра

UI- и API-автотесты учебного онлайн-кинотеатра: регистрация и авторизация,
каталог фильмов с фильтрацией, карточка фильма, отзывы, покупка билета.

## Покрытие

| Слой | Набор тестов | Где лежит |
| --- | --- | --- |
| API | авторизация, фильмы, оплата | `src/test/java/API/auth`, `API/movies`, `API/payment` |
| UI | авторизация, каталог, создание фильма, отзывы, оплата | `src/test/java/UI/tests` |

UI-тесты построены на Page Object: страницы — в `UI/pages`, переиспользуемые
блоки (карточка фильма, фильтры, форма добавления, отзыв) — в `UI/pages/components`.
Тестовые данные собираются фабриками `FilmDataFactory` и `TestDataGenerator`,
DTO описаны в `API/dto` и `UI/dto`.

## Стек

- Java 11, Gradle
- UI: Selenide 6.19, Selenium 4.11, WebDriverManager
- API: REST Assured 5.3, Jackson
- Тест-раннер: JUnit 5
- Отчётность: Allure
- AssertJ, Hamcrest, Lombok

## Запуск

```bash
./gradlew clean test
./gradlew allureServe
```

Тесты по умолчанию идут в headless-режиме. Адреса стендов задаются в
`src/test/resources/config.properties` — отдельно для авторизации, фильмов и оплаты.

```bash
./gradlew test -Dselenide.headless=false   # в открытом браузере
```

## Структура

```
src/test/java
├── API/   BaseTest, DTO и тесты API
└── UI/
    ├── pages/             страницы
    ├── pages/components/  блоки страниц
    ├── tests/             тесты
    └── utils/             BaseTest, AuthHelper, фабрики данных
```

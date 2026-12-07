# Trade Market — курсовая работа по базам данных (ASP.NET Core Web API + EF Core)

> **Курсовая работа по базам данных, Национальный авиационный университет (НАУ), ноябрь 2022.**
> Выполнена во время учёбы на специальности 121 «Инженерия программного обеспечения». Это мой первый полноценный backend на .NET с реляционной базой данных, слоистой архитектурой и тестами на всех уровнях. Репозиторий оставлен как часть истории обучения.

## О проекте

Серверная часть электронной системы для сети супермаркетов. Покупатели делают покупки анонимно или под своим аккаунтом, на каждую покупку создаётся чек со списком товаров. Система ведёт товары и категории, покупателей, чеки и считает статистику продаж.

Проект сделан по заданию «Trade Market» (его полный текст — ниже, в разделе «Исходное задание»): трёхслойное приложение, где слой данных (DAL) и слой бизнес-логики (BLL) объединены веб-API (PL) с документацией через Swagger. Сверх задания я добавил сущность и API администраторов.

## Модель данных

| Таблица | Поля и связи |
|---|---|
| `Person` | имя, фамилия, дата рождения |
| `Customer` | ссылка на `Person`, персональная скидка, список чеков |
| `ProductCategory` | название категории, товары |
| `Product` | название, цена, категория |
| `Receipt` | покупатель, дата операции, признак «оплачен» (`IsCheckedOut`) |
| `ReceiptDetail` | чек, товар, цена, цена со скидкой, количество |
| `Administrator` | логин, пароль, уровень доступа |

База — Microsoft SQL Server, схема создаётся миграциями Entity Framework Core (инструкция — в `Data/Migrations_Overview.md`). Схемы сущностей и бизнес-моделей лежат картинками в `Data/DataEntities_Scheme.jpeg` и `Business/BusinessModels_Scheme.jpeg`.

## Возможности API

- **Товары и категории:** полный CRUD, фильтр по категории и диапазону цен.
- **Покупатели:** CRUD и поиск всех покупателей, купивших заданный товар.
- **Чеки:** CRUD, детали чека, сумма чека с учётом скидки покупателя, чеки за период, добавление и удаление товара из чека, оплата (checkout).
- **Статистика:**
  - самые популярные товары;
  - любимые товары конкретного покупателя;
  - самые активные покупатели за период (по сумме покупок);
  - доход по категории за период.
- **Администраторы:** CRUD (дополнительно к заданию).
- **Swagger UI** для просмотра и проверки всех методов.

## Архитектура

```
WebApi (контроллеры, DI, Swagger)
   ↓
Business (сервисы, бизнес-модели, AutoMapper, валидация)
   ↓
Data (DbContext, репозитории, Unit of Work, сущности)
   ↓
SQL Server
```

- **Data:** `TradeMarketDbContext`, обобщённый `IRepository<T>` и отдельные репозитории для каждой сущности, паттерн **Unit of Work** для транзакционного сохранения.
- **Business:** сервисы `ProductService`, `CustomerService`, `ReceiptService`, `StatisticService`, `AdministratorService` с общим интерфейсом `ICrud`, маппинг сущностей в модели через **AutoMapper**, LINQ-запросы для статистики.
- **WebApi:** 5 контроллеров, внедрение зависимостей в `Startup.ConfigureServices`, строка подключения `Market` в `appsettings`.

## Тестирование

Проект `TradeMarket.Tests` (NUnit + Moq + FluentAssertions), около 150 тестовых случаев на трёх уровнях:

- **DataTests** — репозитории на базе EF Core InMemory;
- **BusinessTests** — сервисы с замоканным Unit of Work;
- **IntegrationTests** — запросы к API через `WebApplicationFactory` (поднимается всё приложение целиком).

Дополнительно подключён статический анализатор SonarAnalyzer.

## Технологии

- C#, .NET Core 3.1, ASP.NET Core Web API
- Entity Framework Core 5, SQL Server, миграции
- AutoMapper, Swagger (Swashbuckle)
- NUnit, Moq, FluentAssertions, Microsoft.AspNetCore.Mvc.Testing, coverlet
- паттерны Repository, Unit of Work, Dependency Injection

## Запуск

1. Установить .NET Core 3.1 SDK и SQL Server (подойдёт LocalDB).
2. Указать строку подключения `Market` в `WebApi/appsettings.Development.json`.
3. Создать базу миграциями: `dotnet ef database update` (подробности — в `Data/Migrations_Overview.md`).
4. Запустить `WebApi` и открыть `/swagger`.
5. Тесты: `dotnet test`.

## Что я бы сделал сейчас иначе

- перевёл бы проект на актуальную LTS-версию .NET (3.1 больше не поддерживается);
- добавил бы аутентификацию для API и хеширование паролей администраторов;
- добавил бы пагинацию и единый формат ошибок;
- запускал бы тесты на настоящей базе в Docker вместо InMemory-провайдера и подключил бы CI (GitHub Actions).

## Исходное задание

Ниже сохранён оригинальный текст задания курсовой (на английском), по которому делался проект.

## Trade Market - BPL


### Domain description

Supermarkets sell goods of various categories. The customers can shop anonymously or by logging in. When buying, a receipt is created with a list of goods purchased in a particular market.


### Task

Make a Web Application (Presentation Layer, PL) for the electronic system **"Trade Market"** with a Three-Layer Architecture as an asp.net application named WebAPI with functionality according route list bellow. Data Access Layer (DAL) is used from the Trade Market task – DAL, Business Logic Layer (BLL) is used from the Trade Market task – BLL.
The structure of the PL project in the final form:

- The folder **Controllers** contains Web API classes of controllers. Implement controller methods **ProductsController**. Develop and implement classes of controllers **Customers**, **Receipt**, **Statistic** according to the list of routes.
- The project root folder contains file **appsettings.Development.json**.  Make a connection string named **“Market”**.
- The project root folder contains **Startup.cs** file. For the level DAL and BLL make DI at the **ConfigureServices** method in **Startup** class. Configure the connection string named **“Market”**. Configure automapper.
- Use **Swagger** to self-document the Web Api.


Route List:
```
GET/api/products – all products
GET/api/products/{id} – a selected products
GET/api/products?categoryId=1&minPrice=20&maxPrice=50 – search for products by filter, ffor example, goods of category with Id = 1 and price less then maxPrice=50 and more then minPrice = 20
POST/api/products – add a product
PUT/api/products/{id} – change a product
DELETE/api/products/{id} – delete a product
GET/api/products/categories - get all categories
POST/api/products/categories - add a category 
PUT/api/products/categories{id} - update a category
DELETE/api/products/categories/{id} - delete a category

GET/api/customers – all customers
GET/api/customers/products/{id} - all customers who bought specified product
GET/api/customers/{id} – a selected customer
POST/api/customers – add a customer
PUT/api/customers/{id} – change a customer
DELETE/api/customers/{id} – delete a customer

GET/api/receipts – all receipts
GET/api/receipts/{id} – a selected receipt
GET/api/receipts/{id}/details - all details 
GET/api/receipts/{id}/sum – a selected receipt sum
GET/api/receipts/period?startDate=2021-12-1&endDate=2020-12-31 – all receipts by period, for example, from 2021-12-1 to 2020-12-31
POST/api/receipts – add a receipt
PUT/api/receipts/{id} – change a receipt
PUT/api/receipts/{id}/products/add/{productId}/{quantity} – add a product to a receipt
PUT/api/receipts/{id}/products/remove/{productId}/{quantity} – remove a product from a receipt
PUT/api/receipts/{id}/checkout – change a receipt check out value to true
DELETE/api/receipts/{id} – delete a receipt

GET/api/statistic/popularProducts?productCount=2 - Gets most popular products
GET/api/statisic/customer/{id}/{productCount} - Gets the concrete number of most favourite products of customer
GET/api/statistic/activity/{customerCount}?startDate= 2020-7-21&endDate= 2020-7-22 – Gets the most active customers in a period of time, for example, from 2020-7-21 to 2020-7-22
GET/api/statistic/income/{categoryId}?startDate= 2020-7-21&endDate= 2020-7-22 – Gets the income of category in a period of time, for example, from 2020-7-21 to 2020-7-22

```

---

Автор: Станислав Кирей. Сейчас занимаюсь backend- и fullstack-разработкой (Python, FastAPI, TypeScript, React, PostgreSQL, Docker).

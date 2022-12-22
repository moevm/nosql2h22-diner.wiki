## Описание назначений коллекций, типов данных и сущностей
 
![nosql-schema](https://raw.githubusercontent.com/moevm/nosql2h22-diner/dev/images/nosql-schema.jpg)
#### Содержание полей и расчет объема
### Коллекция "Users"
#### Назначение 
Хранит данные о пользователях 
```
User: {                      // Общий размер - 119 байт
    _id: ObjectId,           // ID - 12 байт
    CreatedAt: Date,         // Дата создания объекта - 8 байт
    UpdatedAt: Date,         // Дата обновления объекта - 8 байт
    FullName: String,        // ФИО пользователя (60 символов) - 60 байт 
    Login: String,           // Логин пользователя (11) - 11 байт
    Role: Enum,              // Роль пользователя - 4 байта 
    Status: Enum,            // Статус пользователя - 4 байта
    ShiftId: ObjectId        // ID смены пользователя - 12 байт
}
```
Тогда, чистый объем равен $N_{user} = 107$

### Коллекция "AuthInfos"
#### Назначение 
Хранит хеши паролей пользователей  

#### Содержание полей и расчет объема
```
AuthInfo: {                 // Общий размер - 64 байта
    _id: ObjectId,          // ID - 12 байт 
    CreatedAt: Date,        // Дата создания объекта - 8 байт
    UpdatedAt: Date,        // Дата обновления объекта - 8 байт
    PasswordHash: String,   // Хэш пароля - 44 байт
    UserId: ObjectId        // ID - 12 байт
}
```

Тогда, чистый объем равен $N_{authInfo} = 52$

### Коллекция "Shifts"
#### Назначение 
Хранит данные о рабочих сменах пользователей  

#### Содержание полей и расчет объема
```
Shift: {                      // Общий размер - 724 байт
    _id: ObjectId,            // ID - 12 байт
    CreatedAt: Date,          // Дата создания объекта - 8 байт
    UpdatedAt: Date,          // Дата обновление объекта - 8 байт
    UserId: ObjectId,         // ID пользователя - 12 байт
    TargetWeekId: ObjectId,   // ID текущей недели - 12 байт
    Weeks: Array<ObjectId>    // список ID прошедших недель - 672 байт (12 байт * 56 недель)
}
```

Тогда, чистый объем равен $N_{shift} = 712$

### Коллекция "Weeks"
#### Назначение 
Хранит данные о расписание рабочего времени пользователей на недели  
#### Содержание полей и расчет объема
```
Week: {                   // Общий размер - 68 байт
    _id: ObjectId,        // ID - 12 байт
    CreatedAt: Date,      // Дата создания объекта - 8 байт
    UpdatedAt: Date,      // Дата обновления объекта - 8 байт 
    Monday: Number,       // 32 битное число - 4 байта
    Tuesday: Number,      // 32 битное число - 4 байта
    Wednesday: Number,    // 32 битное число - 4 байта
    Thursday: Number,     // 32 битное число - 4 байта
    Friday: Number,       // 32 битное число - 4 байта
    Saturday: number,     // 32 битное число - 4 байта
    Sunday: Number,       // 32 битное число - 4 байта
    ShiftId: ObjectId     // ID - 12 байт
}
```

Тогда, чистый объем равен $N_{week} = 56$

### Коллекция "Dishes"
#### Назначение 
Хранит данные о блюдах
#### Содержание полей и расчет объема
```
Dish: {                   // Общий размер - 3273 байт
    _id: ObjectId,        // ID - 12 байт
    CreatedAt: Date,      // Дата создания объекта - 8 байт
    UpdatedAt: Date,      // Дата обновления объекта - 8 байт
    Name: String,         // Название блюда (32 символа) - 32 байт
    Description: String,  // Описание (255 символов) - 255 байт
    Price: Number,        // Цена - 4 байта
    DishType: Enum,       // Тип блюда - 4 байта
    Comments: [{          // Общий объем - 295 байт (для 10 комментариев 2950)
        _id: ObjectId,         // ID - 12 байт
        CreatedAt: Date,       // Дата создания объекта - 8 байт
        UpdatedAt: Date,       // Дата обновления объекта - 8 байт
        Content: String,       // Текст комментария (255 символов) - 255 байт
        UserId: ObjectId,      // ID пользователя - 12 байт
    }]
}
```

Тогда, чистый объем равен $N_{dish} = 3141$

### Коллекция "Resources"
#### Назначение 
Хранит данные об ингредиентах 
#### Содержание полей и расчет объема
```
Resource: {              // Общий размер - 3018 байт
    _id: ObjectId,       // ID - 12 байт
    CreatedAt: Date,     // Дата создания объекта - 8 байт
    UpdatedAt: Date,     // Дата обновления объекта - 8 байт
    Name: String,        // Максимальная длина названия - 32 байта
    Amount: Number,      // 32 битовое число - 4 байта
    Unit: Enum,          // 32 битовое число - 4 байта
    Comments: [{         // Общий объем - 295 байт (для 10 комментариев 2950)
        _id: ObjectId,         // ID - 12 байт
        CreatedAt: Date,       // Дата создания объекта - 8 байт
        UpdatedAt: Date,       // Дата обновления объекта - 8 байт
        Content: String,       // Текст комментария (255 символов) - 255 байт
        UserId: ObjectId,      // ID пользователя - 12 байт
    }]
}
```

Тогда, чистый объем равен $N_{resource} = 2886$

### Коллекция "DishResources"
#### Назначение 
Хранит данные о связи между блюдами и необходимыми для них ингредиентами 
#### Содержание полей и расчет объема
```
DishResource: {            // Общий размер - 56 байт
    _id: ObjectId,         // ID - 12 байт
    CreatedAt: Date,       // Дата создания объекта - 8 байт
    UpdatedAt: Date,       // Дата обновления объекта - 8 байт
    Required: Number,      // Требуемое количество ингредиентов - 4 байта
    DishId: ObjectId,      // ID блюда - 12 байт
    ResourceId: ObjectId   // ID ингредиента - 12 байт
}
```

Тогда, чистый объем равен $N_{dishResource} = 44$

### Коллекция "Payments"
#### Назначение 
Хранит данные об оплатах
#### Содержание полей и расчет объема
```
Payment: {                 // Общий размер - 311
    _id: ObjectId,         // ID объекта - 12 байт
    CreatedAt: Date,       // Дата создания объекта - 8 байт
    UpdatedAt: Date,       // Дата обновления объекта - 8 байт
    Status: Enum,          // 32 битовое число - 4 байта
    Type: Enum,            // 32 битовое число - 4 байта
    Price: Number,         // 32 битовое число - 4 байта
    Description: String,   // Строка - 255 байт (максимальная длина описания - 255 символов)
    Number: Number,        // 32 битовое число - 4 байта
    UserId: ObjectId       // ID пользователя - 12 байт
}
```

Тогда, чистый объем равен $N_{payment} = 299$

## Оценка удельного объема

Пусть количество блюд -- N, тогда количество ресурсов N * 10 (10 - максимально количество связей dishResource для одного блюда);
Количество пользователей -- 10 (т.к. максимальное количество персонала для кафе -- 10 человек);
Количество смен -- 10 * 56 = 560, что равно количеству недель,
Количество документов информации о входе равно количеству пользователей -- 10.
Пусть в системе совершенно 20 операций, тогда удельный объем равен = N * 20 + 437650
 
## Расчет избыточности
Введем 7 переменных $N_{amountOfUsers}, N_{amountOfDishes}, N_{amountOfResources}, N_{amountOfPayments}, N_{resourcesNeedForDish}, N_{amountOfWeeks}, N_{amountOfComments}$, через которые можно выразить формулы расчета чистого и фактического объемов.  

Пусть в системе будет  $N_{amountOfUsers} = 10$ пользователей, для каждого из них расписано $N_{amountOfWeeks} = 56$ недель расписания. В меню представлено $N_{amountOfDishes} = 5$ блюд и $N_{amountOfResources} = 10$ ингредиентов. Каждое блюдо состоит из $N_{resourcesNeedForDish} = 5$ ингредиентов. Для каждого блюда и ингредиента по $N_{amountOfComments} = 10$ комментариев. Также совершено $N_{amountOfPayments} = 20$ операций оплаты. Тогда чистый и фактический объемы равны: 

Общий чистый объем для заданных значений переменных $V_{clear} = N_{amountOfUsers} * (N_{user} + N_{authInfo} + N_{shift} + N_{amountOfWeeks} * N_{week}) + N_{amountOfDishes} * N_{dish} + N_{amountOfResources} * N_{resource} + N_{amountOfDishes} * N_{resourcesNeedForDish} * N_{dishResource} + N_{amountOfPayments} * N_{payment} = 91725$ байт

Общий фактический объем для заданных значений переменных $N_{real} = N_{amountOfUsers}*(N_{user} + N_{authInfo} + N_{shift} + N_{amountOfWeeks}*N_{week}) + N_{amountOfDishes}*N_{dish} + N_{amountOfResources}*N_{resource} + N_{amountOfDishes}*N_{resourcesNeedForDish}*N_{dishResource} + N_{amountOfPayments}*N_{payment} = 101315$ байт

Отношение чистого и фактического объема $\frac{V_{real}}{V_{clear}} = 1,1$ байт

## Направление роста модели при увеличении количества объектов каждой сущности
Исходя из формул можно видеть, что, при увеличение любой из переменных, объем растет линейно.   

## Примеры запросов

Авторизация:
Количество запросов - 2;
Количество коллекций - 2;
``` js
const { login, password } = body;
const coolHashOfBorisesPassword = hashWithSalt(password, someSaltFromConfig);
const user = db.Users.find({ Login: login });

const isAuthenticated = !!(db.AuthInfo.find({
        PasswordHash: coolHashOfBorisesPassword,
        UserId: user.Id,
      }))
```

Поиск по имени или логину с неполным совпадением пользователя:
Количество запросов - 1;
Количество коллекций - 1;
```js
const users = db.Users.find( { '$or': [ { FullName: /Bori/i }, { Login: /Bori/i } ] } )
```

Поиск недель работников, которые работают в неделю с 27 ноября с 14:00 до 17:00 в любой день:
Количество запросов - 1;
Количество коллекций - 1;
```js
const weeks = db.Weeks.find( command: {
      find: 'Weeks',
      filter: {
        '$or': [
          { Monday: { '$bitsAnySet': Long("130048") } },
          { Tuesday: { '$bitsAnySet': Long("130048") } },
          { Wednesday: { '$bitsAnySet': Long("130048") } },
          { Thursday: { '$bitsAnySet': Long("130048") } },
          { Friday: { '$bitsAnySet': Long("130048") } },
          { Saturday: { '$bitsAnySet': Long("130048") } },
          { Sunday: { '$bitsAnySet': Long("130048") } }
        ],
        CreatedAt: ISODate("2022-11-27T00:00:00.000Z"),
      },
      '$db': 'DinerDB',
      lsid: { id: new UUID("c9db7da0-705a-47c8-b9ed-d41d43dfb732") }
    })
```

Поиск по названию блюда и его типу:
Количество запросов - 1;
Количество коллекций - 1;
```js
const dish = db.Dishes.find( { Name: /Onion/i, DishType: 0 } )
```

Поиск выплаты по параметрам:
Количество запросов - 1;
Количество коллекций - 1;
```js
const payments = db.Payments.find({ Number: 2, Price: { '$gte': 50, '$lte': 378 } })
```

Запрос на обновление ресурса:
Количество запросов - 1;
Количество коллекций - 1;
```js
db.Resources.update({ _id: ObjectId("6378db7b081e47d1c8a01238") }, {
        _id: ObjectId("6378db7b081e47d1c8a01238"),
        CreatedAt: ISODate("2022-11-19T13:34:51.835Z"),
        UpdatedAt: ISODate("2022-11-27T18:44:36.529Z"),
        Name: 'Onions',
        Amount: 10,
        Unit: 0,
        Comments: null
      } )
```
Обновление недели и смены:
Количество запросов - 2;
Количество коллекций - 2;
```js
db.Weeks.update({ _id: ObjectId("637985ef6808797f53c33ed5") }, {
        _id: ObjectId("637985ef6808797f53c33ed5"),
        CreatedAt: ISODate("2022-11-27T00:00:00.000Z"),
        UpdatedAt: ISODate("2022-11-27T18:46:26.485Z"),
        Monday: 262016,
        Tuesday: 2097136,
        Wednesday: 0,
        Thursday: 134217696,
        Friday: 0,
        Saturday: 0,
        Sunday: 2097120,
        ShiftId: ObjectId("6376c8038d02665f55516e3e")
      },
      multi: false,
      upsert: false
    });
db.Shifts.update({ _id: ObjectId("6376c8038d02665f55516e3e") }, {
        _id: ObjectId("6376c8038d02665f55516e3e"),
        CreatedAt: ISODate("2022-11-17T23:47:15.507Z"),
        UpdatedAt: ISODate("2022-11-27T18:46:26.490Z"),
        UserId: ObjectId("6376c8038d02665f55516e3b"),
        TargetWeekId: ObjectId("63795aa73b6dbf0f222c5991"),
        Weeks: [ '637985ef6808797f53c33ed5' ]
      })
```

## Реляционная модель данных
![sql-schema](https://raw.githubusercontent.com/moevm/nosql2h22-diner/dev/images/sql.jpg)

### Фактический объем таблиц
При условии:
Пусть в системе будет  $N_{amountOfUsers} = 10$ пользователей, для каждого из них расписано $N_{amountOfWeeks} = 56$ недель расписания. В меню представлено $N_{amountOfDishes} = 5$ блюд и $N_{amountOfResources} = 10$ ингредиентов. Каждое блюдо состоит из $N_{resourcesNeedForDish} = 5$ ингредиентов. Для каждого блюда и ингредиента по $N_{amountOfComments} = 10$ комментариев. Также совершено $N_{amountOfPayments} = 20$ операций оплаты. 

Фактический объемы равны: 
* Таблица Users - 1190 байт
* Таблица AuthInfos - 640 байта
* Таблица Shifts - 7240 байта
* Таблица Weeks - 38080 байт
* Таблица Dishes - 2215 байта
* Таблица Resources - 1880 байт
* Таблица DishResources - 1400 байт
* Таблица Comments - 3070 байт
* Таблица Paymants - 6220 байт

Общий фактический объем $N_{real} = 59720$ байт

Из расчетов объемов видно, что реляционная реализация базы данных эффективнее, чем нереляционная в 1,7 раза

## Примеры запросов
```sql

--- Авторизация запроса
select "u".id, "au".id, login, password_hash
from users as "u"
join auth_infos "au" on "au".id = "u".id
where "u".login = 'some_login' AND "au".password_hash = 'given_hash'
limit 1;

--- Поиск пользователя по заданному логину или паролю
select *
from users as "u"
where lower("u".full_name) like lower('%Bori%') or lower("u".login) like lower('%Bori%');

--- Поиск недель работников, которые работают в неделю с 27 ноября с 14:00 до 17:00 в любой день
with q (q_id) as (select "u".id
from weeks as "w"
left join user "u" on "u".ShiftId = "w".ShiftId
where
    w.sunday & 130048 = 1 OR
    w.monday & 130048 = 1 OR
    w.tuesday & 130048 = 1 OR
    w.wednesday & 130048 = 1 OR
    w.thursday & 130048 = 1 OR
    w.friday & 130048 = 1 OR
    w.saturday & 130048 = 1
    AND w.created_at = "2022-11-27T00:00:00.000Z")
select *
from user
where u.id in (select q_id from q);

--- Поиск блюда из категории с подходящим названием
select *
from dishes as "d"
where lower("d".name) like lower('%Onion%') AND "d".dish_type = 2;

--- Поиск выплаты по параметрам:
select * from payment as "p" where "p".Number = 2 and "p".Price >= 50 AND "p".Price <= 378;

--- Обновление ингредиента
update resources
set created_at = '2022-11-19T13:34:51.835Z',
    updated_at = '2022-11-27T18:44:36.529Z',
    name = 'new name',
    amount = 1000,
    unit = 0,
    comment = null
where id = '6378db7b081e47d1c8a01238'

--- Обновление расписания
update weeks
SET created_at = '2022-11-19T13:34:51.835Z',
    updated_at = '2022-11-27T18:44:36.529Z',
    monday = 262016,
    tuesday = 2097136,
    wednesday = 0,
    thursday = 134217696,
    friday: 0,
    saturday: 0,
    sunday: 2097120,
    shift_id = '6376c8038d02665f55516e3e'
where id = '637985ef6808797f53c33ed5'
update shifts
SET created_at = '2022-11-19T13:34:51.835Z',
    updated_at = '2022-11-27T18:44:36.529Z',
    user_id = '6376c8038d02665f55516e3b',
    target_week_id = '637985ef6808797f53c33ed5',
    weeks = ['637985ef6808797f53c33ed5']
where id = '6378db7b081e47d1c8a01238'
```

## Примеры данных
```js
// user
{
    _id: ObjectId("637f8ed55f60ba6cc9f1d8f5"),
    CreatedAt: ISODate("0001-01-01T00:00:00.000Z"),
    UpdatedAt: ISODate("2022-11-24T15:34:03.097Z"),
    FullName: 'Mark Zaslavskiy',
    Login: 'm.zaslavskiy',
    Role: 0,
    Status: 0,
    ShiftId: ObjectId("637f8ed55f60ba6cc9f1d8f8")
}
// week
{
    _id: ObjectId("63795e063b6dbf0f222c599d"),
    CreatedAt: ISODate("2022-11-27T00:00:00.000Z"),
    UpdatedAt: ISODate("2022-11-19T22:53:11.543Z"),
    Monday: 1044480,
    Tuesday: 122880,
    Wednesday: 1046528,
    Thursday: 16580352,
    Friday: 0,
    Saturday: 0,
    Sunday: 16711168,
    ShiftId: ObjectId("637791d8b05a5924a27b0037")
}
// shift
{
    _id: ObjectId("637f8ed55f60ba6cc9f1d8f8"),
    CreatedAt: ISODate("2022-11-24T15:33:41.657Z"),
    UpdatedAt: ISODate("2022-11-24T15:33:41.657Z"),
    UserId: ObjectId("637f8ed55f60ba6cc9f1d8f5"),
    TargetWeekId: ObjectId("637f8ed55f60ba6cc9f1d8f7"),
    Weeks: [ '637f8ed55f60ba6cc9f1d8f7' ]
}
// resource
{
    _id: ObjectId("637bf465522cf26e1d7ec064"),
    CreatedAt: ISODate("2022-11-21T21:57:57.828Z"),
    UpdatedAt: ISODate("2022-11-21T21:57:57.828Z"),
    Name: 'Vodka',
    Amount: 1000,
    Unit: 1,
    Comments: null
}
// payment
{
    _id: ObjectId("63792d833626333217d0bc25"),
    CreatedAt: ISODate("2022-11-19T19:24:51.485Z"),
    UpdatedAt: ISODate("2022-11-19T19:24:51.485Z"),
    Status: 2,
    Type: 1,
    Price: 1000,
    Description: 'fine fine fine',
    Number: 5,
    UserId: ObjectId("6376c8148d02665f55516e3f")
}
// dish
{
    _id: ObjectId("637bf416522cf26e1d7ec061"),
    CreatedAt: ISODate("2022-11-21T21:56:38.174Z"),
    UpdatedAt: ISODate("2022-11-21T22:25:41.454Z"),
    Name: 'Wine',
    Description: 'White wine',
    Price: 2,
    DishType: 2,
    Comments: null
}
// dishResource
{
    _id: ObjectId("637bfae520782386813d4ae1"),
    CreatedAt: ISODate("2022-11-21T22:25:41.391Z"),
    UpdatedAt: ISODate("2022-11-21T22:25:41.391Z"),
    Required: 1,
    DishId: ObjectId("637bf416522cf26e1d7ec061"),
    ResourceId: ObjectId("6379755c643984c667bc8f04")
}
// authInfo
{
    _id: ObjectId("637f8ed55f60ba6cc9f1d8f6"),
    CreatedAt: ISODate("2022-11-24T15:33:41.652Z"),
    UpdatedAt: ISODate("2022-11-24T15:33:41.652Z"),
    PasswordHash: ’someHash’,
    UserId: ObjectId("637f8ed55f60ba6cc9f1d8f5")
}
```


## Сравнение моделей 

Размеры SQL и NoSQL моделей зависят де факто одинаково. И там, и там объем базы данных линейно зависит от количества сущностей.
Реляционная БД занимает меньше места и медленнее растёт с увеличением числа классов.
У реляционной базы данных избыточность выше.
В среднем, реляционная и нереляционная базы данных задействуют одинаковое количество коллекция, для выполнения запросов.

В среднем, по количеству запросов, реляционная и нереляционные модели данных дают +/- одинаковые результаты, однако реляционная база данных представляет возможность реализовывать ту часть логики запросов своим инструментарием, в то время как для нереляционной модели эту часть приходиться реализовывать на стороне сервера (яркий пример - запросы для авторизации пользователя).

Сделать вывод о том, какая модель хранения данных будет однозначно лучше - тяжело. По полученным результатам можно немного прослеживается, что документо-ориентированные базы данных занимают больше места, но в них быстрее работает поиск, что является обычным поведением.
Исходя из рабочего опыта авторов, можно предположить, что для хранения данных этой предметной области лучше подойдет реляционная модель хранения, т.к. она предлагает более универсальный подход, более чистую архитектуру и хранение по нереляционной модели не даст каких-то явных преимуществ.

## Описание назначений коллекций, типов данных и сущностей
### Коллекция "Users"
#### Назначение 
Хранит данные о пользователях  

#### Содержание полей
```
{
  "_id": {
    "$oid": "6376c8038d02665f55516e3b"
  },
  "CreatedAt": {
    "$date": {
      "$numberLong": "-62135596800000"
    }
  },
  "UpdatedAt": {
    "$date": {
      "$numberLong": "1669072224777"
    }
  },
  "FullName": "Michael Sereniti", //string
  "Login": "m.sereniti", //string
  "Role": 0, //number
  "Status": 2, // number
  "ShiftId": {
    "$oid": "6376c8038d02665f55516e3e"
  }
}
```
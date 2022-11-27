## Описание назначений коллекций, типов данных и сущностей
### Коллекция "Users"
#### Назначение 
Хранит данные о пользователях  

#### Пример документа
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

### Коллекция "AuthInfos"
#### Назначение 
Хранит хеши паролей пользователей  

#### Содержание полей
```
AuthInfo: {                 // Общий размер - 64 байта
    _id: ObjectId,          // ID - 12 байт 
    CreatedAt: Date,        // Дата создания объекта - 8 байт
    UpdatedAt: Date,        // Дата обновления объекта - 8 байт
    PasswordHash: String,   // Хэш пароля - 44 байт
    UserId: ObjectId        // ID - 12 байт
}
```

### Коллекция "Shifts"
#### Назначение 
Хранит данные о рабочих сменах пользователей  

#### Содержание полей // TODO придумать другое название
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

### Коллекция "Weeks"
#### Назначение 
Хранит данные о расписание рабочего времени пользователей на недели  
#### Содержание полей // TODO придумать другое название
```
Week: {                   //
    _id: ObjectId,        //
    CreatedAt: Date,      //
    UpdatedAt: Date,      // 
    Monday: Number,       //
    Tuesday: Number,      //
    Wednesday: Number,    //
    Thursday: Number,     //
    Friday: Number,       //
    Saturday: number,     //
    Sunday: Number,       //
    ShiftId: ObjectId     //
}
```

### Коллекция "Comments"
#### Назначение 
Хранит данные о комментариях  
#### Содержание полей // TODO придумать другое название
```
Comment: {                 //
    _id: ObjectId,         //
    CreatedAt: Date,       //
    UpdatedAt: Date,       //
    Content: String,       //
    UserId: ObjectId,      //
    DishId: ObjectId,      //
    ResourceId: ObjectId   //
}
```

### Коллекция "Dishes"
#### Назначение 
Хранит данные о блюдах
#### Содержание полей // TODO придумать другое название
```
Dish: {                   //
    _id: ObjectId,        //
    CreatedAt: Date,      //
    UpdatedAt: Date,      //
    Name: String,         //
    Description: String,  //
    Price: Number,        //
    DishType: Enum,       //
    Comments: ObjectId    //
}
```

### Коллекция "Resources"
#### Назначение 
Хранит данные об ингредиентах 
#### Содержание полей // TODO придумать другое название
```
Resource: {              //
    _id: ObjectId,       //
    CreatedAt: Date,     //
    UpdatedAt: Date,     //
    Name: String,        //
    Amount: Number,      //
    Unit: Enum,          //
    Comments: ObjectId   //
}
```

### Коллекция "DishResources"
#### Назначение 
Хранит данные о связи между блюдами и необходимыми для них ингредиентами 
#### Содержание полей // TODO придумать другое название
```
DishResource: {            //
    _id: ObjectId,         //
    CreatedAt: Date,       //
    UpdatedAt: Date,       //
    Required: Number,      //
    DishId: ObjectId,      //
    ResourceId: ObjectId   //
}
```

### Коллекция "Payments"
#### Назначение 
Хранит данные об оплатах
#### Содержание полей // TODO придумать другое название
```
Payment: {                 //
    _id: ObjectId,         //
    CreatedAt: Date,       //
    UpdatedAt: Date,       //
    Status: Enum,          //
    Type: Enum,            //
    Price: Number,         //
    Description: String,   //
    Number: Number,        //
    UserId: ObjectId       //
}
```
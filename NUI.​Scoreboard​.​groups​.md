Дефолт конфиг:

```lua
​NUI.​Scoreboard​.​groups​ ​=​ { 
 ​    [​'​superadmin​'​] ​=​ { 
 ​        name ​=​ ​'​Команда проекта​'​, 
 ​        color ​=​ ​Color​(​255​, ​0​, ​0​, ​255​), 
 ​        icon ​=​ ​Material​(​'​icon16/tux.png​'​, ​'​noclamp 1​'​) 
 ​    }, 
 ​    [​'​admin​'​] ​=​ { 
 ​        name ​=​ ​'​Администратор​'​, 
 ​        color ​=​ ​Color​(​53​, ​50​, ​255​), 
 ​        icon ​=​ ​Material​(​'​icon16/user.png​'​, ​'​noclamp 1​'​) 
 ​    }, 
 ​}
```

Рассмотрим добавление своих групп

```lua
['group'] = { -- Название группы в вашем админ-моде
    name = 'Отображемое имя', -- сюда пишем, как хотим отображать группу выше
    color = Color(255, 255, 255), -- Цвет тексла
    icon = Material('icon16/user.png', 'smooth') -- Здесь иконка
}, 
Дефолт конфиг:
```lua
​NUI.​F4​.​DisabledWeapons​ ​=​ { 
 ​   ['​arrest_stick​'​] ​=​ ​true​, 
}
```

Эта настройка отключает отображение некоторых оружий вот тут:
![Оружия](https://github.com/KOTCHURASPAS/nui/blob/master/screenshots/f4/weapons.png)

Добавляются такие оружия очень просто:
```lua
['weapon_class'] = true, -- weapon_class это надо в q меню ПКМ по оружию и Скопировать в буфер обмена, и то, что скопировалось вставить сюда. true ни на что не влияет. 
```
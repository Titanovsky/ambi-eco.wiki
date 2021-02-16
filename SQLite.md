# Библиотека SQLITE

**SQLite — Представляет из себя wrap-функций для использования методов sql. Преимущественно она нужна, чтобы сохранить стиль AMB.NameLib.Method()**

## AMB.SQL.CreateTable( sName, sVars )
**Создаёт если не создана** таблицу с переменными, всегда возвращает sName (название таблицы).
> local a = AMB.SQL.CreateTable( 'amb_guide_db', 'Name TEXT, SteamID TEXT, Money NUMBER' )

## AMB.SQL.GetTable( sName )
**Возвращает** sName, если таблица с таким именем существует, иначе false.

## AMB.SQL.DropTable( sName )
**Удалит** таблицу, если она существует и **вернёт** true, **иначе** вернёт false.

## AMB.SQL.Str( anyObject, bNoQuotes )
Превращает объект в специальный стринг для безопасной передачи в SQL базу. Возвращает готовую стрингу.

## AMB.SQL.Select( sTable, sKey, sIDKey, anyIDValue )
Возвращает значение из sKey в таблице sTable, ищет по значению anyIDValue ключа sIDKey. Стринговую anyIDValue автоматом делает SQLStr. При отсутствий таблицы возвращает false.
> local money = AMB.SQL.CreateTable( 'amb_guide_db', 'Money', 'SteamID', STEAM_0:1:9999 )

## AMB.SQL.IsSelect( sTable, sKey, sIDKey, anyIDValue )
Возвращает true, если существует значение по ключу sKey в таблице sTable, ищет по значению anyIDValue ключа sIDKey. Стринговую anyIDValue автоматом делает SQLStr. При отсутствий таблицы возвращает false.

## AMB.SQL.SelectAll( sTable )
Возвращает всю информацию в виде Lua таблицы. Если нет таблицы или она есть, но пуста - возвращает false.

## AMB.SQL.Insert( sTable, sKeys, sFormats, ... )
Добавляет столбец в sTable со списком ключей sKeys, их значения из { ... }, которые обозначаются строго по sFormats. Все значения стринги автоматом в SQLStr. Все форматы из [Format()](http://www.cplusplus.com/reference/cstdio/printf/). В случае успеха возвращает true
* __%s - строка__
* __%i - десятичное целочисленное число__
* __%f - число с плавающей запятой__
> AMB.SQL.Insert( 'amb_guide_db', 'Name, SteamID, Money', '%s, %s, %i', ply:Name(), ply:SteamID(), ply:GetMoney() )

## AMB.SQL.AutoInsert( sTable, ... )
__НЕ ДОДЕЛАН!__

## AMB.SQL.Update( sTable, sKey, anyValue, sIDKey, anyIDValue )
Обновляет значение по sKey в таблице sTable на anyValue, ищет anyIDValue по sIDKey. Все значения стринги автоматом в SQLStr. В случае успеха возвращает true
> AMB.SQL.Update( 'amb_guide_db, 'Money', 1337, 'SteamID', ply:SteamID() )

## AMB.SQL.UpdateDouble( sTable, sKey, anyValue, sIDKey, anyIDValue, sIDKey2, anyIDValue2 )
Аналогично как и _AMB.SQL.Update()_, но помимо валидаций первого anyIDValue по sIDKey, требует __И__ вторую валидацию anyIDValue2 по sIDKey2.

## AMB.SQL.UpdateAll( sTable, sKey, anyValue )
Аналогично как и _AMB.SQL.Update()_, но обновляет все столбцы из таблицы.
> AMB.SQL.UpdateAll( 'amb_guide_db, 'Money', 0 ) -- вайп денег у всех игроков

## AMB.SQL.Delete( sTable, sIDKey, anyIDValue )
Удаляет столбец из sTable, ищет anyIDValue по sIDKey. В случае успеха возвращает true
> AMB.SQL.Delete( 'amb_guide_db, 'SteamID', ply:SteamID() ) -- вайп всех данных у игрока

## AMB.SQL.Get( sTable, sKey, sIDKey, anyIDValue, fSuccess, fError )
Выполняет функцию fSuccess, если найдено значение по sKey в таблицы sTable, ищет anyIDValue по sIDKey, в ином случае выполняет fError. Возвращает ту функцию, которую выполнил
> AMB.SQL.Get( 'amb_guide_db', 'SteamID', 'SteamID', ply:SteamID(), function() print(1) end, function print(2) end ) -- sKey и sIDKey, я как правило использую одинаковые
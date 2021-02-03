# Библиотека SQLITE

**SQLite — Представляет из себя wrap-функций для использования методов sql. Преимущественно она нужна, чтобы сохранить стиль AMB.NameLib.Method()**

## AMB.SQL.CreateTable( sName, sVars )
**Создаёт если не создана** таблицу с переменными, всегда возвращает sName (название таблицы).
> local a = AMB.SQL.CreateTable( 'amb_guide_db', 'Name TEXT, SteamID TEXT, Money NUMBER' )

## AMB.SQL.GetTable( sName )
**Возвращает** sName, если таблица с таким именем существует, иначе false.
> AMB.SQL.GetTable( 'TeenageMutantNinjaTourtles' )

> = false

## AMB.SQL.DropTable( sName )
**Удалит** таблицу, если она существует и **вернёт** true, **иначе** вернёт false.

# Библиотека UI класс Chat

**UI.Chat — Класс для отправки/логирования сообщений в чате.**

## AMB.UI.Chat.SendMessage( sSound, ... )
**CLIENT**  Отправляет сообщение { ... } в чат, если указан sSound проигрывает звук, логирует в таблицу.

## AMB.UI.Chat.SendMessage( ePly, sSound, ... )
**SERVER**  Отправляет игроку ePly команду на AMB.UI.Chat.SendMessage( sSound, ... )

## AMB.UI.Chat.SendMessageAll( sSound, ... )
**SERVER**  Отправляет всем игрокам команду на AMB.UI.Chat.SendMessage( sSound, ... )

## AMB.UI.Chat.AddLogMessage( tInfo )
**CLIENT**  Логирует tInfo в таблицу логов чата

## AMB.UI.Chat.GetLogs()
**CLIENT**  Возвращает таблицу логов чата


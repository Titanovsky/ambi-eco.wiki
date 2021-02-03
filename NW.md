# Библиотека NW

**NW — Представляет из себя wrap-функций для использования методов SetNW/GetNW. Преимущественно она нужна, чтобы сохранить стиль AMB.NameLib.Method()**


## AMB.NW.Set( eEntity, sStats, anyValue, sType )
**Изменяет** для Entity определённые Network, реплицирующие с сервера на клиент, данные определённого типа. Возвращает false при ошибке. Типы могут быть:
* String - string - s
* Int    - int - i
* Float  - float - f
* Bool   - bool - b
* Entity - entity - e
* Vector - vector - v
* Angle  - angle - a

## AMB.NW.SetString( eEntity, sStats, sValue )
**Изменяет** для Entity Network String. Возвращает false при ошибке.

## AMB.NW.SetInt( eEntity, sStats, iValue )
**Изменяет** для Entity Network Integer. Возвращает false при ошибке.

## AMB.NW.SetFloat( eEntity, sStats, fValue )
**Изменяет** для Entity Network Float. Возвращает false при ошибке.

## AMB.NW.SetBool( eEntity, sStats, bValue )
**Изменяет** для Entity Network Bool. Возвращает false при ошибке.

## AMB.NW.SetEntity( eEntity, sStats, eValue )
**Изменяет** для Entity Network Entity. Возвращает false при ошибке.

## AMB.NW.SetVector( eEntity, sStats, vValue )
**Изменяет** для Entity Network Vector. Возвращает false при ошибке.

## AMB.NW.SetAngle( eEntity, sStats, aValue )
**Изменяет** для Entity Network Angle. Возвращает false при ошибке.

***
***

## AMB.NW.Add( eEntity, sStats, anyValue, sType )
**Добавляет к значению** для Entity определённые Network, реплицирующие с сервера на клиент, данные определённого типа. Возвращает false при ошибке. Типы могут быть:
* Int    - int - i
* Float  - float - f
* Vector - vector - v
* Angle  - angle - a

## AMB.NW.AddInt( eEntity, sStats, iValue )
**Добавляет к значению** для Entity Network Integer. Возвращает false при ошибке.

## AMB.NW.AddFloat( eEntity, sStats, fValue )
**Добавляет к значению** для Entity Network Float. Возвращает false при ошибке.

## AMB.NW.AddVector( eEntity, sStats, vValue )
**Добавляет к значению** для Entity Network Vector. Возвращает false при ошибке.

## AMB.NW.AddAngle( eEntity, sStats, aValue )
**Добавляет к значению** для Entity Network Angle. Возвращает false при ошибке.

***
***

## AMB.NW.Get( eEntity, sStats, sType )
**Возвращает Network значение** определённого типа. Возвращает false при ошибке. Типы могут быть:
* String - string - s _[ При отсутствий возвращает "" ]_
* Int    - int - i _[ При отсутствий возвращает 0 ]_
* Float  - float - f _[ При отсутствий возвращает 0 ]_
* Bool   - bool - b _[ При отсутствий возвращает false ]_
* Entity - entity - e _[ При отсутствий возвращает nil ]_
* Vector - vector - v _[ При отсутствий возвращает nil ]_
* Angle  - angle - a _[ При отсутствий возвращает nil ]_

## AMB.NW.GetString( eEntity, sStats )
**Возвращает** Entity Network String. Возвращает false при ошибке. При отсутствий возвращает "".

## AMB.NW.GetInt( eEntity, sStats )
**Возвращает** Entity Network Integer. Возвращает false при ошибке. При отсутствий возвращает 0.

## AMB.NW.GetFloat( eEntity, sStats )
**Возвращает** Entity Network Float. Возвращает false при ошибке. При отсутствий возвращает 0.

## AMB.NW.GetBool( eEntity, sStats )
**Возвращает** Entity Network Bool. Возвращает false при ошибке. При отсутствий возвращает false.

## AMB.NW.GetEntity( eEntity, sStats )
**Возвращает** для Entity Network Entity. Возвращает false при ошибке. При отсутствий возвращает nil.

## AMB.NW.GetVector( eEntity, sStats )
**Возвращает** для Entity Network Vector. Возвращает false при ошибке. При отсутствий возвращает nil.

## AMB.NW.GetAngle( eEntity, sStats )
**Возвращает** для Entity Network Angle. Возвращает false при ошибке. При отсутствий возвращает nil.
# Библиотека Entities

**Entities - библиотека, ранее названая Register (reg), контролирующая создание кастомных энтитей, NPC и оружий.**

## AMB.Entities.Register( sClass, sType, tEntity )
**SHARED** Регистрирует Entity/NPC под sType == 'ents' или Оружия с sType == 'weapons'

## AMB.Entities.GetEntities()
**SHARED** Возвращает таблицу кастомных Entity/NPC

## AMB.Entities.GetWeapons()
**SHARED** Возвращает таблицу кастомных Оружий

## AMB.Entities.Initialize( eObj, sModel, sMat, cColor, nUseType, nRenderMode, bDropToFloor )
**SERVER** Инициализирует кастомную Entity/NPC, этот метод нужно вызвать внутри ENT:Initialize(). Возвращает eObj. Аргументы по умолчанию: nil, 'models/props_c17/chair02a.mdl', '', C.ABS_WHITE, SIMPLE_USE, RENDERMODE_NORMAL, nil

## AMB.Entities.Physics( eObj, nMoveType, nPhysicInit, nCollisionGroup, bEnableMotion, bWake, bSleep )
**SERVER** Вызывает необходимые методы для регистраций физики у кастомной Entity/NPC, этот метод нужно вызвать внутри ENT:Initialize() после метода AMB.Entities.Initialize(). При bEnableMotion вызывается метод self:Wake(). Возвращает **GetPhysicsObject()** у eObj. Аргументы по умолчанию: nil, MOVETYPE_VPHYSICS, SOLID_VPHYSICS, COLLISION_GROUP_NONE, nil, nil, nil

## AMB.Entities.Capability( eObj, nCap )
**SERVER** Добавляет способность для NPC. Возвращает eObj

## AMB.Entities.Hull( eObj, nHull)
**SERVER** **todo: desc** Без понятия, как перевести Hull. После установки nHull, нормализует размер. Возвращает eObj. Аргументы по умолчанию: nil, HULL_HUMAN

## AMB.Entities.Draw( eObj, bShadow, nFlag )
**CLIENT** Рисует Entity/NPC, этот метод нужно вызвать внутри ENT:DrawTranslucent() или ENT:Draw(). Возвращает eObj. Аргументы по умолчанию: nil, true, STUDIO_RENDER
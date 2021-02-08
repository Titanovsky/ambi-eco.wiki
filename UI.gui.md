# Библиотека UI класс GUI 

**UI — todo: description**

`local C = AMB.G.C -- это локализация глобальной таблицы с цветами`

`local SND = AMB.G.SND -- это локализация глобальной таблицы со звуками`

`Аргументы по умолчанию идут слева - направо`

[Full Tree](https://github.com/Titanovsky/architecture-of-ambition/tree/master/garrysmod/addons/kernel/lua/libs/ui/gui)

[GUI SDK](https://github.com/Titanovsky/architecture-of-ambition/blob/master/garrysmod/addons/kernel/lua/libs/ui/gui/cl_a_gui_sdk.lua)

[GUI Ambition](https://github.com/Titanovsky/architecture-of-ambition/blob/master/garrysmod/addons/kernel/lua/libs/ui/gui/cl_gui_ambition.lua)

[GUI GreenTest](https://github.com/Titanovsky/architecture-of-ambition/blob/master/garrysmod/addons/kernel/lua/libs/ui/gui/cl_gui_green_test.lua)

## AMB.UI.GUI.DrawFrame( vguiParent, wSize, hSize, xPos, yPos, sTitle, bMakePopup, bDraggable, bShowBtns, fPaint )
Создаёт DFrame, по умолчанию аргументы: nil, 0, 0, 0, 0, '', true, false, false, nil. Возвращает созданный DFrame.

## AMB.UI.GUI.DrawPanel( vguiParent, wSize, hSize, xPos, yPos, fPaint )
Создаёт DPanel, по умолчанию аргументы: nil, 0, 0, 0, 0, nil. Возвращает созданную DPanel.

## AMB.UI.GUI.DrawButton( vguiParent, wSize, hSize, xPos, yPos, sFont, cColorText, sText, fClick, fPaint )
Создаёт DButton, по умолчанию аргументы: nil, 0, 0, 0, 0, 'Default', C.ABS_WHITE, '', nil, nil. Возвращает созданную DButton.

## AMB.UI.GUI.DrawText( vguiParent, xPos, yPos, sFont, cColorText, sText, bSizeToContent )
Создаёт DLabel, по умолчанию аргументы: nil, 0, 0, 0, 0, 'Default', C.ABS_WHITE, '', nil. Возвращает созданный DLabel.

## AMB.UI.GUI.DrawImage( vguiParent, wSize, hSize, xPos, yPos, matImage, cColorImg )
Создаёт DPanel, по умолчанию аргументы: nil, 0, 0, 0, 0, nil, C.ABS_WHITE. Рисует в панельке материал. Возвращает созданную DPanel.

## AMB.UI.GUI.DrawGrid( vguiParent, nWideCols, nRowHeight, xPos, yPos, nCols )
Создаёт DGrid, по умолчанию аргументы: nil, 0, 0, 0, 0. Возвращает созданный DGrid.
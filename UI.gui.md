# Библиотека UI класс GUI 

**UI.gui — Инструменты для создания и манипуляций с графическим интерфейсом, в частности, в созданий панелей из библиотеки Derma**

`local C = AMB.G.C -- это локализация глобальной таблицы с цветами`

`local SND = AMB.G.SND -- это локализация глобальной таблицы со звуками`

`Аргументы по умолчанию идут слева - направо`

[Full Tree](https://github.com/Titanovsky/architecture-of-ambition/tree/master/garrysmod/addons/kernel/lua/libs/ui/gui)

[GUI SDK](https://github.com/Titanovsky/architecture-of-ambition/blob/master/garrysmod/addons/kernel/lua/libs/ui/gui/cl_a_gui_sdk.lua)

[GUI Ambition](https://github.com/Titanovsky/architecture-of-ambition/blob/master/garrysmod/addons/kernel/lua/libs/ui/gui/custom/cl_gui_ambition.lua)

[GUI GreenTest](https://github.com/Titanovsky/architecture-of-ambition/blob/master/garrysmod/addons/kernel/lua/libs/ui/gui/custom/cl_gui_green_test.lua)

## AMB.UI.GUI.Draw( sVGUIType, vguiParent )
Создаёт панель sVGUIType типа. По умолчанию аргументы: 'DFrame', nil. Возвращает созданную панель.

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

## AMB.UI.GUI.DrawScrollPanel( vguiParent, wSize, hSize, xPos, yPos, fPaint )
Создаёт DScrollBar, по умолчанию аргументы: nil, 0, 0, 0, 0, nil. Возвращает созданный DScrollBar.

## AMB.UI.GUI.DrawScrollBar( vguiScrollPanel, fPaint )
Рисует место для полоски, полоску, кнопку ↑ и кнопку ↓ у vguiScrollPanel:GetVBar(). Возвращает vguiScrollPanel:GetVBar()

## AMB.UI.GUI.DrawScrollBarGrip( vguiScrollPanel, fPaint )
Рисует полоску. Возвращает vguiScrollPanel:GetVBar().btnGrip

## AMB.UI.GUI.DrawScrollBarButtonUp( vguiScrollPanel, fPaint )
Рисует кнопку ↑. Возвращает vguiScrollPanel:GetVBar().btnUp

## AMB.UI.GUI.DrawScrollBarButtonDown( vguiScrollPanel, fPaint )
Рисует кнопку ↓. Возвращает vguiScrollPanel:GetVBar().btnDown

## AMB.UI.GUI.DrawHorizontalScrollPanel( vguiParent, wSize, hSize, xPos, yPos, nOverLap, fPaint )
Создаёт DHorizontalScroller, по умолчанию аргументы: nil, 0, 0, 0, 0, 0, nil. Возвращает созданный DHorizontalScroller.

## AMB.UI.GUI.DrawAvatar( vguiParent, wSize, hSize, xPos, yPos, nSize, pModel )
Создаёт AvatarImage, по умолчанию аргументы: nil, 0, 0, 0, 0, 0, LocalPlayer(). Возвращает созданный AvatarImage.

## AMB.UI.GUI.DrawCheckBox( vguiParent, xPos, yPos, sFont, cColorText, sText, bValue, sConVar, bSizeToContent )
Создаёт DCheckBoxLabel, по умолчанию аргументы: nil, 0, 0, 'Default', C.ABS_BLACK, '', false, nil, nil. Возвращает созданный DCheckBoxLabel.

## AMB.UI.GUI.DrawComboBox( vguiParent, wSize, hSize, xPos, yPos, sFont, sValue, fOnSelect )
Создаёт DComboBox, по умолчанию аргументы: nil, 0, 0, 0, 0, 'Default', '', nil. Возвращает созданный DComboBox.

## AMB.UI.GUI.DrawTextEntry( vguiParent, wSize, hSize, xPos, yPos, sFont, cColorText, sValue, cColorTextPlaceholder, sPlaceholder, bMultiline, bOnlyNumber )
Создаёт DTextEntry, по умолчанию аргументы: nil, 0, 0, 0, 0, 'Default', C.ABS_BLACK, '', C.AMB_GRAY, '', false, false. Возвращает созданный DTextEntry.

## AMB.UI.GUI.DrawColorMixer( vguiParent, wSize, hSize, xPos, yPos, cDefaultColor, bSetPalette, bSetWangs, bSetAlphaBar )
Создаёт DColorMixer, по умолчанию аргументы: nil, 0, 0, 0, 0, C.ABS_BLACK, true, true, false. Возвращает созданный DColorMixer.

## AMB.UI.GUI.OnCursorButton( vguiButton, fOnCursorEntered, fOnCursorExited )
Выполняет функцию fOnCursorEntered, когда игрок наводится курсором на vguiButton и выполняет fOnCursorExited, когда отводит. Возвращает vguiButton.
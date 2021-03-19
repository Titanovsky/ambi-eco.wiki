## AMB.UI.GUI.Ambition.DrawFrame( vguiParent, wSize, hSize, xPos, yPos, sTitle, sTooltip, fRemove )
Окна для Главного Меню с возможностью перемещения. Создаёт DPanel, который имеет свойство перемещаться внутри родителя, поэтому **vguiParent НУЖЕН ОБЯЗАТЕЛЬНО!** sTooltip является подсказкой при наведений на соответствующую кнопку. По умолчанию аргументы: nil, 0, 0, 0, 0, '', 'ⓘ', nil

![DrawFrame()](https://i.imgur.com/T0FURg9.png)

## AMB.UI.GUI.Ambition.DrawConfirmPanel( xPos, yPos, sText, sAgree, sDisagree, fAgree, fDisagree)
**Плохо реализован** Окно подтверждения, пока что через кнопки F1-F2. Создаёт DPanel. По умолчанию аргументы: 0, 0, '', 'Yes [F1]', 'No [F2]', nil, nil

![DrawConfirmPanel()](https://i.imgur.com/WmXrqFu.png)
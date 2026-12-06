-- Continuação da aba Visual
toggle(visualPage, "Show coordinates", false, 3, function(v) Config.showCoords = v end)
slider(visualPage, "Background opacity", 0, 100, 100, 4, function(v)
	window.BackgroundTransparency = 1 - (v / 100)
end)

-- Combat
sectionHeader(combatPage, "Preferences", 1)
toggle(combatPage, "Damage indicators", true, 2, function(v) Config.dmgIndicators = v end)
toggle(combatPage, "Auto-lock target", false, 3, function(v) Config.autoLock = v end)
slider(combatPage, "Camera shake", 0, 100, 50, 4, function(v) Config.camShake = v end)

-- About
sectionHeader(aboutPage, "Information", 1)
button(aboutPage, "Reset All Settings", 2, function()
	print("Configurações resetadas!")
end, Theme.danger)

-- ============ DRAG SYSTEM ============
local draggingWindow = false
local dragInput, dragStart, startPos

titleBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingWindow = true
		dragStart = input.Position
		startPos = window.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				draggingWindow = false
			end
		end)
	end
end)

titleBar.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if input == dragInput and draggingWindow then
		local delta = input.Position - dragStart
		local newPos = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		window.Position = newPos
		shadow.Position = UDim2.new(newPos.X.Scale, newPos.X.Offset - 10, newPos.Y.Scale, newPos.Y.Offset - 10)
	end
end)

-- ============ WINDOW CONTROLS ============
local minimized = false

minimizeBtn.MouseButton1Click:Connect(function()
	minimized = not minimized
	sidebar.Visible = not minimized
	content.Visible = not minimized

	local targetH = minimized and 44 or 400
	TweenService:Create(window, TweenSmooth, {Size = UDim2.new(0, 560, 0, targetH)}):Play()
	TweenService:Create(shadow, TweenSmooth, {Size = UDim2.new(0, 580, 0, targetH + 20)}):Play()
end)

closeBtn.MouseButton1Click:Connect(function()
	window.Visible = false
	shadow.Visible = false
end)

-- Tecla RightShift para abrir/fechar o menu
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if not gameProcessed and input.KeyCode == Enum.KeyCode.RightShift then
		local state = not window.Visible
		window.Visible = state
		shadow.Visible = state
	end
end)

-- Inicia na aba General
selectTab("General")

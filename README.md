# white-
local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local WHITE = Color3.fromRGB(255, 255, 255)

local Config = {
	Potato = false,
	WhiteHats = false,
	WhiteItems = false,
	WhiteMap = false,
	Scanning = false
}

local DoneWhite = {}
local DonePotato = {}

local function setPotatoLighting()
	pcall(function()
		Lighting.GlobalShadows = false
		Lighting.FogStart = 100000
		Lighting.FogEnd = 100000
		Lighting.Brightness = 1
		Lighting.EnvironmentDiffuseScale = 0
		Lighting.EnvironmentSpecularScale = 0
		Lighting.Technology = Enum.Technology.Compatibility

		for _, v in ipairs(Lighting:GetChildren()) do
			if v:IsA("PostEffect") or v:IsA("Atmosphere") or v:IsA("Sky") or v:IsA("Clouds") then
				v:Destroy()
			end
		end
	end)

	local terrain = Workspace:FindFirstChildOfClass("Terrain")
	if terrain then
		pcall(function()
			terrain.WaterWaveSize = 0
			terrain.WaterWaveSpeed = 0
			terrain.WaterReflectance = 0
			terrain.WaterTransparency = 0
			terrain.Decoration = false
		end)
	end
end

local function makePotatoObj(obj)
	if not obj or not obj.Parent or DonePotato[obj] then
		return
	end
	DonePotato[obj] = true

	pcall(function()
		if obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Smoke") or obj:IsA("Fire") or obj:IsA("Sparkles") or obj:IsA("Beam") then
			obj.Enabled = false
		elseif obj:IsA("PointLight") or obj:IsA("SpotLight") or obj:IsA("SurfaceLight") then
			obj.Enabled = false
		elseif obj:IsA("BasePart") then
			obj.Material = Enum.Material.SmoothPlastic
			obj.Reflectance = 0
			obj.CastShadow = false
		end
	end)
end

local function makeWhiteObj(obj)
	if not obj or not obj.Parent or DoneWhite[obj] then
		return
	end
	DoneWhite[obj] = true

	pcall(function()
		if obj:IsA("BasePart") then
			obj.Color = WHITE
			obj.Material = Enum.Material.SmoothPlastic
			obj.Reflectance = 0
			obj.CastShadow = false
			if obj:IsA("MeshPart") then
				obj.TextureID = ""
			end
		elseif obj:IsA("SpecialMesh") or obj:IsA("FileMesh") then
			obj.VertexColor = Vector3.new(1, 1, 1)
			obj.TextureId = ""
		elseif obj:IsA("Decal") or obj:IsA("Texture") then
			obj.Color3 = WHITE
		elseif obj:IsA("SurfaceAppearance") then
			obj:Destroy()
		end
	end)
end

local function isPlayerDescendant(obj)
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr.Character and obj:IsDescendantOf(plr.Character) then
			return true
		end
	end
	return false
end

local function isAccessoryDescendant(obj)
	if obj:IsA("Accessory") or obj:IsA("Hat") then
		return true
	end
	if obj:FindFirstAncestorOfClass("Accessory") ~= nil or obj:FindFirstAncestorOfClass("Hat") ~= nil then
		return true
	end
	return false
end

local ITEM_WORDS = {
	"item", "drop", "loot", "weapon", "gun", "sword",
	"knife", "box", "crate", "coin", "cash", "orb", "tool"
}

local function isItemDescendant(obj)
	if obj:IsA("Tool") or obj:FindFirstAncestorOfClass("Tool") ~= nil then
		return true
	end
	local lower = string.lower(obj.Name)
	for _, word in ipairs(ITEM_WORDS) do
		if string.find(lower, word, 1, true) then
			return true
		end
	end
	return false
end

local function processObject(obj)
	if Config.Potato then
		makePotatoObj(obj)
	end

	if Config.WhiteMap and not isPlayerDescendant(obj) then
		makeWhiteObj(obj)
		return
	end

	if Config.WhiteHats and isPlayerDescendant(obj) and isAccessoryDescendant(obj) then
		makeWhiteObj(obj)
	end

	if Config.WhiteItems and not isPlayerDescendant(obj) and isItemDescendant(obj) then
		makeWhiteObj(obj)
	end
end

local function scanAll()
	if Config.Scanning then
		return
	end
	Config.Scanning = true

	if Config.Potato then
		setPotatoLighting()
	end

	if Config.WhiteItems then
		for _, plr in ipairs(Players:GetPlayers()) do
			local bp = plr:FindFirstChild("Backpack")
			if bp then
				for _, item in ipairs(bp:GetDescendants()) do
					makeWhiteObj(item)
				end
			end
		end
	end

	local list = Workspace:GetDescendants()
	for i = 1, #list do
		processObject(list[i])
		if i % 250 == 0 then
			task.wait()
		end
	end

	Config.Scanning = false
end

local function hookCharacter(char)
	task.wait(0.35)
	for _, desc in ipairs(char:GetDescendants()) do
		processObject(desc)
	end
	char.DescendantAdded:Connect(function(desc)
		task.wait()
		processObject(desc)
	end)
end

local function hookPlayer(plr)
	if plr.Character then
		task.spawn(hookCharacter, plr.Character)
	end
	plr.CharacterAdded:Connect(function(char)
		task.spawn(hookCharacter, char)
	end)
end

for _, plr in ipairs(Players:GetPlayers()) do
	hookPlayer(plr)
end
Players.PlayerAdded:Connect(hookPlayer)

Workspace.DescendantAdded:Connect(function(obj)
	task.wait()
	processObject(obj)
end)

local function enableDrag(frame, handle)
	local dragging = false
	local dragStart = Vector2.zero
	local startPos = frame.Position
	local activeInput = nil

	handle.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			activeInput = input
			dragStart = input.Position
			startPos = frame.Position
		end
	end)

	handle.InputEnded:Connect(function(input)
		if input == activeInput then
			dragging = false
			activeInput = nil
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if dragging and input == activeInput then
			local delta = input.Position - dragStart
			frame.Position = UDim2.new(
				startPos.X.Scale,
				startPos.X.Offset + delta.X,
				startPos.Y.Scale,
				startPos.Y.Offset + delta.Y
			)
		end
	end)
end

local parentGui = CoreGui
if not parentGui or not pcall(function() return parentGui:GetChildren() end) then
	parentGui = LocalPlayer:WaitForChild("PlayerGui")
end

local oldGui = parentGui:FindFirstChild("WhitePotatoUI")
if oldGui then
	oldGui:Destroy()
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "WhitePotatoUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = parentGui

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.new(0, 240, 0, 272)
Main.Position = UDim2.new(0.05, 0, 0.22, 0)
Main.BackgroundColor3 = Color3.fromRGB(18, 19, 24)
Main.BorderSizePixel = 0
Main.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 10)
MainCorner.Parent = Main

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(60, 64, 78)
MainStroke.Thickness = 1
MainStroke.Parent = Main

local TopBar = Instance.new("Frame")
TopBar.Name = "TopBar"
TopBar.Size = UDim2.new(1, 0, 0, 36)
TopBar.BackgroundColor3 = Color3.fromRGB(26, 28, 36)
TopBar.BorderSizePixel = 0
TopBar.Parent = Main

local TopCorner = Instance.new("UICorner")
TopCorner.CornerRadius = UDim.new(0, 10)
TopCorner.Parent = TopBar

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -74, 1, 0)
Title.Position = UDim2.new(0, 12, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "POTATO & WHITE HUB"
Title.TextColor3 = Color3.fromRGB(245, 247, 252)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 13
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TopBar

local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 26, 0, 24)
MinBtn.Position = UDim2.new(1, -62, 0, 6)
MinBtn.BackgroundColor3 = Color3.fromRGB(48, 52, 66)
MinBtn.Text = "-"
MinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinBtn.Font = Enum.Font.GothamBold
MinBtn.TextSize = 14
MinBtn.Parent = TopBar

local MinCorner = Instance.new("UICorner")
MinCorner.CornerRadius = UDim.new(0, 6)
MinCorner.Parent = MinBtn

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 26, 0, 24)
CloseBtn.Position = UDim2.new(1, -32, 0, 6)
CloseBtn.BackgroundColor3 = Color3.fromRGB(185, 55, 60)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 12
CloseBtn.Parent = TopBar

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 6)
CloseCorner.Parent = CloseBtn

local Content = Instance.new("Frame")
Content.Name = "Content"
Content.Size = UDim2.new(1, 0, 1, -36)
Content.Position = UDim2.new(0, 0, 0, 36)
Content.BackgroundTransparency = 1
Content.Parent = Main

local isMin = false
MinBtn.MouseButton1Click:Connect(function()
	isMin = not isMin
	Content.Visible = not isMin
	if isMin then
		Main.Size = UDim2.new(0, 240, 0, 36)
		MinBtn.Text = "+"
	else
		Main.Size = UDim2.new(0, 240, 0, 272)
		MinBtn.Text = "-"
	end
end)

CloseBtn.MouseButton1Click:Connect(function()
	ScreenGui:Destroy()
end)

enableDrag(Main, TopBar)

local function addToggle(label, index, callback)
	local button = Instance.new("TextButton")
	button.Size = UDim2.new(1, -20, 0, 35)
	button.Position = UDim2.new(0, 10, 0, 10 + ((index - 1) * 42))
	button.BackgroundColor3 = Color3.fromRGB(34, 37, 46)
	button.Text = label .. " : OFF"
	button.TextColor3 = Color3.fromRGB(210, 215, 225)
	button.Font = Enum.Font.GothamSemibold
	button.TextSize = 12
	button.Parent = Content

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 7)
	corner.Parent = button

	local toggled = false
	button.MouseButton1Click:Connect(function()
		toggled = not toggled
		if toggled then
			button.BackgroundColor3 = Color3.fromRGB(36, 150, 82)
			button.TextColor3 = Color3.fromRGB(255, 255, 255)
			button.Text = label .. " : ON"
		else
			button.BackgroundColor3 = Color3.fromRGB(34, 37, 46)
			button.TextColor3 = Color3.fromRGB(210, 215, 225)
			button.Text = label .. " : OFF"
		end
		callback(toggled)
	end)
end

addToggle("Potato Graphics", 1, function(on)
	Config.Potato = on
	if on then
		task.spawn(scanAll)
	end
end)

addToggle("White Hats", 2, function(on)
	Config.WhiteHats = on
	if on then
		task.spawn(scanAll)
	end
end)

addToggle("White Items", 3, function(on)
	Config.WhiteItems = on
	if on then
		task.spawn(scanAll)
	end
end)

addToggle("White Map", 4, function(on)
	Config.WhiteMap = on
	if on then
		task.spawn(scanAll)
	end
end)

local Rescan = Instance.new("TextButton")
Rescan.Size = UDim2.new(1, -20, 0, 34)
Rescan.Position = UDim2.new(0, 10, 0, 180)
Rescan.BackgroundColor3 = Color3.fromRGB(56, 94, 172)
Rescan.Text = "Force Scan"
Rescan.TextColor3 = Color3.fromRGB(255, 255, 255)
Rescan.Font = Enum.Font.GothamBold
Rescan.TextSize = 12
Rescan.Parent = Content

local RescanCorner = Instance.new("UICorner")
RescanCorner.CornerRadius = UDim.new(0, 7)
RescanCorner.Parent = Rescan

Rescan.MouseButton1Click:Connect(function()
	if Config.Scanning then
		return
	end
	Rescan.Text = "Scanning..."
	task.spawn(function()
		scanAll()
		Rescan.Text = "Force Scan"
	end)
end)

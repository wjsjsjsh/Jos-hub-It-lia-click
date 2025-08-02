--[[
✅ Script: Menu José lindão com Speed, Fly, Jump, Key e Minimizar
📱 Compatível com Mobile (Delta) e PC
🔐 Key: jose
]]

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

-- Cria GUI
local gui = Instance.new("ScreenGui", game.CoreGui)
gui.Name = "JoseLindao"
gui.ResetOnSpawn = false

-- Arrastar função
local function makeDraggable(frame)
	local drag = false
	local offset
	frame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			drag = true
			offset = input.Position - frame.Position
		end
	end)
	UIS.InputChanged:Connect(function(input)
		if drag and input.UserInputType == Enum.UserInputType.MouseMovement then
			frame.Position = UDim2.new(0, input.Position.X - offset.X, 0, input.Position.Y - offset.Y)
		end
	end)
	UIS.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then drag = false end
	end)
end

-- Menu principal
local Main = Instance.new("Frame", gui)
Main.Size = UDim2.new(0, 300, 0, 300)
Main.Position = UDim2.new(0.3, 0, 0.3, 0)
Main.BackgroundColor3 = Color3.fromRGB(255, 100, 100)
Main.BorderSizePixel = 0
Main.Active = true
makeDraggable(Main)

local Title = Instance.new("TextLabel", Main)
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Text = "José lindão"
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 24
Title.TextColor3 = Color3.new(1,1,1)
Title.BackgroundTransparency = 1

-- Minimizar
local MinBtn = Instance.new("TextButton", Main)
MinBtn.Size = UDim2.new(0, 30, 0, 30)
MinBtn.Position = UDim2.new(1, -35, 0, 5)
MinBtn.Text = "-"
MinBtn.TextSize = 20
MinBtn.BackgroundColor3 = Color3.fromRGB(255, 80, 80)

local Bola = Instance.new("TextButton", gui)
Bola.Size = UDim2.new(0, 50, 0, 50)
Bola.Position = UDim2.new(0, 10, 0.5, 0)
Bola.BackgroundColor3 = Color3.fromRGB(255, 100, 100)
Bola.Text = "J"
Bola.Visible = false
makeDraggable(Bola)

MinBtn.MouseButton1Click:Connect(function()
	Main.Visible = false
	Bola.Visible = true
end)
Bola.MouseButton1Click:Connect(function()
	Main.Visible = true
	Bola.Visible = false
end)

-- Key Menu
local KeyFrame = Instance.new("Frame", gui)
KeyFrame.Size = UDim2.new(0, 200, 0, 120)
KeyFrame.Position = UDim2.new(0.35, 0, 0.35, 0)
KeyFrame.BackgroundColor3 = Color3.fromRGB(255, 80, 80)
KeyFrame.Visible = true
makeDraggable(KeyFrame)

local KeyBox = Instance.new("TextBox", KeyFrame)
KeyBox.Size = UDim2.new(1, -20, 0, 40)
KeyBox.Position = UDim2.new(0, 10, 0, 10)
KeyBox.PlaceholderText = "Digite a Key"
KeyBox.TextSize = 18
KeyBox.Text = ""

local KeyBtn = Instance.new("TextButton", KeyFrame)
KeyBtn.Size = UDim2.new(1, -20, 0, 30)
KeyBtn.Position = UDim2.new(0, 10, 0, 60)
KeyBtn.Text = "Confirmar"
KeyBtn.TextSize = 18

KeyBtn.MouseButton1Click:Connect(function()
	if KeyBox.Text:lower() == "jose" then
		KeyFrame.Visible = false
		Main.Visible = true
	else
		KeyBox.Text = "Key incorreta!"
	end
end)

-- SPEED
local SpeedBtn = Instance.new("TextButton", Main)
SpeedBtn.Size = UDim2.new(0, 280, 0, 30)
SpeedBtn.Position = UDim2.new(0, 10, 0, 60)
SpeedBtn.Text = "Ativar Speed"
SpeedBtn.TextSize = 16

local SpeedBox = Instance.new("TextBox", Main)
SpeedBox.Size = UDim2.new(0, 280, 0, 30)
SpeedBox.Position = UDim2.new(0, 10, 0, 100)
SpeedBox.PlaceholderText = "Velocidade (1-150)"
SpeedBox.TextSize = 16
SpeedBox.Text = ""

SpeedBtn.MouseButton1Click:Connect(function()
	local humanoid = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
	if humanoid and tonumber(SpeedBox.Text) then
		humanoid.WalkSpeed = math.clamp(tonumber(SpeedBox.Text), 1, 150)
	end
end)

-- JUMP BOOST
local JumpBtn = Instance.new("TextButton", Main)
JumpBtn.Size = UDim2.new(0, 280, 0, 30)
JumpBtn.Position = UDim2.new(0, 10, 0, 140)
JumpBtn.Text = "Ativar Jump"
JumpBtn.TextSize = 16

local JumpBox = Instance.new("TextBox", Main)
JumpBox.Size = UDim2.new(0, 280, 0, 30)
JumpBox.Position = UDim2.new(0, 10, 0, 180)
JumpBox.PlaceholderText = "Altura do pulo (1-150)"
JumpBox.TextSize = 16
JumpBox.Text = ""

JumpBtn.MouseButton1Click:Connect(function()
	local humanoid = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
	if humanoid and tonumber(JumpBox.Text) then
		humanoid.UseJumpPower = true
		humanoid.JumpPower = math.clamp(tonumber(JumpBox.Text), 1, 150)
	end
end)

-- FLY
local FlyBtn = Instance.new("TextButton", Main)
FlyBtn.Size = UDim2.new(0, 280, 0, 30)
FlyBtn.Position = UDim2.new(0, 10, 0, 220)
FlyBtn.Text = "Ativar Voo"
FlyBtn.TextSize = 16

-- Sistema de voo
local flying = false
local flySpeed = 50
local bodyGyro, bodyVelocity

function startFly()
	local char = LocalPlayer.Character
	local root = char:WaitForChild("HumanoidRootPart")
	bodyGyro = Instance.new("BodyGyro", root)
	bodyGyro.P = 9e4
	bodyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
	bodyGyro.CFrame = root.CFrame

	bodyVelocity = Instance.new("BodyVelocity", root)
	bodyVelocity.Velocity = Vector3.zero
	bodyVelocity.MaxForce = Vector3.new(9e9, 9e9, 9e9)

	RunService:BindToRenderStep("Flying", 0, function()
		local dir = Vector3.zero
		if UIS:IsKeyDown(Enum.KeyCode.W) then dir += workspace.CurrentCamera.CFrame.LookVector end
		if UIS:IsKeyDown(Enum.KeyCode.S) then dir -= workspace.CurrentCamera.CFrame.LookVector end
		if UIS:IsKeyDown(Enum.KeyCode.A) then dir -= workspace.CurrentCamera.CFrame.RightVector end
		if UIS:IsKeyDown(Enum.KeyCode.D) then dir += workspace.CurrentCamera.CFrame.RightVector end
		bodyVelocity.Velocity = dir.Unit * flySpeed
		bodyGyro.CFrame = workspace.CurrentCamera.CFrame
	end)
end

function stopFly()
	RunService:UnbindFromRenderStep("Flying")
	if bodyGyro then bodyGyro:Destroy() end
	if bodyVelocity then bodyVelocity:Destroy() end
end

FlyBtn.MouseButton1Click:Connect(function()
	local flyMenu = Instance.new("Frame", gui)
	flyMenu.Size = UDim2.new(0, 200, 0, 150)
	flyMenu.Position = UDim2.new(0.4, 0, 0.4, 0)
	flyMenu.BackgroundColor3 = Color3.fromRGB(255, 90, 90)
	makeDraggable(flyMenu)

	local label = Instance.new("TextLabel", flyMenu)
	label.Size = UDim2.new(1, 0, 0, 40)
	label.Text = "Voo - Velocidade"
	label.TextSize = 18
	label.BackgroundTransparency = 1

	local input = Instance.new("TextBox", flyMenu)
	input.Size = UDim2.new(1, -20, 0, 30)
	input.Position = UDim2.new(0, 10, 0, 50)
	input.PlaceholderText = "Ex: 50"
	input.Text = ""

	local ativar = Instance.new("TextButton", flyMenu)
	ativar.Size = UDim2.new(1, -20, 0, 30)
	ativar.Position = UDim2.new(0, 10, 0, 90)
	ativar.Text = "Ativar voo"

	ativar.MouseButton1Click:Connect(function()
		local valor = tonumber(input.Text)
		if valor and valor > 0 then
			flySpeed = valor
			startFly()
			flying = true
			flyMenu:Destroy()
		end
	end)

	UIS.InputBegan:Connect(function(input)
		if flying and input.KeyCode == Enum.KeyCode.Space then
			stopFly()
			flying = false
		end
	end)
end)

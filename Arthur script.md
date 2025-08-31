local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local player = Players.LocalPlayer

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = game.CoreGui

-- Função arrastar reutilizável
local function makeDraggable(obj)
    local dragging, dragStart, startPos
    obj.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = obj.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                end
            end)
        end
    end)
    obj.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            local dragInput = input
            UserInputService.InputChanged:Connect(function(input2)
                if input2 == dragInput and dragging then
                    local delta = input2.Position - dragStart
                    obj.Position = UDim2.new(
                        startPos.X.Scale,
                        startPos.X.Offset + delta.X,
                        startPos.Y.Scale,
                        startPos.Y.Offset + delta.Y
                    )
                end
            end)
        end
    end)
end

-- Funções específicas
local function setSpeed(val)
    local humanoid = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
    if humanoid then humanoid.WalkSpeed = val end
end

local function setJump(val)
    local humanoid = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
    if humanoid then
        humanoid.UseJumpPower = true
        humanoid.JumpPower = val
    end
end

local function setInfiniteJump(active)
    if active then
        game:GetService("UserInputService").JumpRequest:Connect(function()
            local humanoid = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
            if humanoid then humanoid:ChangeState(Enum.HumanoidStateType.Jumping) end
        end)
    end
end

local function teleportRandom()
    local char = player.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local positions = {Vector3.new(0,10,0), Vector3.new(50,10,50), Vector3.new(-50,10,-50), Vector3.new(100,10,-100)}
    hrp.CFrame = CFrame.new(positions[math.random(1,#positions)])
end

-- Função para criar janelas independentes
local function createIndependentWindow(title, applyFunc)
    local Frame = Instance.new("Frame")
    Frame.Size = UDim2.new(0, 240, 0, 130)
    Frame.Position = UDim2.new(0.5, -120, 0.5, -65)
    Frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
    Frame.Active = true
    Frame.Parent = ScreenGui

    local TitleBar = Instance.new("TextLabel")
    TitleBar.Size = UDim2.new(1,0,0,28)
    TitleBar.BackgroundColor3 = Color3.fromRGB(40,40,40)
    TitleBar.Text = title
    TitleBar.TextColor3 = Color3.fromRGB(255,255,255)
    TitleBar.Font = Enum.Font.SourceSansBold
    TitleBar.TextSize = 14
    TitleBar.Parent = Frame
    TitleBar.Active = true

    local TextBox = Instance.new("TextBox")
    TextBox.Size = UDim2.new(0, 200, 0, 36)
    TextBox.Position = UDim2.new(0, 20, 0, 38)
    TextBox.PlaceholderText = "Digite o valor"
    TextBox.BackgroundColor3 = Color3.fromRGB(50,50,50)
    TextBox.TextColor3 = Color3.fromRGB(255,255,255)
    TextBox.ClearTextOnFocus = false
    TextBox.Parent = Frame

    local ApplyButton = Instance.new("TextButton")
    ApplyButton.Size = UDim2.new(0, 200, 0, 30)
    ApplyButton.Position = UDim2.new(0, 20, 0, 78)
    ApplyButton.Text = "Aplicar"
    ApplyButton.BackgroundColor3 = Color3.fromRGB(70,130,180)
    ApplyButton.TextColor3 = Color3.fromRGB(255,255,255)
    ApplyButton.Font = Enum.Font.SourceSansBold
    ApplyButton.Parent = Frame

    ApplyButton.MouseButton1Click:Connect(function()
        local num = tonumber(TextBox.Text)
        if num then applyFunc(num) end
    end)

    local CloseButton = Instance.new("TextButton")
    CloseButton.Size = UDim2.new(0,24,0,24)
    CloseButton.Position = UDim2.new(1,-28,0,2)
    CloseButton.Text = "X"
    CloseButton.BackgroundColor3 = Color3.fromRGB(200,50,50)
    CloseButton.TextColor3 = Color3.fromRGB(255,255,255)
    CloseButton.Font = Enum.Font.SourceSansBold
    CloseButton.Parent = Frame

    CloseButton.MouseButton1Click:Connect(function()
        Frame.Visible = false
    end)

    makeDraggable(Frame)
end

-- MultiFrame preta transparente
local MultiFrame = Instance.new("Frame")
MultiFrame.Size = UDim2.new(0,220,0,200)
MultiFrame.Position = UDim2.new(0.5,-110,0.5,-100)
MultiFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
MultiFrame.BackgroundTransparency = 0.5
MultiFrame.Active = true
MultiFrame.Visible = true
MultiFrame.Parent = ScreenGui

local MultiTitle = Instance.new("TextLabel")
MultiTitle.Size = UDim2.new(1,0,0,30)
MultiTitle.Position = UDim2.new(0,0,0,0)
MultiTitle.BackgroundTransparency = 1
MultiTitle.Text = "ARTHUR SCRIPTS🔥"
MultiTitle.TextColor3 = Color3.fromRGB(255,255,255)
MultiTitle.Font = Enum.Font.SourceSansBold
MultiTitle.TextSize = 16
MultiTitle.Parent = MultiFrame

makeDraggable(MultiFrame)

-- Botão X da MultiFrame
local MultiClose = Instance.new("TextButton")
MultiClose.Size = UDim2.new(0,24,0,24)
MultiClose.Position = UDim2.new(1,-28,0,2)
MultiClose.Text = "X"
MultiClose.BackgroundColor3 = Color3.fromRGB(200,50,50)
MultiClose.TextColor3 = Color3.fromRGB(255,255,255)
MultiClose.Font = Enum.Font.SourceSansBold
MultiClose.Parent = MultiFrame

-- Emoji 🔥 reaparecendo
local FireButton = Instance.new("TextButton")
FireButton.Size = UDim2.new(0,44,0,44)
FireButton.Position = UDim2.new(0,10,0,10)
FireButton.Text = "🔥"
FireButton.TextSize = 28
FireButton.BackgroundTransparency = 1
FireButton.Visible = false
FireButton.Active = true
FireButton.Parent = ScreenGui

makeDraggable(FireButton)

MultiClose.MouseButton1Click:Connect(function()
    MultiFrame.Visible = false
    FireButton.Visible = true
end)

FireButton.MouseButton1Click:Connect(function()
    MultiFrame.Visible = true
    FireButton.Visible = false
end)

-- Botões dentro do MultiFrame
local function createMultiButton(name, posY, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0,180,0,36)
    btn.Position = UDim2.new(0,20,0,posY)
    btn.Text = name
    btn.BackgroundColor3 = Color3.fromRGB(100,100,250)
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.Font = Enum.Font.SourceSansBold
    btn.Parent = MultiFrame
    btn.MouseButton1Click:Connect(callback)
end

createMultiButton("Jump Boost", 40, function() createIndependentWindow("Jump Boost", setJump) end)
createMultiButton("Speed", 80, function() createIndependentWindow("Speed", setSpeed) end)
createMultiButton("Infinite Jump", 120, function() setInfiniteJump(true) end)
createMultiButton("Teleport", 160, teleportRandom)# Arthur-scriptss

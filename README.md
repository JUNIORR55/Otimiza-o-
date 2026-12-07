
-- Otimizador de Gráficos e Skins (Luau)
-- Interface flutuante arrastável, minimizável e com níveis ajustáveis

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- Remove instância anterior se executar novamente
local oldGui = PlayerGui:FindFirstChild("JD_FPS_Optimizer")
if oldGui then
    oldGui:Destroy()
end

-- Estado do Otimizador
local State = {
    Enabled = false,
    GraphicLevel = 1, -- 1 = Ultra Baixo | 2 = Baixo | 3 = Médio | 4 = Alto | 5 = Máximo do Jogo
    SkinLevel = 1,    -- 1 = Normal | 2 = Sem Efeitos | 3 = Sem Acessórios/3D | 4 = Avatar Liso
    Minimized = false
}

-- Backup das configurações originais do mapa
local OriginalLighting = {
    GlobalShadows = Lighting.GlobalShadows,
    FogEnd = Lighting.FogEnd,
    Technology = nil
}
pcall(function()
    OriginalLighting.Technology = Lighting.Technology
end)

local OriginalQuality = Enum.QualityLevel.Automatic
pcall(function()
    OriginalQuality = UserSettings().GameSettings.SavedQualityLevel
end)

-- Tabelas de backup de instâncias modificadas
local ModifiedParts = {}
local ModifiedEffects = {}
local ModifiedPostEffects = {}
local CharacterConnections = {}

local GraphicNames = {
    [1] = "1 - Ultra Leve (FPS Máx)",
    [2] = "2 - Baixo (Sem Sombras/FX)",
    [3] = "3 - Médio (Equilibrado)",
    [4] = "4 - Alto (Quase Original)",
    [5] = "5 - Máximo (Padrão Jogo)"
}

local SkinNames = {
    [1] = "1 - Normal (Original)",
    [2] = "2 - Sem Partículas/Luz",
    [3] = "3 - Sem Acessórios/3D",
    [4] = "4 - Avatar Liso (Leve)"
}

-- Funções de Otimização de Mapa e Gráficos
local function RestoreWorld()
    pcall(function()
        UserSettings().GameSettings.SavedQualityLevel = OriginalQuality
    end)

    Lighting.GlobalShadows = OriginalLighting.GlobalShadows
    Lighting.FogEnd = OriginalLighting.FogEnd
    if OriginalLighting.Technology then
        pcall(function()
            Lighting.Technology = OriginalLighting.Technology
        end)
    end

    for inst, oldMat in pairs(ModifiedParts) do
        if inst and inst.Parent then
            inst.Material = oldMat
        end
    end
    table.clear(ModifiedParts)

    for inst, oldState in pairs(ModifiedEffects) do
        if inst and inst.Parent then
            pcall(function()
                inst.Enabled = oldState
            end)
        end
    end
    table.clear(ModifiedEffects)

    for inst, oldState in pairs(ModifiedPostEffects) do
        if inst and inst.Parent then
            pcall(function()
                inst.Enabled = oldState
            end)
        end
    end
    table.clear(ModifiedPostEffects)
end

local function ApplyGraphicsLevel(level)
    if not State.Enabled or level == 5 then
        RestoreWorld()
        if State.Enabled and level == 5 then
            pcall(function()
                UserSettings().GameSettings.SavedQualityLevel = Enum.QualityLevel.Level10
            end)
        end
        return
    end

    -- Ajusta QualityLevel interno do motor
    local qualityMap = {
        [1] = Enum.QualityLevel.Level01,
        [2] = Enum.QualityLevel.Level02,
        [3] = Enum.QualityLevel.Level05,
        [4] = Enum.QualityLevel.Level08
    }
    pcall(function()
        UserSettings().GameSettings.SavedQualityLevel = qualityMap[level] or Enum.QualityLevel.Level01
    end)

    -- Sombras globais (desliga nos níveis 1, 2 e 3)
    Lighting.GlobalShadows = (level >= 4)

    -- Pós-processamento (Bloom, Blur, SunRays, DepthOfField)
    for _, v in ipairs(Lighting:GetChildren()) do
        if v:IsA("PostEffect") then
            if ModifiedPostEffects[v] == nil then
                ModifiedPostEffects[v] = v.Enabled
            end
            v.Enabled = (level >= 4) and ModifiedPostEffects[v] or false
        end
    end

    -- Varredura no Workspace (apenas em lotes leves para não travar)
    for _, obj in ipairs(workspace:GetDescendants()) do
        -- Ignora personagens aqui (tratados na função de skins)
        if obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Sparkles") then
            local isPlayerChar = false
            local ancestor = obj.Parent
            while ancestor and ancestor ~= workspace do
                if ancestor:FindFirstChildOfClass("Humanoid") then
                    isPlayerChar = true
                    break
                end
                ancestor = ancestor.Parent
            end

            if not isPlayerChar then
                if ModifiedEffects[obj] == nil then
                    ModifiedEffects[obj] = obj.Enabled
                end
                obj.Enabled = (level >= 3) and ModifiedEffects[obj] or false
            end
        elseif obj:IsA("BasePart") and not obj:IsA("Terrain") then
            if level == 1 then
                if ModifiedParts[obj] == nil then
                    ModifiedParts[obj] = obj.Material
                end
                obj.Material = Enum.Material.SmoothPlastic
            elseif ModifiedParts[obj] ~= nil then
                obj.Material = ModifiedParts[obj]
                ModifiedParts[obj] = nil
            end
        end
    end
end

-- Funções de Otimização de Skins (outros jogadores)
local function ProcessCharacter(char, level)
    if not char then return end

    for _, item in ipairs(char:GetDescendants()) do
        -- Nível 2+: remove partículas, luzes e trilhas nas skins
        if item:IsA("ParticleEmitter") or item:IsA("Trail") or item:IsA("Beam") or item:IsA("PointLight") or item:IsA("SpotLight") or item:IsA("SurfaceLight") then
            item.Enabled = (not State.Enabled) or (level < 2)
        end

        -- Nível 3+: oculta acessórios e roupas 3D (Layered Clothing / SurfaceAppearance)
        if item:IsA("Accessory") then
            local handle = item:FindFirstChild("Handle")
            if handle and handle:IsA("BasePart") then
                if State.Enabled and level >= 3 then
                    handle.Transparency = 1
                else
                    handle.Transparency = 0
                end
            end
        elseif item:IsA("WrapLayer") or item:IsA("SurfaceAppearance") then
            if State.Enabled and level >= 3 then
                item:Destroy()
            end
        end

        -- Nível 4: simplifica roupas 2D e texturas do corpo
        if item:IsA("Shirt") or item:IsA("Pants") or item:IsA("ShirtGraphic") or item:IsA("CharacterMesh") then
            if State.Enabled and level >= 4 then
                item:Destroy()
            end
        elseif item:IsA("BasePart") and item.Name ~= "HumanoidRootPart" then
            if State.Enabled and level >= 4 then
                item.Material = Enum.Material.SmoothPlastic
            end
        end
    end
end

local function ApplySkinsLevel(level)
    for _, plr in ipairs(Players:GetPlayers()) do
        -- Mantém o seu próprio avatar intacto
        if plr ~= LocalPlayer and plr.Character then
            ProcessCharacter(plr.Character, level)
        end
    end
end

local function RefreshAll()
    if not State.Enabled then
        RestoreWorld()
        ApplySkinsLevel(1)
        return
    end
    ApplyGraphicsLevel(State.GraphicLevel)
    ApplySkinsLevel(State.SkinLevel)
end

-- Monitora novos jogadores e respawns
local function HookPlayer(plr)
    if plr == LocalPlayer then return end
    if CharacterConnections[plr] then
        CharacterConnections[plr]:Disconnect()
    end
    CharacterConnections[plr] = plr.CharacterAdded:Connect(function(char)
        task.wait(0.5)
        if State.Enabled and State.SkinLevel > 1 then
            ProcessCharacter(char, State.SkinLevel)
        end
    end)
end

for _, plr in ipairs(Players:GetPlayers()) do
    HookPlayer(plr)
end
Players.PlayerAdded:Connect(HookPlayer)

-- ==========================================
-- INTERFACE FLUTUANTE (ARRASTÁVEL E MINIMIZÁVEL)
-- ==========================================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "JD_FPS_Optimizer"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = PlayerGui

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 260, 0, 235)
MainFrame.Position = UDim2.new(0.5, -130, 0.15, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(14, 17, 22)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 10)
MainCorner.Parent = MainFrame

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(0, 230, 140)
MainStroke.Thickness = 1.5
MainStroke.Parent = MainFrame

-- Barra Superior (Arrastável)
local TopBar = Instance.new("Frame")
TopBar.Name = "TopBar"
TopBar.Size = UDim2.new(1, 0, 0, 34)
TopBar.BackgroundColor3 = Color3.fromRGB(22, 27, 34)
TopBar.BorderSizePixel = 0
TopBar.Parent = MainFrame

local TopCorner = Instance.new("UICorner")
TopCorner.CornerRadius = UDim.new(0, 10)
TopCorner.Parent = TopBar

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -45, 1, 0)
Title.Position = UDim2.new(0, 12, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "⚡ Otimizador FPS & Skins"
Title.TextColor3 = Color3.fromRGB(0, 255, 170)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 13
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TopBar

local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 28, 0, 24)
MinBtn.Position = UDim2.new(1, -33, 0.5, -12)
MinBtn.BackgroundColor3 = Color3.fromRGB(35, 42, 52)
MinBtn.Text = "—"
MinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinBtn.Font = Enum.Font.GothamBold
MinBtn.TextSize = 14
MinBtn.Parent = TopBar

local MinCorner = Instance.new("UICorner")
MinCorner.CornerRadius = UDim.new(0, 6)
MinCorner.Parent = MinBtn

-- Área de Conteúdo
local Content = Instance.new("Frame")
Content.Name = "Content"
Content.Size = UDim2.new(1, -20, 1, -44)
Content.Position = UDim2.new(0, 10, 0, 38)
Content.BackgroundTransparency = 1
Content.Parent = MainFrame

-- Botão Ativar / Desativar Geral
local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Size = UDim2.new(1, 0, 0, 36)
ToggleBtn.Position = UDim2.new(0, 0, 0, 4)
ToggleBtn.BackgroundColor3 = Color3.fromRGB(45, 50, 60)
ToggleBtn.Text = "STATUS: DESATIVADO"
ToggleBtn.TextColor3 = Color3.fromRGB(230, 230, 230)
ToggleBtn.Font = Enum.Font.GothamBold
ToggleBtn.TextSize = 13
ToggleBtn.Parent = Content

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 8)
ToggleCorner.Parent = ToggleBtn

-- Seção Gráficos do Jogo
local GfxLabel = Instance.new("TextLabel")
GfxLabel.Size = UDim2.new(1, 0, 0, 20)
GfxLabel.Position = UDim2.new(0, 0, 0, 50)
GfxLabel.BackgroundTransparency = 1
GfxLabel.Text = "Gráficos: " .. GraphicNames[State.GraphicLevel]
GfxLabel.TextColor3 = Color3.fromRGB(200, 220, 235)
GfxLabel.Font = Enum.Font.GothamSemibold
GfxLabel.TextSize = 12
GfxLabel.TextXAlignment = Enum.TextXAlignment.Left
GfxLabel.Parent = Content

local GfxMinus = Instance.new("TextButton")
GfxMinus.Size = UDim2.new(0.48, 0, 0, 30)
GfxMinus.Position = UDim2.new(0, 0, 0, 74)
GfxMinus.BackgroundColor3 = Color3.fromRGB(28, 34, 44)
GfxMinus.Text = "◀ Diminuir"
GfxMinus.TextColor3 = Color3.fromRGB(0, 220, 255)
GfxMinus.Font = Enum.Font.GothamBold
GfxMinus.TextSize = 12
GfxMinus.Parent = Content
Instance.new("UICorner", GfxMinus).CornerRadius = UDim.new(0, 6)

local GfxPlus = Instance.new("TextButton")
GfxPlus.Size = UDim2.new(0.48, 0, 0, 30)
GfxPlus.Position = UDim2.new(0.52, 0, 0, 74)
GfxPlus.BackgroundColor3 = Color3.fromRGB(28, 34, 44)
GfxPlus.Text = "Aumentar ▶"
GfxPlus.TextColor3 = Color3.fromRGB(0, 255, 160)
GfxPlus.Font = Enum.Font.GothamBold
GfxPlus.TextSize = 12
GfxPlus.Parent = Content
Instance.new("UICorner", GfxPlus).CornerRadius = UDim.new(0, 6)

-- Seção Skins dos Jogadores
local SkinLabel = Instance.new("TextLabel")
SkinLabel.Size = UDim2.new(1, 0, 0, 20)
SkinLabel.Position = UDim2.new(0, 0, 0, 116)
SkinLabel.BackgroundTransparency = 1
SkinLabel.Text = "Skins: " .. SkinNames[State.SkinLevel]
SkinLabel.TextColor3 = Color3.fromRGB(200, 220, 235)
SkinLabel.Font = Enum.Font.GothamSemibold
SkinLabel.TextSize = 12
SkinLabel.TextXAlignment = Enum.TextXAlignment.Left
SkinLabel.Parent = Content

local SkinMinus = Instance.new("TextButton")
SkinMinus.Size = UDim2.new(0.48, 0, 0, 30)
SkinMinus.Position = UDim2.new(0, 0, 0, 140)
SkinMinus.BackgroundColor3 = Color3.fromRGB(28, 34, 44)
SkinMinus.Text = "◀ Mais Leve"
SkinMinus.TextColor3 = Color3.fromRGB(0, 255, 160)
SkinMinus.Font = Enum.Font.GothamBold
SkinMinus.TextSize = 12
SkinMinus.Parent = Content
Instance.new("UICorner", SkinMinus).CornerRadius = UDim.new(0, 6)

local SkinPlus = Instance.new("TextButton")
SkinPlus.Size = UDim2.new(0.48, 0, 0, 30)
SkinPlus.Position = UDim2.new(0.52, 0, 0, 140)
SkinPlus.BackgroundColor3 = Color3.fromRGB(28, 34, 44)
SkinPlus.Text = "Mais Detalhe ▶"
SkinPlus.TextColor3 = Color3.fromRGB(0, 220, 255)
SkinPlus.Font = Enum.Font.GothamBold
SkinPlus.TextSize = 12
SkinPlus.Parent = Content
Instance.new("UICorner", SkinPlus).CornerRadius = UDim.new(0, 6)

-- Lógica dos Botões
local function UpdateUI()
    if State.Enabled then
        ToggleBtn.Text = "STATUS: ATIVADO"
        ToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 175, 105)
        ToggleBtn.TextColor3 = Color3.fromRGB(10, 15, 12)
    else
        ToggleBtn.Text = "STATUS: DESATIVADO"
        ToggleBtn.BackgroundColor3 = Color3.fromRGB(55, 60, 72)
        ToggleBtn.TextColor3 = Color3.fromRGB(235, 235, 235)
    end
    GfxLabel.Text = "Gráficos: " .. GraphicNames[State.GraphicLevel]
    SkinLabel.Text = "Skins: " .. SkinNames[State.SkinLevel]
end

ToggleBtn.MouseButton1Click:Connect(function()
    State.Enabled = not State.Enabled
    UpdateUI()
    RefreshAll()
end)

GfxMinus.MouseButton1Click:Connect(function()
    if State.GraphicLevel > 1 then
        State.GraphicLevel -= 1
        UpdateUI()
        if State.Enabled then
            ApplyGraphicsLevel(State.GraphicLevel)
        end
    end
end)

GfxPlus.MouseButton1Click:Connect(function()
    if State.GraphicLevel < 5 then
        State.GraphicLevel += 1
        UpdateUI()
        if State.Enabled then
            ApplyGraphicsLevel(State.GraphicLevel)
        end
    end
end)

-- Nota: Nível 4 de Skin é o mais leve, Nível 1 é o mais detalhado
SkinMinus.MouseButton1Click:Connect(function()
    if State.SkinLevel < 4 then
        State.SkinLevel += 1
        UpdateUI()
        if State.Enabled then
            ApplySkinsLevel(State.SkinLevel)
        end
    end
end)

SkinPlus.MouseButton1Click:Connect(function()
    if State.SkinLevel > 1 then
        State.SkinLevel -= 1
        UpdateUI()
        if State.Enabled then
            ApplySkinsLevel(State.SkinLevel)
        end
    end
end)

-- Minimizar / Expandir
MinBtn.MouseButton1Click:Connect(function()
    State.Minimized = not State.Minimized
    Content.Visible = not State.Minimized
    if State.Minimized then
        MainFrame.Size = UDim2.new(0, 210, 0, 34)
        MinBtn.Text = "+"
    else
        MainFrame.Size = UDim2.new(0, 260, 0, 235)
        MinBtn.Text = "—"
    end
end)

-- Sistema de Arrastar (Touch e Mouse)
local dragging, dragInput, dragStart, startPos

TopBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

TopBar.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

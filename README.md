--========================================
-- COQUETTE HUB ADMIN - TAGS MANUAIS E AUTOMÃTICAS
--========================================

--// ServiÃ§os
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local Workspace = workspace
local LocalPlayer = Players.LocalPlayer

--// Donos e Tags
local Donos = {["JustWX99s"] = true} -- Recebem DONO automaticamente
local Tags = {} -- nome -> "DONO"/"SUBDONO"
local UsersWithHub = {} -- jogadores com hub aberto

--// Estado local
local playerOriginalSpeed = {}
local jaulas = {}
local jailConnections = {}

-- Adiciona LocalPlayer automaticamente
UsersWithHub[LocalPlayer.Name] = LocalPlayer

-- Aplica DONO automÃ¡tico se estiver na lista
if Donos[LocalPlayer.Name] then
    Tags[LocalPlayer.Name] = "DONO"
end

--// FunÃ§Ã£o util: atualiza tag visual
local function createSpecialTag(player)
    if not player then return end
    local function apply()
        local char = player.Character
        if not char then return end
        local head = char:FindFirstChild("Head")
        if not head then return end

        local old = head:FindFirstChild("SpecialTag")
        if old then old:Destroy() end

        local gui = Instance.new("BillboardGui")
        gui.Name = "SpecialTag"
        gui.Size = UDim2.new(0, 200, 0, 50)
        gui.StudsOffset = Vector3.new(0,3,0)
        gui.AlwaysOnTop = true
        gui.Adornee = head
        gui.Parent = head

        local text = Instance.new("TextLabel")
        text.Size = UDim2.new(1,0,1,0)
        text.BackgroundTransparency = 1
        text.Font = Enum.Font.GothamBold
        text.TextScaled = true
        text.TextStrokeTransparency = 0.2
        text.TextStrokeColor3 = Color3.new(0,0,0)
        text.TextColor3 = Color3.fromRGB(255,255,255)

        text.Text = Tags[player.Name] or ""
        text.Parent = gui
    end

    pcall(apply)
    player.CharacterAdded:Connect(function()
        task.wait(0.4)
        pcall(apply)
    end)
end

-- Aplica tag do LocalPlayer automaticamente
createSpecialTag(LocalPlayer)

--// FunÃ§Ã£o de comandos para usuÃ¡rios do hub
local function HubComando(cmd, alvoName)
    local alvo = UsersWithHub[alvoName]
    if not alvo then
        warn("O jogador "..alvoName.." nÃ£o estÃ¡ usando o hub!")
        return
    end

    local character = alvo.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if cmd == "kick" then
        if alvo == LocalPlayer then
            LocalPlayer:Kick("VocÃª foi removido pelo Coquette Hub")
        end
    elseif cmd == "kill" then
        if character then character:BreakJoints() end
    elseif cmd == "killplus" then
        if character then
            character:BreakJoints()
            if root then
                for i=1,10 do
                    local part = Instance.new("Part")
                    part.Size = Vector3.new(10,10,10)
                    part.Anchored = false
                    part.CanCollide = false
                    part.Material = Enum.Material.Neon
                    part.BrickColor = BrickColor.Random()
                    part.CFrame = root.CFrame
                    part.Parent = Workspace
                    local bv = Instance.new("BodyVelocity")
                    bv.Velocity = Vector3.new(math.random(-50,50), math.random(20,80), math.random(-50,50))
                    bv.MaxForce = Vector3.new(1e5,1e5,1e5)
                    bv.Parent = part
                    game.Debris:AddItem(part,3)
                end
            end
        end
    elseif cmd == "freeze" then
        if humanoid then
            playerOriginalSpeed[alvoName] = humanoid.WalkSpeed
            humanoid.WalkSpeed = 0
        end
    elseif cmd == "unfreeze" then
        if humanoid then
            humanoid.WalkSpeed = playerOriginalSpeed[alvoName] or 16
        end
    elseif cmd == "jail" then
        if root then
            local pos = root.Position
            jaulas[alvoName] = {}
            local color = Color3.fromRGB(255,140,0)

            local function criarPart(cf,s)
                local p = Instance.new("Part")
                p.Anchored = true
                p.Size = s
                p.CFrame = cf
                p.Transparency = 0.5
                p.Color = color
                p.Parent = Workspace
                table.insert(jaulas[alvoName], p)
            end

            criarPart(CFrame.new(pos + Vector3.new(5,0,0)), Vector3.new(1,10,10))
            criarPart(CFrame.new(pos + Vector3.new(-5,0,0)), Vector3.new(1,10,10))
            criarPart(CFrame.new(pos + Vector3.new(0,0,5)), Vector3.new(10,10,1))
            criarPart(CFrame.new(pos + Vector3.new(0,0,-5)), Vector3.new(10,10,1))
            criarPart(CFrame.new(pos + Vector3.new(0,5,0)), Vector3.new(10,1,10))
            criarPart(CFrame.new(pos + Vector3.new(0,-5,0)), Vector3.new(10,1,10))

            jailConnections[alvoName] = RunService.Heartbeat:Connect(function()
                if root and (root.Position - pos).Magnitude > 5 then
                    root.CFrame = CFrame.new(pos)
                end
            end)
        end
    elseif cmd == "unjail" then
        if jaulas[alvoName] then
            for _, v in pairs(jaulas[alvoName]) do
                if v and v.Destroy then pcall(v.Destroy, v) end
            end
            jaulas[alvoName] = nil
        end
        if jailConnections[alvoName] then
            jailConnections[alvoName]:Disconnect()
            jailConnections[alvoName] = nil
        end
    elseif cmd == "verifique" then
        print("Comando verifique enviado localmente")
    end
end

--// Painel WindUI
local ok, WindUILib = pcall(function()
    return loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()
end)

if ok and WindUILib then
    local Window = WindUILib:CreateWindow({
        Title = "ðŸ¤´ Coquette Hub Admin",
        Icon = "star",
        Author = "by: Coquette Dev Team",
        Folder = "Coquette - Admins",
        Size = UDim2.fromOffset(580,460),
        Transparent = true,
        Resizable = false,
        SideBarWidth = 200,
        BackgroundImageTransparency = 0.42,
        HideSearchBar = true,
        ScrollBarEnabled = true,
    })

    -- Aba Scripts
    local TabComandos = Window:Tab({ Title = "Scripts", Icon = "terminal" })
    local Section = TabComandos:Section({ Title = "Admin", Icon = "user-cog", Opened = true })

    local function getHubPlayers()
        local t = {}
        for name,_ in pairs(UsersWithHub) do
            table.insert(t, name)
        end
        return t
    end

    local TargetName
    local Dropdown = Section:Dropdown({
        Title = "Selecionar Jogador",
        Values = getHubPlayers(),
        Value = "",
        Callback = function(opt) TargetName = opt end
    })

    Section:Button({
        Title = "Atualizar Lista",
        Desc = "Atualiza jogadores com hub",
        Callback = function()
            Dropdown:SetValues(getHubPlayers())
        end
    })

    local comandos = {"kick","kill","killplus","freeze","unfreeze","jail","unjail","verifique"}
    for _, cmd in ipairs(comandos) do
        Section:Button({
            Title = cmd,
            Desc = "Executa comando para jogador com hub",
            Callback = function()
                if TargetName then
                    HubComando(cmd, TargetName)
                else
                    warn("Selecione um jogador com hub primeiro!")
                end
            end
        })
    end

    -- Aba Tags
    local TabTags = Window:Tab({ Title = "Tags", Icon = "tag" })
    local SectionTags = TabTags:Section({ Title = "Atribuir Tag", Icon = "tags", Opened = true })

    local TagsList = {"DONO","SUBDONO"} -- agora pode escolher DONO ou SUBDONO manualmente
    local SelectedTag

    local DropdownAssignTag = SectionTags:Dropdown({
        Title = "Selecionar Tag",
        Values = TagsList,
        Value = "",
        Callback = function(opt) SelectedTag = opt end
    })

    SectionTags:Button({
        Title = "Atribuir Tag",
        Desc = "Define sua tag DONO ou SUBDONO",
        Callback = function()
            if SelectedTag then
                Tags[LocalPlayer.Name] = SelectedTag
                createSpecialTag(LocalPlayer)
                print("Sua tag "..SelectedTag.." aplicada localmente!")
            else
                warn("Selecione uma tag primeiro!")
            end
        end
    })
end

-- Som de carregamento local
local sound = Instance.new("Sound")
sound.SoundId = "rbxassetid://8486683243"
sound.Volume = 0.5
sound.PlayOnRemove = true
sound.Parent = Workspace
sound:Destroy()

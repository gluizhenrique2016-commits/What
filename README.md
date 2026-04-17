--[[
	Gusta Hub : Sintonia RP
	By Gusta
]]

local success, redzlib = pcall(function()
    return loadstring(game:HttpGet("https://raw.githubusercontent.com/minhdepzai-v/LibraryRobloc/refs/heads/main/RedzLibrary.lua"))()
end)

if not success or not redzlib then return end

local Window = redzlib:MakeWindow({
  Title = "Gusta Hub : Sintonia RP",
  SubTitle = "By Gusta",
  SaveFolder = "GustaHub_SintoniaRP"
})

Window:AddMinimizeButton({
    Button = { Image = "rbxassetid://71014873973869", BackgroundTransparency = 0 },
    Corner = { CornerRadius = UDim.new(35, 1) },
})

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local Config = {
    Fly = false, FlySpeed = 50,
    EspPlayer = false, EspSkeleton = false, EspLine = false,
    Aimbot = false, AimPart = "Head", WallCheck = false,
    TeamCheck = false, IgnoreDead = false,
    VehicleImpulseLoop = false, VehicleImpulsePower = 100, 
    VehicleFly = false, VehicleFlySpeed = 50,
    SelectedWeapon = ""
}

-- Lógica de ESP Nativo
local function createEsp(player)
    local folder = Instance.new("Folder")
    folder.Name = "GustaESP_" .. player.Name
    folder.Parent = game:GetService("CoreGui")

    local function update()
        if not folder.Parent then return end
        folder:ClearAllChildren()
        local char = player.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChild("Humanoid")

        if Config.EspPlayer and char and root and hum and hum.Health > 0 then
            if Config.EspLine then
                local line = Instance.new("Beam")
                local a0 = Instance.new("Attachment", LocalPlayer.Character:FindFirstChild("HumanoidRootPart") or root)
                local a1 = Instance.new("Attachment", root)
                line.Attachment0 = a0; line.Attachment1 = a1
                line.Width0 = 0.1; line.Width1 = 0.1; line.FaceCamera = true
                line.Color = ColorSequence.new(Color3.new(1,1,1))
                line.Parent = folder
            end
            if Config.EspSkeleton then
                for _, part in pairs(char:GetChildren()) do
                    if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                        local box = Instance.new("BoxHandleAdornment")
                        box.Size = part.Size; box.Adornee = part; box.AlwaysOnTop = true
                        box.ZIndex = 5; box.Transparency = 0.5; box.Color3 = Color3.new(1,1,1)
                        box.Parent = folder
                    end
                end
            end
        end
    end
    RunService.RenderStepped:Connect(update)
end

for _, p in pairs(Players:GetPlayers()) do if p ~= LocalPlayer then createEsp(p) end end
Players.PlayerAdded:Connect(function(p) if p ~= LocalPlayer then createEsp(p) end end)

local TabMain = Window:MakeTab({"Main", "home"})
local TabPlayer = Window:MakeTab({"Player", "user"})
local TabVehicle = Window:MakeTab({"Vehicle", "car"})
local TabVisual = Window:MakeTab({"Visual", "eye"})
local TabWeapons = Window:MakeTab({"Weapons", "sword"})

TabMain:AddDiscordInvite({ Name = "Gusta Hub", Invite = "https://discord.gg/cSXNFkg7d" })
TabMain:AddSection({"Views Player"})
local PlayerDropdown = TabMain:AddDropdown({
  Name = "Lista de Jogadores",
  Options = {"Atualize a lista..."},
  Default = "",
  Callback = function(Value) print("Selecionado: " .. Value) end
})
TabMain:AddButton({"Atualizar Lista", function()
    local list = {}
    for _, p in pairs(Players:GetPlayers()) do table.insert(list, p.Name) end
    PlayerDropdown:SetOptions(list)
end})

TabPlayer:AddSection({"Movimentação"})
TabPlayer:AddToggle({
    Name = "Fly (Voo)",
    Default = false,
    Callback = function(v)
        Config.Fly = v
        task.spawn(function()
            while Config.Fly do
                local char = LocalPlayer.Character
                if char and char:FindFirstChild("HumanoidRootPart") then
                    local root = char.HumanoidRootPart
                    local moveDir = char.Humanoid.MoveDirection
                    root.Velocity = (moveDir.Magnitude > 0 and (Camera.CFrame.LookVector * moveDir.Z + Camera.CFrame.RightVector * moveDir.X) * Config.FlySpeed or Vector3.new(0,0.1,0))
                end
                RunService.Heartbeat:Wait()
            end
        end)
    end
})
TabPlayer:AddSlider({ Name = "Velocidade do Voo", Min = 10, Max = 300, Default = 50, Callback = function(v) Config.FlySpeed = v end })

TabVehicle:AddSection({"Impulse Loop & Speed"})
TabVehicle:AddToggle({
    Name = "Impulse Vehicle (Loop)",
    Default = false,
    Callback = function(v)
        Config.VehicleImpulseLoop = v
        task.spawn(function()
            while Config.VehicleImpulseLoop do
                local seat = LocalPlayer.Character and LocalPlayer.Character.Humanoid.SeatPart
                if seat and seat:IsA("VehicleSeat") then seat.AssemblyLinearVelocity = seat.CFrame.LookVector * Config.VehicleImpulsePower end
                RunService.Heartbeat:Wait()
            end
        end)
    end
})
TabVehicle:AddSlider({ Name = "Força do Impulso", Min = 50, Max = 1000, Default = 100, Callback = function(v) Config.VehicleImpulsePower = v end })
TabVehicle:AddToggle({
    Name = "Vehicle Fly (Carro Voar)",
    Default = false,
    Callback = function(v)
        Config.VehicleFly = v
        task.spawn(function()
            while Config.VehicleFly do
                local seat = LocalPlayer.Character and LocalPlayer.Character.Humanoid.SeatPart
                if seat and seat:IsA("VehicleSeat") then
                    seat.AssemblyLinearVelocity = (Camera.CFrame.LookVector * seat.ThrottleFloat + Camera.CFrame.RightVector * seat.SteerFloat) * Config.VehicleFlySpeed
                    seat.AssemblyAngularVelocity = Vector3.new(0,0,0)
                end
                RunService.Heartbeat:Wait()
            end
        end)
    end
})
TabVehicle:AddSlider({ Name = "Velocidade do Voo (Carro)", Min = 10, Max = 300, Default = 50, Callback = function(v) Config.VehicleFlySpeed = v end })

TabVisual:AddSection({"ESP Jogadores"})
TabVisual:AddToggle({ Name = "Ativar ESP Player", Default = false, Callback = function(v) Config.EspPlayer = v end })
TabVisual:AddToggle({ Name = "Skeleton (Esqueleto)", Default = false, Callback = function(v) Config.EspSkeleton = v end })
TabVisual:AddToggle({ Name = "Line (Linha)", Default = false, Callback = function(v) Config.EspLine = v end })

TabWeapons:AddSection({"Armas & Aimbot"})
local weaponList = {"Glock", "AK-47", "M4A1", "Desert Eagle", "MP5", "Shotgun", "Faca"}
TabWeapons:AddDropdown({ Name = "Selecionar Arma", Options = weaponList, Default = "", Callback = function(v) Config.SelectedWeapon = v end })
TabWeapons:AddButton({"Pegar Arma Selecionada", function()
    if Config.SelectedWeapon ~= "" then
        local tool = game:GetService("ReplicatedStorage"):FindFirstChild(Config.SelectedWeapon, true) or game:GetService("Lighting"):FindFirstChild(Config.SelectedWeapon, true)
        if tool and tool:IsA("Tool") then tool:Clone().Parent = LocalPlayer.Backpack end
    end
end})
TabWeapons:AddToggle({ Name = "Aimbot", Default = false, Callback = function(v) Config.Aimbot = v end })
TabWeapons:AddDropdown({ Name = "Alvo", Options = {"Head", "Torso", "Foot"}, Default = "Head", Callback = function(v) Config.AimPart = (v == "Foot" and "LeftFoot" or v) end })
TabWeapons:AddToggle({ Name = "Wall Check", Default = false, Callback = function(v) Config.WallCheck = v end })
TabWeapons:AddToggle({ Name = "Team Check", Default = false, Callback = function(v) Config.TeamCheck = v end })
TabWeapons:AddToggle({ Name = "Ignorar Mortos", Default = false, Callback = function(v) Config.IgnoreDead = v end })

RunService.RenderStepped:Connect(function()
    if Config.Aimbot then
        local closest = nil; local maxDist = math.huge
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild(Config.AimPart) then
                if Config.TeamCheck and p.Team == LocalPlayer.Team then continue end
                local hum = p.Character:FindFirstChild("Humanoid")
                if Config.IgnoreDead and hum and hum.Health <= 0 then continue end
                local part = p.Character[Config.AimPart]
                local pos, onScreen = Camera:WorldToViewportPoint(part.Position)
                if onScreen then
                    local dist = (Vector2.new(pos.X, pos.Y) - Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)).Magnitude
                    if dist < maxDist then
                        if Config.WallCheck then
                            local ray = Ray.new(Camera.CFrame.Position, (part.Position - Camera.CFrame.Position).Unit * 500)
                            local hit = workspace:FindPartOnRayWithIgnoreList(ray, {LocalPlayer.Character})
                            if hit and hit:IsDescendantOf(p.Character) then closest = part; maxDist = dist end
                        else closest = part; maxDist = dist end
                    end
                end
            end
        end
        if closest then Camera.CFrame = CFrame.new(Camera.CFrame.Position, closest.Position) end
    end
end)

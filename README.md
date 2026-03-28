# Esp
No key
-- ESP Profesional mediante Highlights
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")

local function crearESP(player)
    player.CharacterAdded:Connect(function(char)
        -- Evitamos duplicados
        if char:FindFirstChild("SISTEMA_ESP") then return end
        
        local highlight = Instance.new("Highlight")
        highlight.Name = "SISTEMA_ESP"
        highlight.Adornee = char
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop -- Clave para ver tras paredes
        highlight.FillColor = Color3.fromRGB(255, 0, 0)
        highlight.FillTransparency = 0.5
        highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
        highlight.Parent = char
    end)
end

-- Aplicar a jugadores actuales
for _, v in pairs(Players:GetPlayers()) do
    if v ~= Players.LocalPlayer then
        crearESP(v)
    end
end

-- Aplicar a nuevos jugadores
Players.PlayerAdded:Connect(crearESP)

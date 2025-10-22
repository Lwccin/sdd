-- LocalScript (coloque em StarterPlayerScripts)
-- Teleporta o jogador para trás de cada jogador quando pressionar T (toggle)

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local hrp = character:WaitForChild("HumanoidRootPart")

local enabled = false
local speed = 10 -- ajuste a velocidade (maior = mais rápido, menor = mais devagar)
local behindDistance = 4 -- distância atrás do alvo

player.CharacterAdded:Connect(function(char)
    character = char
    hrp = character:WaitForChild("HumanoidRootPart")
end)

local function moveTowards(targetPos, targetLookPos)
    -- move suavemente o HRP em direção a targetPos mantendo orientação para targetLookPos
    while enabled and hrp and (hrp.Position - targetPos).Magnitude > 1 do
        local dt = RunService.Heartbeat:Wait()
        if not enabled then break end
        local dir = (targetPos - hrp.Position)
        if dir.Magnitude <= 0 then break end
        local step = math.clamp(speed * dt, 0, dir.Magnitude)
        local newPos = hrp.Position + dir.Unit * step
        hrp.CFrame = CFrame.new(newPos, targetLookPos)
    end
end

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.T then
        enabled = not enabled
        if enabled then
            spawn(function()
                while enabled and character and character.Parent do
                    for _, target in ipairs(Players:GetPlayers()) do
                        if not enabled then break end
                        if target ~= player and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
                            local targetHRP = target.Character.HumanoidRootPart
                            local behindCFrame = targetHRP.CFrame * CFrame.new(0, 0, -behindDistance)
                            local targetPos = behindCFrame.p
                            moveTowards(targetPos, targetHRP.Position)
                            wait(0.1)
                        end
                    end
                    wait(0.2)
                end
            end)
        end
    end
end)

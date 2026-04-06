-- Auto-Parry System für dein Spiel
local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

-- Ball finden
local ball = game.Workspace:WaitForChild("Ball")

-- Auto-Parry Loop
while true do
    wait(0.05)
    if ball and character then
        local distance = (ball.Position - humanoidRootPart.Position).Magnitude
        
        if distance < 5 then
            -- Parry-Aktion hier einfügen
            print("Parried!")
            -- z.B. Ball wegschießen, Animation spielen, etc.
        end
    end
end

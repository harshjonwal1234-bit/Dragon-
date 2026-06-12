# Dragon-
Dragon 
G.AutoEquipPermDragon = true

-- Automation Logic
function equipPermDragon()
    while _G.AutoEquipPermDragon do
        task.wait(1)
        local player = game.Players.LocalPlayer
        
        -- Check if you are already transformed or holding it
        if player.Character and not player.Character:FindFirstChild("Dragon") then
            -- Fires the game's built-in shop/inventory event to equip the item
            -- "Dragon" must be unlocked permanently on your account for this to succeed
            local shopEvent = game.ReplicatedStorage:FindFirstChild("Remotes") and game.ReplicatedStorage.Remotes:FindFirstChild("CommF_")
            if shopEvent then
                shopEvent:InvokeServer("BuyFruit", "Dragon", true) -- True tells the server to look for the permanent version
                break -- Stops the loop once equipped
            end
        end
    end
end

if _G.AutoEquipPermDragon then
    task.spawn(equipPermDragon)

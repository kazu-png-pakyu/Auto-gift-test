-- Auto Accept Gift GUI for Roblox
local player = game.Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Create ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AutoGiftGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- Create Main Frame
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 200, 0, 100)
mainFrame.Position = UDim2.new(0.5, -100, 0.1, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Parent = screenGui

-- Add UICorner for rounded corners
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = mainFrame

-- Create Title Label
local titleLabel = Instance.new("TextLabel")
titleLabel.Name = "Title"
titleLabel.Size = UDim2.new(1, 0, 0, 30)
titleLabel.Position = UDim2.new(0, 0, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "Auto Accept Gift"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextSize = 16
titleLabel.Font = Enum.Font.GothamBold
titleLabel.Parent = mainFrame

-- Create Toggle Button
local toggleButton = Instance.new("TextButton")
toggleButton.Name = "ToggleButton"
toggleButton.Size = UDim2.new(0, 150, 0, 40)
toggleButton.Position = UDim2.new(0.5, -75, 0, 45)
toggleButton.BackgroundColor3 = Color3.fromRGB(220, 50, 50)
toggleButton.Text = "OFF"
toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleButton.TextSize = 18
toggleButton.Font = Enum.Font.GothamBold
toggleButton.Parent = mainFrame

-- Add UICorner to button
local buttonCorner = Instance.new("UICorner")
buttonCorner.CornerRadius = UDim.new(0, 8)
buttonCorner.Parent = toggleButton

-- Auto Gift Variables
local autoGiftEnabled = false
local autoGiftConnection

-- Function to find and click gift notifications
local function autoAcceptGift()
    -- Search through all GUIs in PlayerGui
    for _, gui in pairs(playerGui:GetDescendants()) do
        if gui:IsA("Frame") or gui:IsA("ImageButton") or gui:IsA("TextButton") then
            -- Check for common gift-related names
            local name = gui.Name:lower()
            if name:find("gift") or name:find("claim") or name:find("collect") or name:find("reward") then
                -- Look for accept/claim buttons within this frame
                for _, child in pairs(gui:GetDescendants()) do
                    if child:IsA("TextButton") or child:IsA("ImageButton") then
                        local btnText = child.Text and child.Text:lower() or ""
                        local btnName = child.Name:lower()
                        
                        -- Check if it's an accept/claim button
                        if btnText:find("accept") or btnText:find("claim") or btnText:find("collect") or
                           btnName:find("accept") or btnName:find("claim") or btnName:find("collect") or 
                           btnName:find("yes") or btnName:find("ok") then
                            
                            -- Try to click the button
                            pcall(function()
                                -- Method 1: FireServer if it's a remote event
                                for _, connection in pairs(getconnections(child.MouseButton1Click)) do
                                    connection:Fire()
                                end
                                
                                -- Method 2: Simulate click
                                child.MouseButton1Click:Fire()
                            end)
                        end
                    end
                end
            end
        end
    end
    
    -- Also check CoreGui for system notifications
    pcall(function()
        local coreGui = game:GetService("CoreGui")
        for _, gui in pairs(coreGui:GetDescendants()) do
            if gui:IsA("TextButton") or gui:IsA("ImageButton") then
                local name = gui.Name:lower()
                local text = gui.Text and gui.Text:lower() or ""
                
                if (name:find("accept") or text:find("accept") or 
                    name:find("claim") or text:find("claim")) and
                   (name:find("gift") or text:find("gift")) then
                    
                    for _, connection in pairs(getconnections(gui.MouseButton1Click)) do
                        connection:Fire()
                    end
                end
            end
        end
    end)
end

-- Toggle Button Click Event
toggleButton.MouseButton1Click:Connect(function()
    autoGiftEnabled = not autoGiftEnabled
    
    if autoGiftEnabled then
        -- Enable auto gift
        toggleButton.Text = "ON"
        toggleButton.BackgroundColor3 = Color3.fromRGB(50, 220, 50)
        
        -- Start auto-clicking loop (checks every 0.5 seconds)
        autoGiftConnection = game:GetService("RunService").Heartbeat:Connect(function()
            wait(0.5) -- Delay to prevent performance issues
            autoAcceptGift()
        end)
        
        warn("Auto Accept Gift: ENABLED")
    else
        -- Disable auto gift
        toggleButton.Text = "OFF"
        toggleButton.BackgroundColor3 = Color3.fromRGB(220, 50, 50)
        
        -- Stop the loop
        if autoGiftConnection then
            autoGiftConnection:Disconnect()
            autoGiftConnection = nil
        end
        
        warn("Auto Accept Gift: DISABLED")
    end
end)

-- Add button hover effect
toggleButton.MouseEnter:Connect(function()
    toggleButton.BackgroundTransparency = 0.2
end)

toggleButton.MouseLeave:Connect(function()
    toggleButton.BackgroundTransparency = 0
end)

print("✅ Auto Accept Gift GUI loaded successfully!")
print("📦 Toggle the button to enable/disable auto-gift acceptance")

-- DIO's Time Stop Script
--
-- This script is a self-contained, client-side ability.
-- To use, simply execute it via a Roblox executor.
-- Press 'F' to stop and resume time.
-- Press 'V' to teleport.
--
----------------------------------------------------------------------------------------------------

-- Player Stuff --

local player = game:GetService("Players").LocalPlayer
local char = nil
local head = nil
local torso = nil
local root = nil
local humanoid = nil

local playerhealth = nil

local mouse = player:GetMouse()

----------------------------------------------------------------------------------------------------

-- General Stuff --

local tween = game:GetService("TweenService")
local lighting = game:GetService("Lighting")
local input = game:GetService("UserInputService")

local frozenobjectstable = {}

seconds = 10 -- You can change the length in which time is stopped for by modifying this number.

stoppedtime = false

-- Time Stop Effect

local timestopeffect = Instance.new("ColorCorrectionEffect")
timestopeffect.Parent = lighting
timestopeffect.Saturation = 0
timestopeffect.Contrast = 0
timestopeffect.Enabled = false -- Start disabled

-- Sphere Effect

local timestopsphere1 = Instance.new("Part")
timestopsphere1.Parent = workspace
timestopsphere1.Material = Enum.Material.ForceField
timestopsphere1.Size = Vector3.new(0, 0, 0)
timestopsphere1.Shape = Enum.PartType.Ball
timestopsphere1.CanCollide = false
timestopsphere1.Massless = true
timestopsphere1.Color = Color3.new(1, 1, 1)
timestopsphere1.CastShadow = false

local sphere1weld = Instance.new("Weld")
sphere1weld.Part0 = timestopsphere1
sphere1weld.Parent = timestopsphere1

local timestopsphere2 = Instance.new("Part")
timestopsphere2.Parent = workspace
timestopsphere2.Material = Enum.Material.ForceField
timestopsphere2.Size = Vector3.new(0, 0, 0)
timestopsphere2.Shape = Enum.PartType.Ball
timestopsphere2.CanCollide = false
timestopsphere2.Massless = true
timestopsphere2.Color = Color3.new(1, 1, 1)
timestopsphere2.CastShadow = false

local sphere2weld = Instance.new("Weld")
sphere2weld.Part0 = timestopsphere2
sphere2weld.Parent = timestopsphere2

local timestopsphere3 = Instance.new("Part")
timestopsphere3.Parent = workspace
timestopsphere3.Material = Enum.Material.ForceField
timestopsphere3.Size = Vector3.new(0, 0, 0)
timestopsphere3.Shape = Enum.PartType.Ball
timestopsphere3.CanCollide = false
timestopsphere3.Massless = true
timestopsphere3.Color = Color3.new(1, 1, 1)
timestopsphere3.CastShadow = false

local sphere3weld = Instance.new("Weld")
sphere3weld.Part0 = timestopsphere3
sphere3weld.Parent = timestopsphere3

-- Sounds

local timestopvoiceline = Instance.new("Sound")
timestopvoiceline.SoundId = "rbxassetid://7514417921"
timestopvoiceline.Volume = 5

local injuredtimestopvoiceline = Instance.new("Sound")
injuredtimestopvoiceline.SoundId = "rbxassetid://6043864223"
injuredtimestopvoiceline.Volume = 5

local tssfx = Instance.new("Sound")
tssfx.SoundId = "rbxassetid://5679636294"
tssfx.Volume = 5

local timeresumevoiceline = Instance.new("Sound")
timeresumevoiceline.SoundId = "rbxassetid://4329802996"
timeresumevoiceline.Volume = 5

local injuredtimeresumevoiceline = Instance.new("Sound")
injuredtimeresumevoiceline.SoundId = "rbxassetid://6043853981"
injuredtimeresumevoiceline.Volume = 5

local countervoiceline = Instance.new("Sound")
countervoiceline.SoundId = "rbxassetid://6675048510"
countervoiceline.Volume = 5

local countersfx = Instance.new("Sound")
countersfx.SoundId = "rbxassetid://4572672240"
countersfx.Volume = 4.5

local tsteleportsfx = Instance.new("Sound")
tsteleportsfx.SoundId = "rbxassetid://3077287610"
tsteleportsfx.Volume = 4.5

local clock = Instance.new("Sound", workspace)
clock.SoundId = "rbxassetid://4940109913"
clock.Volume = 4.5
clock.Looped = true

----------------------------------------------------------------------------------------------------

-- Main Script --

local function onCharacterAdded(newChar)
    char = newChar
    head = char:WaitForChild("Head")
    torso = char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso")
    root = char:WaitForChild("HumanoidRootPart")
    humanoid = char:WaitForChild("Humanoid")
    playerhealth = humanoid.Health

    -- Reparent the sounds and spheres to the new character parts
    timestopvoiceline.Parent = head
    injuredtimestopvoiceline.Parent = head
    tssfx.Parent = head
    timeresumevoiceline.Parent = head
    injuredtimeresumevoiceline.Parent = head
    countervoiceline.Parent = head
    countersfx.Parent = head
    tsteleportsfx.Parent = torso

    timestopsphere1.Parent = torso
    sphere1weld.Part1 = torso
    timestopsphere2.Parent = torso
    sphere2weld.Part1 = torso
    timestopsphere3.Parent = torso
    sphere3weld.Part1 = torso

    stoppedtime = false
    frozenobjectstable = {}
    timestopeffect.Enabled = false
end

onCharacterAdded(player.Character or player.CharacterAdded:Wait())
player.CharacterAdded:Connect(onCharacterAdded)

function timestop()
    if stoppedtime == true then return end
    if humanoid.Health < 50 then
        injuredtimestopvoiceline:Play()
        wait(1)
        tssfx:Play()
    elseif humanoid.Health > 50 then
        timestopvoiceline:Play()
        wait(1.6)
    end
    settings().Network.IncomingReplicationLag = math.huge
    for _, v in pairs(workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            -- Only freeze parts that are NOT part of the player's character
            if not v.Anchored and not v:IsDescendantOf(char) then
                v.Anchored = true
                table.insert(frozenobjectstable, v)
            end
        end
    end
    
    coroutine.resume(coroutine.create(function()
        coroutine.resume(coroutine.create(function()
            -- Enable the color correction and set saturation for a simple grayscale effect
            timestopeffect.Enabled = true
            timestopeffect.Saturation = -1
            timestopeffect.Contrast = 0

            -- Tweens for camera and sphere effects
            tween:Create(workspace.CurrentCamera, TweenInfo.new(1.5, Enum.EasingStyle.Exponential), {FieldOfView = 250}):Play();
            wait(1.7)
            tween:Create(workspace.CurrentCamera, TweenInfo.new(1, Enum.EasingStyle.Quart), {FieldOfView = 70}):Play();
        end))
        coroutine.resume(coroutine.create(function()
            for _ = 1, 65 do
                wait()
                local offset1 = math.random(-650, 650) / 700
                local offset2 = math.random(-650, 650) / 700
                local offset3 = math.random(-650, 650) / 700
                tween:Create(humanoid, TweenInfo.new(0.1), {CameraOffset = Vector3.new(offset1, offset2, offset3)}):Play();
            end
            tween:Create(humanoid, TweenInfo.new(0.1), {CameraOffset = Vector3.new(0, 0, 0)}):Play();
        end))
        coroutine.resume(coroutine.create(function()
            tween:Create(timestopsphere1, TweenInfo.new(1, Enum.EasingStyle.Quart, Enum.EasingDirection.Out, 0), {Size = Vector3.new(45, 45, 45)}):Play();
            tween:Create(timestopsphere2, TweenInfo.new(1.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out, 0), {Size = Vector3.new(40, 40, 40)}):Play();
            tween:Create(timestopsphere3, TweenInfo.new(1.7, Enum.EasingStyle.Quart, Enum.EasingDirection.Out, 0), {Size = Vector3.new(35, 35, 35)}):Play();
            wait(1.7)
            tween:Create(timestopsphere1, TweenInfo.new(1, Enum.EasingStyle.Quart, Enum.EasingDirection.Out, 0), {Size = Vector3.new(0, 0, 0)}):Play();
            tween:Create(timestopsphere2, TweenInfo.new(1, Enum.EasingStyle.Quart, Enum.EasingDirection.Out, 0), {Size = Vector3.new(0, 0, 0)}):Play();
            tween:Create(timestopsphere3, TweenInfo.new(1, Enum.EasingStyle.Quart, Enum.EasingDirection.Out, 0), {Size = Vector3.new(0, 0, 0)}):Play();
        end))
        coroutine.resume(coroutine.create(function()
            for _, v in pairs(workspace:GetDescendants()) do
                if v:IsA("ParticleEmitter") then
                    tween:Create(v, TweenInfo.new(3), {TimeScale = 0}):Play();
                end
            end
            for _, v in pairs(workspace:GetDescendants()) do
                if v:IsA("Fire") then
                    tween:Create(v, TweenInfo.new(3), {TimeScale = 0}):Play();
                end
            end
        end))
        coroutine.resume(coroutine.create(function()
            for _, v in pairs(workspace:GetDescendants()) do
                if v:IsA("Sound") then
                    if not v:IsDescendantOf(char) then
                        tween:Create(v, TweenInfo.new(2), {PlaybackSpeed = 0}):Play();
                    end
                end
            end
        end))
    end))
    stoppedtime = true
end

function timeresume()
    if stoppedtime == false then return end
    if humanoid.Health < 50 then
        injuredtimeresumevoiceline:Play()
        wait(0.6)
    elseif humanoid.Health > 50 then
        timeresumevoiceline:Play()
        wait(0.9)
    end
    settings().Network.IncomingReplicationLag = 0
    for _, v in pairs(frozenobjectstable) do
        if v:IsA("BasePart") then
            v.Anchored = false
        end
    end
    frozenobjectstable = {}
    coroutine.resume(coroutine.create(function()
        for _, v in pairs(workspace:GetDescendants()) do
            if v:IsA("ParticleEmitter") then
                tween:Create(v, TweenInfo.new(3), {TimeScale = 1}):Play();
            end
        end
        for _, v in pairs(workspace:GetDescendants()) do
            if v:IsA("Fire") then
                tween:Create(v, TweenInfo.new(3), {TimeScale = 1}):Play();
            end
        end
    end))
    coroutine.resume(coroutine.create(function()
        for _, v in pairs(workspace:GetDescendants()) do
            if v:IsA("Sound") then
                if not v:IsDescendantOf(char) then
                    tween:Create(v, TweenInfo.new(2), {PlaybackSpeed = 1}):Play();
                end
            end
        end
    end))
    -- Simply disable the color effect to return to normal colors
    timestopeffect.Enabled = false
    stoppedtime = false
end

function tsteleport()
    if stoppedtime == true then return end
    tsteleportsfx:Play()
    root.CFrame = CFrame.new(mouse.Hit.p.X, mouse.Hit.p.Y, mouse.Hit.p.Z)
end

--[[function counter()
    countervoiceline:Play()
    wait(0.6)
    humanoid.HealthChanged:Connect(function(health)
        if playerhealth > 100 then
            countersfx:Play()
            root.CFrame = root.CFrame + root.CFrame.lookVector * -20
        elseif health == playerhealth then return end
    end)
end]]--

mouse.KeyDown:Connect(function(key)
    if key == "f" and stoppedtime == false then
        timestop()
    elseif key == "f" and stoppedtime == true then
        timeresume()
    end
    if key == "v" and stoppedtime == false then
        tsteleport()
    end
end)

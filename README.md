-- KN SCRIPTS | AIMBOT (LEGIT + RAGE) | ESP FIXO | FLY
repeat task.wait() until game:IsLoaded()

-- SERVICES
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local Camera = workspace.CurrentCamera
local LP = Players.LocalPlayer

-- CLEAN GUI
pcall(function()
    if CoreGui:FindFirstChild("Kn scripts") then
        CoreGui["Kn scripts"]:Destroy()
    end
end)

-- GUI
local SG = Instance.new("ScreenGui", CoreGui)
SG.Name = "Kn scripts"
SG.ResetOnSpawn = false

local Main = Instance.new("Frame", SG)
Main.Size = UDim2.new(0,520,0,330)
Main.Position = UDim2.new(0.5,-260,0.5,-165)
Main.BackgroundColor3 = Color3.fromRGB(14,14,20)
Main.Active = true
Main.Draggable = true
Main.BorderSizePixel = 0
Instance.new("UICorner", Main).CornerRadius = UDim.new(0,12)

local Top = Instance.new("TextLabel", Main)
Top.Size = UDim2.new(1,0,0,42)
Top.BackgroundColor3 = Color3.fromRGB(20,20,30)
Top.Text = "KN SCRIPTS"
Top.TextColor3 = Color3.fromRGB(170,85,255)
Top.Font = Enum.Font.GothamBold
Top.TextSize = 18

-- TABS
local Tabs = Instance.new("Frame", Main)
Tabs.Position = UDim2.new(0,0,0,42)
Tabs.Size = UDim2.new(0,130,1,-42)
Tabs.BackgroundColor3 = Color3.fromRGB(18,18,26)

local Pages = Instance.new("Frame", Main)
Pages.Position = UDim2.new(0,130,0,42)
Pages.Size = UDim2.new(1,-130,1,-42)
Pages.BackgroundTransparency = 1

local function newPage()
    local p = Instance.new("Frame", Pages)
    p.Size = UDim2.new(1,0,1,0)
    p.Visible = false
    p.BackgroundTransparency = 1
    return p
end

local AimbotPage = newPage()
local ESPPage = newPage()
local FlyPage = newPage()
AimbotPage.Visible = true

local function tab(text,y,page)
    local b = Instance.new("TextButton", Tabs)
    b.Size = UDim2.new(1,-12,0,40)
    b.Position = UDim2.new(0,6,0,y)
    b.Text = text
    b.Font = Enum.Font.GothamBold
    b.TextSize = 14
    b.TextColor3 = Color3.new(1,1,1)
    b.BackgroundColor3 = Color3.fromRGB(30,30,44)
    Instance.new("UICorner", b).CornerRadius = UDim.new(0,10)
    b.MouseButton1Click:Connect(function()
        for _,v in ipairs(Pages:GetChildren()) do v.Visible=false end
        page.Visible=true
    end)
end

tab("AIMBOT",10,AimbotPage)
tab("ESP",60,ESPPage)
tab("FLY",110,FlyPage)

-- STATES
local HoldingMouse2=false
local AimbotLegit=false
local AimbotRage=false
local ESPOn=false
local FlyOn=false

-- CONFIG
local FOV=85
local LegitSmooth=0.08
local RageSmooth=0.35

-- FOV CIRCLE
local FOVCircle=Drawing.new("Circle")
FOVCircle.NumSides=100
FOVCircle.Thickness=2
FOVCircle.Filled=false
FOVCircle.Color=Color3.fromRGB(170,85,255)

RunService.RenderStepped:Connect(function()
    FOVCircle.Position=UIS:GetMouseLocation()
    FOVCircle.Radius=FOV
    FOVCircle.Visible=(AimbotLegit or AimbotRage) and HoldingMouse2
end)

-- AIMBOT
local function getTarget()
    local closest,dist=nil,(AimbotLegit and FOV or math.huge)
    for _,p in ipairs(Players:GetPlayers()) do
        if p~=LP and p.Character and p.Character:FindFirstChild("Head") then
            local pos,on=Camera:WorldToViewportPoint(p.Character.Head.Position)
            if on then
                local mag=(Vector2.new(pos.X,pos.Y)-UIS:GetMouseLocation()).Magnitude
                if mag<dist then
                    dist=mag
                    closest=p
                end
            end
        end
    end
    return closest
end

RunService.RenderStepped:Connect(function()
    if not HoldingMouse2 then return end
    local t=getTarget()
    if not t then return end
    local camCF=Camera.CFrame
    local targetCF=CFrame.new(camCF.Position,t.Character.Head.Position)
    if AimbotLegit then
        Camera.CFrame=camCF:Lerp(targetCF,LegitSmooth)
    elseif AimbotRage then
        Camera.CFrame=camCF:Lerp(targetCF,RageSmooth)
    end
end)

-- ESP FIXO (NÃO SOME AO MORRER)
local ESPs={}

local function createESP(p)
    if ESPs[p] then return end
    if not p.Character or not p.Character:FindFirstChild("HumanoidRootPart") then return end

    local bb=Instance.new("BillboardGui")
    bb.Name="KN_ESP"
    bb.Size=UDim2.new(0,100,0,24)
    bb.AlwaysOnTop=true
    bb.Adornee=p.Character.HumanoidRootPart
    bb.Parent=CoreGui

    local tl=Instance.new("TextLabel",bb)
    tl.Size=UDim2.new(1,0,1,0)
    tl.BackgroundTransparency=1
    tl.Text=p.Name
    tl.TextColor3=Color3.fromRGB(255,0,0)
    tl.Font=Enum.Font.GothamBold
    tl.TextSize=14

    ESPs[p]=bb
end

local function clearESP()
    for _,v in pairs(ESPs) do v:Destroy() end
    ESPs={}
end

RunService.RenderStepped:Connect(function()
    if ESPOn then
        for _,p in ipairs(Players:GetPlayers()) do
            if p~=LP then
                createESP(p)
            end
        end
    else
        clearESP()
    end
end)

for _,p in ipairs(Players:GetPlayers()) do
    p.CharacterAdded:Connect(function()
        if ESPOn then
            task.wait(1)
            createESP(p)
        end
    end)
end

-- FLY
local BV,BG
RunService.RenderStepped:Connect(function()
    if FlyOn and BV and BG then
        local cam=Camera.CFrame
        BG.CFrame=cam
        local mv=Vector3.zero
        if UIS:IsKeyDown(Enum.KeyCode.W) then mv+=cam.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.S) then mv-=cam.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.A) then mv-=cam.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.D) then mv+=cam.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.Space) then mv+=cam.UpVector end
        BV.Velocity=mv*55
    end
end)

-- INPUT
UIS.InputBegan:Connect(function(i,g)
    if g then return end
    if i.UserInputType==Enum.UserInputType.MouseButton2 then
        HoldingMouse2=true
    elseif i.KeyCode==Enum.KeyCode.RightControl then
        Main.Visible=not Main.Visible
    end
end)

UIS.InputEnded:Connect(function(i)
    if i.UserInputType==Enum.UserInputType.MouseButton2 then
        HoldingMouse2=false
    end
end)

-- BUTTONS
local function button(parent,text,y,cb)
    local b=Instance.new("TextButton",parent)
    b.Size=UDim2.new(0,230,0,42)
    b.Position=UDim2.new(0,20,0,y)
    b.Text=text.." : OFF"
    b.Font=Enum.Font.GothamBold
    b.TextSize=14
    b.TextColor3=Color3.new(1,1,1)
    b.BackgroundColor3=Color3.fromRGB(30,30,44)
    Instance.new("UICorner",b).CornerRadius=UDim.new(0,10)
    local on=false
    b.MouseButton1Click:Connect(function()
        on=not on
        b.Text=text.." : "..(on and "ON" or "OFF")
        cb(on)
    end)
end

button(AimbotPage,"AIMBOT LEGIT",20,function(v)
    AimbotLegit=v
    if v then AimbotRage=false end
end)

button(AimbotPage,"AIMBOT RAGE",75,function(v)
    AimbotRage=v
    if v then AimbotLegit=false end
end)

button(ESPPage,"ESP NAME",20,function(v)
    ESPOn=v
end)

button(FlyPage,"FLY",20,function(v)
    FlyOn=v
    if v then
        local hrp=LP.Character:WaitForChild("HumanoidRootPart")
        BV=Instance.new("BodyVelocity",hrp)
        BG=Instance.new("BodyGyro",hrp)
        BV.MaxForce=Vector3.new(9e9,9e9,9e9)
        BG.MaxTorque=Vector3.new(9e9,9e9,9e9)
    else
        if BV then BV:Destroy() end
        if BG then BG:Destroy() end
    end
end)

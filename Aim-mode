-- WERTIME-AIM | simple aimbot + menu
local p=game.Players.LocalPlayer
local cam=workspace.CurrentCamera
local rs=game:GetService("RunService")
local m=p:GetMouse()

-- GUI
local sg=Instance.new("ScreenGui",p.PlayerGui)
sg.ResetOnSpawn=false
local f=Instance.new("Frame",sg)
f.Size=UDim2.new(0,220,0,80)
f.Position=UDim2.new(0.4,0,0.4,0)
f.BackgroundColor3=Color3.fromRGB(20,20,20)
f.Active=true; f.Draggable=true
Instance.new("UICorner",f).CornerRadius=UDim.new(0,14)

-- viền đỏ đen nhấp nháy nhanh
task.spawn(function()
	while true do
		f.BorderSizePixel=2
		f.BorderColor3=Color3.fromRGB(200,0,0)
		task.wait(0.04)
		f.BorderColor3=Color3.fromRGB(0,0,0)
		task.wait(0.04)
	end
end)

-- title
local t=Instance.new("TextLabel",f)
t.Size=UDim2.new(1,0,0,25)
t.BackgroundTransparency=1
t.Text="WERTIME-AIM"
t.TextColor3=Color3.fromRGB(255,0,0)
t.Font=Enum.Font.SourceSansBold
t.TextSize=16

-- button
local b=Instance.new("TextButton",f)
b.Position=UDim2.new(0.05,0,0.45,0)
b.Size=UDim2.new(0.75,0,0,30)
b.Text="AIM MODE: OFF"
b.Font=Enum.Font.SourceSansBold
b.TextSize=14
b.BackgroundColor3=Color3.fromRGB(40,40,40)
b.TextColor3=Color3.fromRGB(255,0,0)
Instance.new("UICorner",b).CornerRadius=UDim.new(0,10)

-- dot
local d=Instance.new("Frame",f)
d.Size=UDim2.new(0,14,0,14)
d.Position=UDim2.new(0.85,0,0.52,0)
d.BackgroundColor3=Color3.fromRGB(255,0,0)
Instance.new("UICorner",d).CornerRadius=UDim.new(1,0)

local on=false
b.MouseButton1Click:Connect(function()
	on=not on
	b.Text=on and "AIM MODE: ON" or "AIM MODE: OFF"
	b.TextColor3=on and Color3.fromRGB(0,255,0) or Color3.fromRGB(255,0,0)
	d.BackgroundColor3=on and Color3.fromRGB(0,255,0) or Color3.fromRGB(255,0,0)
end)

-- aimbot
local function getTarget()
	local c,dist=nil,math.huge
	for _,v in pairs(game.Players:GetPlayers()) do
		if v~=p and v.Character and v.Character:FindFirstChild("Head") then
			local pos,ok=cam:WorldToViewportPoint(v.Character.Head.Position)
			if ok then
				local d2=(Vector2.new(pos.X,pos.Y)-Vector2.new(m.X,m.Y)).Magnitude
				if d2<dist then
					dist=d2; c=v.Character.Head
				end
			end
		end
	end
	return c
end

rs.RenderStepped:Connect(function()
	if on then
		local tg=getTarget()
		if tg then
			cam.CFrame=CFrame.new(cam.CFrame.Position,tg.Position)
		end
	end
end)

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local CoreGui = game:GetService("CoreGui")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local SECRET_HASH = "9f8011237001f350b28488e1694f4f348e3e8e790757317772e0931568202517"
local SITE_LINK = "https://3000-idhxkizdn8zgl6ynl4z25.e2b.app"

if CoreGui:FindFirstChild("Stellar_MM2_Main") then CoreGui.Stellar_MM2_Main:Destroy() end

local sg = Instance.new("ScreenGui", CoreGui) sg.Name = "Stellar_MM2_Main"
local mf = Instance.new("Frame", sg) mf.Size = UDim2.new(0, 420, 0, 320) mf.Position = UDim2.new(0.35, 0, 0.3, 0) mf.BackgroundColor3 = Color3.fromRGB(20,20,25) mf.Active = true mf.Draggable = true

local authPage = Instance.new("Frame", mf) authPage.Size = UDim2.new(1,0,1,0) authPage.BackgroundTransparency = 1
local keyBox = Instance.new("TextBox", authPage) keyBox.Size = UDim2.new(0, 240, 0, 40) keyBox.Position = UDim2.new(0.5, -120, 0.35, 0) keyBox.PlaceholderText = "Введите ключ (wery)..." keyBox.BackgroundColor3 = Color3.fromRGB(30,30,38) keyBox.TextColor3 = Color3.fromRGB(255,255,255)

local statusLbl = Instance.new("TextLabel", authPage) statusLbl.Size = UDim2.new(1,0,0,30) statusLbl.Position = UDim2.new(0,0,0.55,0) statusLbl.Text = "Требуется ключ доступа" statusLbl.TextColor3 = Color3.fromRGB(255,200,50) statusLbl.BackgroundTransparency = 1

local cheatPage = Instance.new("Frame", mf) cheatPage.Size = UDim2.new(1,0,1,0) cheatPage.BackgroundTransparency = 1 cheatPage.Visible = false
local title = Instance.new("TextLabel", cheatPage) title.Size = UDim2.new(1,0,0,40) title.Text = "★ STELLAR HUB MM2 ★" title.TextColor3 = Color3.fromRGB(255,215,0) title.BackgroundColor3 = Color3.fromRGB(15,15,20) title.Font = Enum.Font.SourceSansBold

local noclipOn = false
local noclipBtn = Instance.new("TextButton", cheatPage) noclipBtn.Size = UDim2.new(0, 380, 0, 35) noclipBtn.Position = UDim2.new(0.05, 0, 0.25, 0) noclipBtn.Text = "Сквозь стены: ВЫКЛ" noclipBtn.BackgroundColor3 = Color3.fromRGB(35,35,45) noclipBtn.TextColor3 = Color3.fromRGB(255,255,255)

noclipBtn.MouseButton1Click:Connect(function()
    noclipOn = not noclipOn
    noclipBtn.Text = "Сквозь стены: " .. (noclipOn and "ВКЛ" or "ВЫКЛ")
    noclipBtn.TextColor3 = noclipOn and Color3.fromRGB(70,255,70) or Color3.fromRGB(255,255,255)
end)

keyBox.FocusLost:Connect(function(enter)
    if enter then
        if keyBox.Text == "wery" then
            statusLbl.Text = "УСПЕШНО!"
            statusLbl.TextColor3 = Color3.fromRGB(70,255,70)
            task.wait(0.3)
            authPage.Visible = false
            cheatPage.Visible = true
        else
            statusLbl.Text = "НЕВЕРНЫЙ КЛЮЧ!"
            statusLbl.TextColor3 = Color3.fromRGB(255,70,70)
        end
    end
end)

RunService.Stepped:Connect(function()
    if noclipOn and LocalPlayer.Character then
        for _, p in pairs(LocalPlayer.Character:GetDescendants()) do
            if p:IsA("BasePart") then p.CanCollide = false end
        end
    end
end)

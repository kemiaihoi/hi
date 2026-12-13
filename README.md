
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local TweenService = game:GetService("TweenService")

local gui = Instance.new("ScreenGui")
gui.Name = "AxolotDrawMe"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local function corner(obj, radius)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, radius)
    c.Parent = obj
end

local function stroke(obj, color, thickness)
    local s = Instance.new("UIStroke")
    s.Color = color
    s.Thickness = thickness
    s.Parent = obj
end

-- MAIN GUI
local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(350, 285)
main.Position = UDim2.new(0, 12, 0, 65)
main.BackgroundColor3 = Color3.fromRGB(12,12,12)
main.BorderSizePixel = 0
main.Visible = false
main.Active = true
main.Draggable = true
main.Parent = gui
corner(main, 15)
stroke(main, Color3.fromRGB(230,230,230), 2)

-- TITLE
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,42)
title.BackgroundTransparency = 1
title.Text = "AXOLOT_100!?"
title.TextColor3 = Color3.new(1,1,1)
title.TextSize = 25
title.Font = Enum.Font.GothamBlack
title.Parent = main
stroke(title, Color3.fromRGB(80,80,80), 1)

-- DRAWING VIEW
local canvas = Instance.new("ScrollingFrame")
canvas.Position = UDim2.fromOffset(10,48)
canvas.Size = UDim2.fromOffset(330,175)
canvas.BackgroundColor3 = Color3.fromRGB(240,240,240)
canvas.BorderSizePixel = 0
canvas.ScrollBarThickness = 5
canvas.ScrollingDirection = Enum.ScrollingDirection.Y
canvas.CanvasSize = UDim2.fromOffset(330,560)
canvas.Parent = main
corner(canvas, 8)

local area = Instance.new("Frame")
area.Size = UDim2.fromOffset(330,560)
area.BackgroundTransparency = 1
area.Parent = canvas

-- DRAW MATHEMATICS
local function rect(x,y,w,h,color,r)
    local f = Instance.new("Frame")
    f.Position = UDim2.fromOffset(x,y)
    f.Size = UDim2.fromOffset(w,h)
    f.BackgroundColor3 = color
    f.BorderSizePixel = 0
    f.Parent = area
    if r then corner(f,r) end
    return f
end

local function ellipse(x,y,w,h,color)
    local f = rect(x,y,w,h,color)
    corner(f,100)
    return f
end

local function line(x1,y1,x2,y2,color,thick)
    local dx = x2-x1
    local dy = y2-y1
    local f = Instance.new("Frame")
    f.AnchorPoint = Vector2.new(0,0.5)
    f.Position = UDim2.fromOffset(x1,y1)
    f.Size = UDim2.fromOffset(
        math.sqrt(dx*dx+dy*dy), thick or 2
    )
    f.Rotation = math.deg(math.atan2(dy,dx))
    f.BackgroundColor3 = color
    f.BorderSizePixel = 0
    f.Parent = area
    corner(f,3)
end

local function bezier(p0,p1,p2,p3,color,thick)
    local last = p0
    for i=1,35 do
        local t=i/35
        local u=1-t
        local x=u^3*p0[1]+3*u^2*t*p1[1]
            +3*u*t^2*p2[1]+t^3*p3[1]
        local y=u^3*p0[2]+3*u^2*t*p1[2]
            +3*u*t^2*p2[2]+t^3*p3[2]
        line(last[1],last[2],x,y,color,thick)
        last={x,y}
    end
end

local function drawPortrait()
    area:ClearAllChildren()

    local black = Color3.fromRGB(35,32,29)
    local skin = Color3.fromRGB(225,190,157)
    local white = Color3.fromRGB(230,225,210)
    local gray = Color3.fromRGB(190,185,175)
    local beard = Color3.fromRGB(205,195,180)
    local shirt = Color3.fromRGB(220,211,190)

    -- Background
    rect(0,0,330,560,Color3.fromRGB(226,229,215))

    -- Green background foliage
    for i=1,22 do
        local x=math.random(0,310)
        local y=math.random(0,170)
        ellipse(x,y,math.random(12,35),
            math.random(10,25),
            Color3.fromRGB(75,95,67))
    end

    -- Chair
    line(250,300,315,535,Color3.fromRGB(115,75,48),9)
    line(225,295,330,300,Color3.fromRGB(115,75,48),8)

    -- Body
    ellipse(55,300,220,210,shirt)

    -- Neck
    rect(130,260,65,65,skin,15)

    -- Head
    ellipse(105,85,125,165,skin)

    -- Ears
    ellipse(95,155,25,40,skin)
    ellipse(215,155,25,40,skin)

    -- Hair
    ellipse(108,75,120,38,gray)
    ellipse(105,85,25,55,gray)
    ellipse(210,85,22,55,gray)

    -- Hair details
    for i=1,7 do
        bezier(
            {115+i*12,100},
            {110+i*12,55},
            {145+i*10,45},
            {155+i*10,95},
            Color3.fromRGB(155,150,140),3
        )
    end

    -- Eyebrows
    bezier({130,155},{140,148},{150,150},{155,155},black,3)
    bezier({180,155},{190,148},{200,150},{207,155},black,3)

    -- Eyes
    ellipse(143,163,7,9,black)
    ellipse(188,163,7,9,black)

    -- Nose
    bezier({168,165},{160,185},{160,195},{173,195},gray,3)

    -- Mustache
    bezier({165,205},{145,195},{135,208},{125,213},gray,6)
    bezier({170,205},{190,195},{202,208},{213,213},gray,6)

    -- Beard
    bezier({125,215},{130,260},{155,275},{170,282},beard,5)
    bezier({170,282},{195,275},{215,250},{213,215},beard,5)

    for i=1,8 do
        line(150+i*5,225,150+i*5,255,
            Color3.fromRGB(180,170,155),1)
    end

    -- Mouth
    bezier({150,210},{160,218},{180,218},{190,210},
        black,2)

    -- Shirt collar
    bezier({125,285},{140,310},{155,315},{170,320},
        gray,3)
    bezier({170,320},{185,315},{200,300},{210,285},
        gray,3)

    -- Shirt pockets
    rect(90,355,55,55,Color3.fromRGB(205,196,175),2)
    rect(190,355,55,55,Color3.fromRGB(205,196,175),2)

    line(90,355,145,355,gray,2)
    line(190,355,245,355,gray,2)

    -- Buttons
    for i=1,3 do
        ellipse(164,340+i*40,8,8,
            Color3.fromRGB(120,100,75))
    end

    -- Arms
    bezier({75,330},{45,365},{65,420},{115,445},
        shirt,22)
    bezier({240,330},{270,365},{245,410},{205,445},
        shirt,22)

    -- Hands
    ellipse(105,425,48,30,skin)
    ellipse(190,425,48,30,skin)

    -- Sleeve details
    line(65,390,105,410,gray,3)
    line(220,410,265,390,gray,3)

    -- Decorative portrait border
    line(10,10,320,10,Color3.fromRGB(150,145,130),2)
    line(10,10,10,545,Color3.fromRGB(150,145,130),2)
    line(320,10,320,545,Color3.fromRGB(150,145,130),2)
    line(10,545,320,545,Color3.fromRGB(150,145,130),2)
end

-- DRAW BUTTON
local draw = Instance.new("TextButton")
draw.Size = UDim2.fromOffset(130,38)
draw.Position = UDim2.new(0.5,-65,0,237)
draw.BackgroundColor3 = Color3.fromRGB(35,35,35)
draw.Text = "DRAW"
draw.TextColor3 = Color3.new(1,1,1)
draw.Font = Enum.Font.GothamBlack
draw.TextSize = 20
draw.Parent = main
corner(draw,10)
stroke(draw,Color3.fromRGB(220,220,220),2)

draw.Activated:Connect(function()
    draw.Text = "DRAWING..."
    drawPortrait()
    draw.Text = "DRAW"
    canvas.CanvasPosition = Vector2.new(0,0)
end)

-- FLOATING TOGGLE
local toggle = Instance.new("TextButton")
toggle.Size = UDim2.fromOffset(48,48)
toggle.Position = UDim2.fromOffset(12,12)
toggle.BackgroundColor3 = Color3.fromRGB(10,10,10)
toggle.Text = "A"
toggle.TextColor3 = Color3.new(1,1,1)
toggle.Font = Enum.Font.GothamBlack
toggle.TextSize = 25
toggle.Parent = gui
toggle.ZIndex = 10
corner(toggle,13)
stroke(toggle,Color3.new(1,1,1),2)

toggle.Activated:Connect(function()
    main.Visible = not main.Visible
end)


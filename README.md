--!nocheck
local ASSET = "rbxassetid://0"
local HAS = ASSET ~= "rbxassetid://0"
local DECAL = "rbxthumb://type=Asset&id=11176073582&w=420&h=420"
local KEYS = {["FANTASY-V1"] = true}
local KEY_LINK = "https://example.com/access"

local Players, UIS = game:GetService("Players"), game:GetService("UserInputService")
local TS, RS = game:GetService("TweenService"), game:GetService("RunService")
local Lighting, Stats = game:GetService("Lighting"), game:GetService("Stats")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local HEAD = "rbxthumb://type=AvatarHeadShot&id=" .. player.UserId .. "&w=150&h=150"

local rgb, hex, dim = Color3.fromRGB, Color3.fromHex, UDim2.fromOffset
local WHITE, MUTED, BG, CARD = rgb(246,246,255), rgb(188,184,234), hex("0E0A22"), hex("251C52")
local ACCENT = hex("7C5CFF")
local BOLD, MED, BLACK = Enum.Font.GothamBold, Enum.Font.GothamMedium, Enum.Font.GothamBlack

if playerGui:FindFirstChild("FantasyUI2") then playerGui.FantasyUI2:Destroy() end
local connections, themed = {}, {}
local StarterGui, GuiService = game:GetService("StarterGui"), game:GetService("GuiService")
local coreWas = {}
for _, n in {"PlayerList", "Chat", "Backpack", "Health", "EmotesMenu"} do
	pcall(function() coreWas[n] = StarterGui:GetCoreGuiEnabled(Enum.CoreGuiType[n]) end)
end
local function core(show)
	for n, was in coreWas do
		pcall(function() StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType[n], show and was) end)
	end
	pcall(function() GuiService.TouchControlsEnabled = show end)
end
local function connect(s, f) local c = s:Connect(f) table.insert(connections, c) return c end
local function theme(f) table.insert(themed, f) f() end

local function new(class, props, parent)
	local o = Instance.new(class)
	for k, v in props do o[k] = v end
	o.Parent = parent
	return o
end
local gui = new("ScreenGui", {Name = "FantasyUI2", ResetOnSpawn = false, IgnoreGuiInset = true,
	DisplayOrder = 50, ZIndexBehavior = Enum.ZIndexBehavior.Sibling}, playerGui)

local function tween(o, t, p, style)
	local tw = TS:Create(o, TweenInfo.new(t, style or Enum.EasingStyle.Quint), p)
	tw:Play()
	return tw
end
local function gloss(o, low)
	new("UIGradient", {Rotation = 90, Color = ColorSequence.new(rgb(255,255,255), low or rgb(155,125,140))}, o)
end
local function corner(o, r) new("UICorner", {CornerRadius = UDim.new(0, r or 10)}, o) end
local function stroke(o, color, trans, thick)
	return new("UIStroke", {Color = color or WHITE, Transparency = trans or 0.88, Thickness = thick or 1,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border}, o)
end
local function box(parent, x, y, w, h, color, trans, r)
	local f = new("Frame", {Position = dim(x, y), Size = dim(w, h), BackgroundColor3 = color or CARD,
		BackgroundTransparency = trans or 0, BorderSizePixel = 0}, parent)
	corner(f, r)
	return f
end
local function label(parent, text, x, y, w, h, size, color, font, center)
	return new("TextLabel", {Position = dim(x, y), Size = dim(w, h), BackgroundTransparency = 1, Text = text,
		TextSize = size or 12, TextColor3 = color or WHITE, Font = font or MED,
		TextTruncate = Enum.TextTruncate.AtEnd,
		TextXAlignment = center and Enum.TextXAlignment.Center or Enum.TextXAlignment.Left}, parent)
end
local function button(parent, text, x, y, w, h, fn, color)
	local b = new("TextButton", {Position = dim(x, y), Size = dim(w, h), Text = text, Font = BOLD, TextSize = 13,
		TextColor3 = WHITE, BackgroundColor3 = color or CARD, AutoButtonColor = false, BorderSizePixel = 0}, parent)
	corner(b, 9)
	stroke(b, WHITE, 0.75)
	gloss(b, rgb(220,200,210))
	local s = new("UIScale", {}, b)
	connect(b.MouseEnter, function() tween(s, 0.2, {Scale = 1.04}) end)
	connect(b.MouseLeave, function() tween(s, 0.2, {Scale = 1}) end)
	connect(b.MouseButton1Down, function() tween(s, 0.08, {Scale = 0.95}) end)
	connect(b.MouseButton1Up, function() tween(s, 0.2, {Scale = 1}) end)
	if fn then connect(b.Activated, fn) end
	return b
end
local ICON = {home=10723407389, user=10747373176, eye=10723346959, settings=10734950309,
	bell=10709775704, search=10734943674, minus=10734896206, x=10747384394, left=10709797151,
	right=10709797382, flame=10723376114, snow=10734964600, activity=10709752035, rocket=10734934585,
	mute=10747375880, wifi=10747382504, cpu=10709813383, users=10747373426, hash=10723405975,
	clock=10709805144, monitor=10734896881, sun=10734974297, camera=10709789686, palette=10734910430,
	power=10734930466, alert=10709753149, calendar=10709789505, server=10734949856, keyboard=10723416765,
	key=10723416652, lock=10723434711, check=10709790644, loader=10723433935, eyeoff=10723346871,
	copy=10709812159, shield=10734951367, bars=10723434711, prison=10723434711, combat=10723405975}
local function icon(parent, name, x, y, size, color)
	local id = ICON[name] or ICON.bars or ICON.home
	return new("ImageLabel", {Position = dim(x, y), Size = dim(size, size), BackgroundTransparency = 1,
		Image = "rbxassetid://" .. id, ImageColor3 = color or WHITE}, parent)
end
local function tile(parent, name, x, y, size)
	local t = box(parent, x, y, size, size, WHITE, 0, math.floor(size / 3.5))
	local g = new("UIGradient", {Rotation = 50}, t)
	theme(function() g.Color = ColorSequence.new(ACCENT:Lerp(WHITE, 0.28), ACCENT:Lerp(BG, 0.3)) end)
	stroke(t, WHITE, 0.7)
	icon(t, name, size * 0.22, size * 0.22, size * 0.56)
	return t
end
local function logo(parent, x, y, size)
	local l = new("ImageLabel", {Position = dim(x, y), Size = dim(size, size), BackgroundTransparency = 1,
		Image = DECAL}, parent)
	corner(l, math.floor(size / 4))
	return l
end

local function drag(handle, begin, move, finish)
	local input, start
	connect(handle.InputBegan, function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			input, start = i, i.Position
			begin(i.Position)
		end
	end)
	connect(UIS.InputChanged, function(i)
		if input and (i == input or (i.UserInputType == Enum.UserInputType.MouseMovement
			and input.UserInputType == Enum.UserInputType.MouseButton1)) then
			move(i.Position, i.Position - start)
		end
	end)
	connect(UIS.InputEnded, function(i)
		if input and (i == input or i.UserInputType == Enum.UserInputType.MouseButton1) then
			input = nil
			if finish then finish() end
		end
	end)
end
local function draggable(handle, target, onMove)
	local from
	drag(handle, function() from = target.Position end, function(_, d)
		target.Position = from + dim(d.X, d.Y)
		if onMove then onMove(d) end
	end)
end

---------------- MAIN WINDOW ----------------
local root = new("Frame", {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
	Size = dim(640, 360), BackgroundTransparency = 1, Visible = false}, gui)
local glow = new("ImageLabel", {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
	Size = UDim2.new(1, 120, 1, 116), BackgroundTransparency = 1, Image = "rbxassetid://8992230677",
	ScaleType = Enum.ScaleType.Slice, SliceCenter = Rect.new(99, 99, 99, 99), ImageTransparency = 0.15}, root)
theme(function() glow.ImageColor3 = ACCENT end)
local main = box(root, 0, 0, 640, 360, BG, 0, 18)
main.ClipsDescendants, main.Active = true, true
local mainScale = new("UIScale", {}, root)
local function fit()
	local v = gui.AbsoluteSize
	return math.min(1.6, v.X * 0.9 / 640, v.Y * 0.84 / 360)
end
connect(gui:GetPropertyChangedSignal("AbsoluteSize"), function() mainScale.Scale = fit() end)
local edge = stroke(main, WHITE, 0.2, 2)
local edgeGrad = new("UIGradient", {}, edge)
local wash = box(main, 0, 0, 640, 360, WHITE, 0, 18)
local washGrad = new("UIGradient", {Rotation = 35}, wash)
theme(function()
	edgeGrad.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, ACCENT),
		ColorSequenceKeypoint.new(0.5, rgb(130,200,255)), ColorSequenceKeypoint.new(1, ACCENT)})
	washGrad.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, BG:Lerp(ACCENT, 0.65)),
		ColorSequenceKeypoint.new(0.55, BG:Lerp(ACCENT, 0.12)),
		ColorSequenceKeypoint.new(1, BG:Lerp(hex("1F5BD6"), 0.5))})
end)
new("ImageLabel", {Position = dim(420, 140), Size = dim(230, 230), BackgroundTransparency = 1,
	Image = DECAL, ImageTransparency = 0.86}, main)
local blobs = {}
for i, p in {{60, 40}, {560, 60}, {320, 330}} do
	local b = new("ImageLabel", {AnchorPoint = Vector2.new(0.5, 0.5), Position = dim(p[1], p[2]),
		Size = dim(320, 320), BackgroundTransparency = 1, Image = "rbxassetid://8992230677",
		ScaleType = Enum.ScaleType.Slice, SliceCenter = Rect.new(99, 99, 99, 99), ImageTransparency = 0.6}, main)
	theme(function() b.ImageColor3 = i == 2 and rgb(30,160,255) or ACCENT end)
	blobs[i] = {b = b, x = p[1], y = p[2]}
end
local accentLine = box(main, 14, 50, 612, 2, WHITE, 0, 1)
local lineGrad = new("UIGradient", {Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1),
	NumberSequenceKeypoint.new(0.5, 0), NumberSequenceKeypoint.new(1, 1)})}, accentLine)
theme(function() lineGrad.Color = ColorSequence.new(ACCENT, rgb(90,200,255)) end)

local flakes = {}
for i = 1, 36 do
	local s = math.random(2, 4)
	local f = box(main, math.random(0, 636), math.random(0, 356), s, s, WHITE, math.random(45, 80) / 100, 4)
	table.insert(flakes, {f = f, x = f.Position.X.Offset, y = f.Position.Y.Offset, v = math.random(10, 30)})
end

local header = box(main, 0, 0, 640, 52, BG, 1)
header.Active = true
draggable(header, root)
logo(header, 14, 11, 34)
local title = label(header, "FANTASY", 52, 9, 110, 20, 20, WHITE, BLACK)
new("UIGradient", {Color = ColorSequence.new(WHITE, rgb(165,190,255))}, title)
label(header, "UNIVERSAL", 53, 30, 90, 11, 9, MUTED, BOLD)
local ver = label(header, "v1.0", 166, 15, 38, 20, 10, WHITE, BOLD, true)
ver.BackgroundTransparency = 0.6
corner(ver, 7)
theme(function() ver.BackgroundColor3 = ACCENT end)

local search = new("TextBox", {Position = dim(300, 11), Size = dim(180, 30), BackgroundColor3 = CARD,
	PlaceholderText = "Search controls...", PlaceholderColor3 = MUTED, Text = "", TextColor3 = WHITE,
	Font = MED, TextSize = 12, ClearTextOnFocus = false}, header)
corner(search, 9)
new("UIPadding", {PaddingLeft = UDim.new(0, 28), PaddingRight = UDim.new(0, 6)}, search)
search.TextXAlignment = Enum.TextXAlignment.Left
icon(header, "search", 308, 19, 14, MUTED).ZIndex = 3
stroke(search)

---------------- POPUPS ----------------
local toasts = box(gui, 0, 0, 240, 300, BG, 1)
toasts.AnchorPoint, toasts.Position = Vector2.new(1, 0), UDim2.new(1, -12, 0, 64)
toasts.ZIndex = 20
new("UIListLayout", {Padding = UDim.new(0, 6), VerticalAlignment = Enum.VerticalAlignment.Top,
	SortOrder = Enum.SortOrder.LayoutOrder}, toasts)
local history, unread, badge, sent, refresh = {}, 0, nil, 0, nil
local function notify(head, body)
	table.insert(history, 1, os.date("%H:%M") .. "  " .. head .. ": " .. body)
	history[21] = nil
	sent += 1
	if refresh then refresh() end
	unread += 1
	if badge then badge.Text, badge.Visible = tostring(math.min(unread, 9)), true end
	local t = box(toasts, 0, 0, 240, 48, CARD)
	t.LayoutOrder, t.ClipsDescendants = sent, true
	stroke(t, ACCENT, 0.3)
	tile(t, "bell", 8, 8, 30)
	label(t, head, 46, 8, 186, 15, 13, WHITE, BOLD)
	label(t, body, 46, 25, 186, 14, 11, MUTED)
	local bar = box(t, 0, 45, 240, 3, ACCENT)
	local s = new("UIScale", {Scale = 0}, t)
	tween(s, 0.35, {Scale = 1}, Enum.EasingStyle.Back)
	tween(bar, 3, {Size = dim(0, 3)}, Enum.EasingStyle.Linear)
	task.delay(3, function() if t.Parent then t:Destroy() end end)
end

local function confirm(head, body, yes, fn)
	local shade = new("TextButton", {Size = UDim2.fromScale(1, 1), Text = "", AutoButtonColor = false,
		BackgroundColor3 = Color3.new(), BackgroundTransparency = 0.4, ZIndex = 10}, main)
	corner(shade, 18)
	local d = box(shade, 0, 0, 330, 160, CARD, 0, 14)
	d.AnchorPoint, d.Position = Vector2.new(0.5, 0.5), UDim2.fromScale(0.5, 0.5)
	stroke(d, ACCENT, 0.4)
	tile(d, "alert", 18, 12, 30)
	label(d, head, 58, 16, 254, 22, 16, WHITE, BOLD)
	label(d, body, 18, 46, 294, 44, 12, MUTED).TextWrapped = true
	button(d, "Cancel", 18, 108, 142, 36, function() shade:Destroy() end)
	button(d, yes, 170, 108, 142, 36, function() shade:Destroy() fn() end, ACCENT)
	local s = new("UIScale", {Scale = 0.7}, d)
	tween(s, 0.3, {Scale = 1}, Enum.EasingStyle.Back)
end

---------------- PAGES ----------------
local sidebar = new("ScrollingFrame", {Position = dim(10, 54), Size = dim(130, 296), BackgroundColor3 = BG,
	BackgroundTransparency = 0.3, BorderSizePixel = 0, ScrollBarThickness = 3, CanvasSize = dim(0, 0),
	AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollingDirection = Enum.ScrollingDirection.Y,
	ElasticBehavior = Enum.ElasticBehavior.Never, ClipsDescendants = true}, main)
corner(sidebar, 13)
stroke(sidebar)
local sidebarContent = new("Frame", {Position = dim(0, 0), Size = dim(130, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1}, sidebar)
local content = box(main, 150, 54, 480, 296, BG, 1)
local pages, tabs, rows, order, current = {}, {}, {}, 0, nil

local function column(page, x)
	local c = new("Frame", {Position = x, Size = UDim2.new(0.5, -6, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1}, page)
	new("UIListLayout", {Padding = UDim.new(0, 7), SortOrder = Enum.SortOrder.LayoutOrder}, c)
	return c
end
local function card(col, h, name)
	order += 1
	local c = box(col, 0, 0, 0, h, CARD, 0.05, 11)
	c.Size, c.LayoutOrder = UDim2.new(1, 0, 0, h), order
	gloss(c)
	local edgeLine = stroke(c, ACCENT, 0.45)
	theme(function() c.BackgroundColor3, edgeLine.Color = BG:Lerp(ACCENT, 0.36), ACCENT:Lerp(WHITE, 0.2) end)
	connect(c.MouseEnter, function() tween(edgeLine, 0.2, {Transparency = 0, Thickness = 1.8}) end)
	connect(c.MouseLeave, function() tween(edgeLine, 0.3, {Transparency = 0.45, Thickness = 1}) end)
	if name then rows[c] = name:lower() end
	return c
end

local function select(name)
	current = name
	for n, t in tabs do
		local on = n == name
		pages[n].Visible = on
		tween(t, 0.25, {BackgroundTransparency = on and 0 or 1})
	end
	local p = pages[name]
	p.Position = dim(18, 0)
	tween(p, 0.3, {Position = dim(0, 0)})
	for _, col in p:GetChildren() do
		local n = 0
		for _, c in col:IsA("Frame") and col:GetChildren() or {} do
			if c:IsA("Frame") then
				local sc = c:FindFirstChildOfClass("UIScale") or new("UIScale", {}, c)
				sc.Scale = 0.82
				task.delay(n * 0.04, tween, sc, 0.35, {Scale = 1}, Enum.EasingStyle.Back)
				n += 1
			end
		end
	end
end

local tabY = 8
local tabLabels = {}
local function addPage(name, glyph, i)
	local p = new("ScrollingFrame", {Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0,
		ScrollBarThickness = 3, CanvasSize = dim(0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y,
		Visible = false}, content)
	new("UIPadding", {PaddingTop = UDim.new(0, 1), PaddingLeft = UDim.new(0, 1), PaddingRight = UDim.new(0, 6)}, p)
	pages[name] = p
	local b = button(sidebarContent, "", 6, tabY, 116, 36, function() select(name) end)
	b.ClipsDescendants = true
	local ic = icon(b, glyph, 9, 9, 18)
	local lb = label(b, name, 38, 0, 72, 36, 13, WHITE, BOLD)
	tabs[name] = b
	tabLabels[name] = {icon = ic, label = lb}
	tabY += 42
	theme(function() b.BackgroundColor3, p.ScrollBarImageColor3, sidebar.ScrollBarImageColor3 = ACCENT, ACCENT, ACCENT end)
	return column(p, dim(0, 0)), column(p, UDim2.new(0.5, 6, 0, 0))
end

local homeL, homeR = addPage("Home", "home", 1)
local toolL, toolR = addPage("Main", "rocket", 2)
local visL, visR = addPage("Visuals", "eye", 3)
local combatL, combatR = addPage("Combat", "combat", 4)
local setL, setR = addPage("Settings", "settings", 5)
local prisonL, prisonR = addPage("Prison Life", "prison", 6)

local chip = box(sidebarContent, 6, tabY + 4, 116, 40, CARD, 0.2, 10)
chip.ClipsDescendants = true
local chipFace = new("ImageLabel", {Position = dim(4, 6), Size = dim(27, 27), Image = HEAD, BackgroundColor3 = BG}, chip)
corner(chipFace, 14)
local chipName = label(chip, player.DisplayName, 37, 5, 74, 15, 11, WHITE, BOLD)
local chipStatus = label(chip, "Online", 37, 21, 74, 13, 9, rgb(90,230,160), BOLD)
local small = false
local collapse, arrow
collapse = button(sidebarContent, "", 6, tabY + 50, 116, 34, function()
	small = not small
	arrow.Image = "rbxassetid://" .. ICON[small and "right" or "left"]
	tween(sidebar, 0.3, {Size = dim(small and 48 or 130, 296)})
	tween(sidebarContent, 0.3, {Size = dim(small and 48 or 130, 0)})
	tween(content, 0.3, {Position = dim(small and 68 or 150, 54), Size = dim(small and 562 or 480, 296)})
	for _, t in tabs do tween(t, 0.3, {Size = dim(small and 36 or 116, 36)}) end
	chipName.Visible, chipStatus.Visible = not small, not small
	chip.Size = dim(small and 36 or 116, 40)
	for n, data in tabLabels do
		data.label.Visible = not small
		data.icon.Position = dim(9, 9)
		tabs[n].Size = dim(small and 36 or 116, 36)
	end
	collapse.Size = dim(small and 36 or 116, 34)
	arrow.Position = dim(9, 8)
end)
arrow = icon(collapse, "left", 9, 8, 18)
sidebarContent.Size = dim(130, tabY + 92)

---------------- CONTROLS ----------------
local function toggle(col, name, desc, default, fn, glyph)
	local c = card(col, 50, name)
	tile(c, glyph, 9, 9, 32)
	label(c, name, 49, 8, 126, 16, 13, WHITE, BOLD)
	label(c, desc, 49, 27, 128, 13, 10, MUTED)
	local state = default
	local b = button(c, "", 0, 0, 40, 22)
	b.AnchorPoint, b.Position = Vector2.new(1, 0.5), UDim2.new(1, -10, 0.5, 0)
	local knob = box(b, 3, 3, 16, 16, WHITE, 0, 8)
	local function draw()
		tween(knob, 0.2, {Position = dim(state and 21 or 3, 3)})
		tween(b, 0.2, {BackgroundColor3 = state and ACCENT or BG})
	end
	theme(draw)
	connect(b.Activated, function()
		state = not state
		draw()
		fn(state)
		notify(name, state and "Turned on" or "Turned off")
	end)
	if default then pcall(fn, true) end
end

local function actionButton(col, name, desc, fn, glyph)
	local c = card(col, 50, name)
	tile(c, glyph, 9, 9, 32)
	label(c, name, 49, 8, 126, 16, 13, WHITE, BOLD)
	label(c, desc, 49, 27, 128, 13, 10, MUTED)
	local b = button(c, "Run", 0, 0, 44, 24, nil, ACCENT)
	b.AnchorPoint, b.Position = Vector2.new(1, 0.5), UDim2.new(1, -10, 0.5, 0)
	connect(b.Activated, function() pcall(fn) end)
	return c
end

local function slider(col, name, min, max, default, fn)
	local c = card(col, 58, name)
	icon(c, name == "Field of view" and "camera" or name == "Snow speed" and "snow" or "sun", 11, 9, 16)
	label(c, name, 33, 9, 130, 16, 13, WHITE, BOLD)
	local val = label(c, tostring(default), 0, 9, 50, 16, 12, WHITE, BOLD)
	val.Position, val.TextXAlignment = UDim2.new(1, -61, 0, 9), Enum.TextXAlignment.Right
	local hit = button(c, "", 11, 30, 0, 22)
	hit.Size, hit.BackgroundTransparency = UDim2.new(1, -22, 0, 22), 1
	hit.UIStroke.Enabled = false
	local rail = box(hit, 0, 8, 0, 6, BG)
	rail.Size = UDim2.new(1, 0, 0, 6)
	local fill = box(rail, 0, 0, 0, 6, ACCENT)
	local knob = box(rail, 0, 0, 14, 14, WHITE, 0, 7)
	knob.AnchorPoint = Vector2.new(0.5, 0.5)
	local function show(n)
		local a = (n - min) / (max - min)
		fill.Size, knob.Position = UDim2.fromScale(a, 1), UDim2.fromScale(a, 0.5)
		val.Text = tostring(n)
	end
	show(default)
	theme(function() fill.BackgroundColor3 = ACCENT end)
	local function slide(pos)
		local a = math.clamp((pos.X - rail.AbsolutePosition.X) / rail.AbsoluteSize.X, 0, 1)
		local n = math.round(min + (max - min) * a)
		show(n)
		pcall(fn, n)
	end
	local page = col.Parent
	drag(hit, function(p) page.ScrollingEnabled = false slide(p) end, slide,
		function() page.ScrollingEnabled = true end)
end

local function info(col, key, value, glyph)
	local c = card(col, 44)
	tile(c, glyph, 8, 7, 30)
	label(c, key, 47, 6, 170, 13, 10, MUTED)
	local v = label(c, value, 47, 21, 175, 17, 14, WHITE, BOLD)
	return v
end

local function speedBar(col, name, min, max, default, fn)
	local c = card(col, 58, name)
	tile(c, "rocket", 9, 9, 32)
	label(c, name, 49, 8, 130, 16, 13, WHITE, BOLD)
	local val = label(c, tostring(default), 0, 9, 50, 16, 12, WHITE, BOLD)
	val.Position, val.TextXAlignment = UDim2.new(1, -61, 0, 9), Enum.TextXAlignment.Right
	local hit = button(c, "", 11, 34, 0, 18)
	hit.Size, hit.BackgroundTransparency = UDim2.new(1, -22, 0, 18), 1
	hit.UIStroke.Enabled = false
	local rail = box(hit, 0, 6, 0, 6, BG)
	rail.Size = UDim2.new(1, 0, 0, 6)
	local fill = box(rail, 0, 0, 0, 6, ACCENT)
	local knob = box(rail, 0, -4, 14, 14, WHITE, 0, 7)
	knob.AnchorPoint = Vector2.new(0.5, 0.5)
	local function show(n)
		local a = (n - min) / (max - min)
		fill.Size, knob.Position = UDim2.fromScale(a, 1), UDim2.fromScale(a, 0.5)
		val.Text = tostring(n)
	end
	show(default)
	theme(function() fill.BackgroundColor3 = ACCENT end)
	local function slide(pos)
		local a = math.clamp((pos.X - rail.AbsolutePosition.X) / rail.AbsoluteSize.X, 0, 1)
		local n = math.round(min + (max - min) * a)
		show(n)
		pcall(fn, n)
	end
	local page = col.Parent
	drag(hit, function(p) page.ScrollingEnabled = false slide(p) end, slide,
		function() page.ScrollingEnabled = true end)
end

-- Home
local function human()
	return player.Character and player.Character:FindFirstChildOfClass("Humanoid")
end
local hero = card(homeL, 196)
new("ImageLabel", {Position = UDim2.new(0.5, -56, 0, 4), Size = dim(112, 112), BackgroundTransparency = 1,
	Image = "rbxthumb://type=Avatar&id=" .. player.UserId .. "&w=420&h=420"}, hero)
for _, r in {{118, player.DisplayName, 17, BLACK}, {142, "@" .. player.Name, 11, MED},
	{166, player.MembershipType == Enum.MembershipType.Premium and "PREMIUM MEMBER" or "STANDARD ACCOUNT", 10, BOLD}} do
	label(hero, r[2], 0, r[1], 0, 20, r[3], WHITE, r[4], true).Size = UDim2.new(1, 0, 0, 20)
end
info(homeL, "User ID", tostring(player.UserId), "hash")
local cp = card(homeL, 34)
button(cp, "Copy user ID", 0, 0, 0, 34, function()
	if setclipboard then setclipboard(tostring(player.UserId)) end
	notify("User ID", setclipboard and "Copied" or tostring(player.UserId))
end).Size = UDim2.fromScale(1, 1)
info(homeL, "Joined Roblox", os.date("%d %b %Y", os.time() - player.AccountAge * 86400), "calendar")
info(homeL, "Account age", player.AccountAge .. " days", "clock")
info(homeL, "Device", UIS.TouchEnabled and "Touch" or "Keyboard and mouse", "monitor")

local session = info(homeR, "Session time", "00:00", "clock")
local gameName = info(homeR, "Playing", "...", "rocket")
local count = info(homeR, "Players in server", "...", "users")
local friends = info(homeR, "Friends here", "...", "user")
local team = info(homeR, "Team", "...", "shield")
local health = info(homeR, "Health", "...", "activity")
local fps, ping, mem = info(homeR, "FPS", "...", "activity"), info(homeR, "Ping", "...", "wifi"), info(homeR, "Memory", "...", "cpu")
task.spawn(function()
	local ok, data = pcall(function() return game:GetService("MarketplaceService"):GetProductInfo(game.PlaceId) end)
	gameName.Text = ok and data.Name or "Unknown"
end)
task.spawn(function()
	local began, tick = os.clock(), 0
	while gui.Parent do
		local t, h = math.floor(os.clock() - began), human()
		session.Text = string.format("%02d:%02d", t // 60, t % 60)
		health.Text = h and math.floor(h.Health) .. " / " .. math.floor(h.MaxHealth) or "Not spawned"
		team.Text = player.Team and player.Team.Name or "No team"
		if tick % 20 == 0 then
			task.spawn(function()
				local n = 0
				for _, p in Players:GetPlayers() do
					local ok, yes = pcall(player.IsFriendsWith, player, p.UserId)
					if p ~= player and ok and yes then n += 1 end
				end
				friends.Text = tostring(n)
			end)
		end
		tick += 1
		task.wait(1)
	end
end)

-- ============ MAIN ============
local hud = box(gui, 12, 90, 150, 26, BG, 0.2, 8)
hud.Visible, hud.Active = false, true
stroke(hud)
local hudText = label(hud, "", 0, 0, 150, 26, 11, WHITE, BOLD, true)
draggable(hud, hud)
toggle(toolL, "Performance HUD", "Draggable FPS and ping", false, function(v) hud.Visible = v end, "monitor")

actionButton(toolL, "Fly", "Tap to load the fly script", function()
	notify("Fly", "Loading script...")
	local ok, err = pcall(function()
		loadstring(game:HttpGet("https://raw.githubusercontent.com/lol-nashedi/Fly-Gui/main/FLY%20GUI"))()
	end)
	if not ok then notify("Fly", "Failed to load") warn(err) end
end, "rocket")

local walkSpeed, jumpPower = 16, 50
speedBar(toolL, "Walk speed", 8, 200, 16, function(n)
	walkSpeed = n
	local h = human()
	if h then h.WalkSpeed = n end
end)
speedBar(toolR, "Jump power", 50, 300, 50, function(n)
	jumpPower = n
	local h = human()
	if h then h.JumpPower = n end
end)

-- Fling player dropdown
local function refreshFlingDropdown(listFrame)
	for _, c in listFrame:GetChildren() do
		if c:IsA("TextButton") then c:Destroy() end
	end
	for i, p in Players:GetPlayers() do
		if p ~= player then
			local r = button(listFrame, p.DisplayName, 0, 0, 0, 24, function()
				notify("Fling", "Flinging " .. p.DisplayName)
				local char = player.Character
				local hrp = char and char:FindFirstChild("HumanoidRootPart")
				local targetHrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
				if hrp and targetHrp then
					local dir = (targetHrp.Position - hrp.Position).Unit
					hrp.Velocity = dir * 500
				end
			end, CARD)
			r.Size, r.LayoutOrder = UDim2.new(1, 0, 0, 24), i
		end
	end
end
local flingCard = card(toolL, 60, "Fling player")
tile(flingCard, "users", 9, 9, 32)
label(flingCard, "Fling player", 49, 8, 130, 16, 13, WHITE, BOLD)
label(flingCard, "Select a target", 49, 27, 130, 13, 10, MUTED)
local flingBtn = button(flingCard, "Select", 0, 0, 80, 24, nil, ACCENT)
flingBtn.AnchorPoint, flingBtn.Position = Vector2.new(1, 0.5), UDim2.new(1, -10, 0.5, 0)
local flingDrop = box(flingCard, 9, 40, 0, 0, BG, 0, 8)
flingDrop.Size = UDim2.new(1, -18, 0, 0)
flingDrop.Visible = false
flingDrop.ClipsDescendants = true
local flingScroll = new("ScrollingFrame", {Position = dim(0, 0), Size = UDim2.new(1, 0, 1, 0),
	BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3,
	CanvasSize = dim(0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y}, flingDrop)
new("UIListLayout", {Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder}, flingScroll)
local flingExpanded = false
connect(flingBtn.Activated, function()
	flingExpanded = not flingExpanded
	if flingExpanded then refreshFlingDropdown(flingScroll) end
	flingDrop.Visible = flingExpanded
	flingDrop.Size = UDim2.new(1, -18, 0, flingExpanded and 140 or 0)
	flingCard.Size = UDim2.new(1, 0, 0, flingExpanded and 196 or 60)
end)

-- ============ VISUALS ============
local cam = workspace.CurrentCamera
local fov, clock = cam.FieldOfView, Lighting.ClockTime
slider(visL, "Field of view", 50, 110, math.round(fov), function(n) workspace.CurrentCamera.FieldOfView = n end)
slider(visR, "Time of day", 0, 24, math.round(clock), function(n) Lighting.ClockTime = n end)
local cc = new("ColorCorrectionEffect", {Name = "FantasyColor"}, Lighting)
local blur = new("BlurEffect", {Name = "FantasyBlur", Size = 10, Enabled = false}, Lighting)
local exposure, zoom = Lighting.ExposureCompensation, player.CameraMaxZoomDistance
slider(visR, "Saturation", -100, 100, 0, function(n) cc.Saturation = n / 100 end)
slider(visL, "Exposure", -3, 3, 0, function(n) Lighting.ExposureCompensation = n end)
slider(visR, "Zoom distance", 10, 200, math.clamp(math.round(zoom), 10, 200), function(n) player.CameraMaxZoomDistance = n end)
toggle(visL, "Background blur", "Soft focus on the game", false, function(v) blur.Enabled = v end, "eye")
toggle(visR, "Cinematic mode", "Hides the Roblox HUD", false, function(v) core(not v) end, "camera")
local saved = {}
toggle(visL, "FPS boost", "No shadows or effects", false, function(v)
	if v then
		saved.shadows, saved.fx = Lighting.GlobalShadows, {}
		Lighting.GlobalShadows = false
		for _, e in Lighting:GetChildren() do
			if e:IsA("PostEffect") and e.Enabled then e.Enabled = false table.insert(saved.fx, e) end
		end
	elseif saved.fx then
		Lighting.GlobalShadows = saved.shadows
		for _, e in saved.fx do e.Enabled = true end
		saved.fx = nil
	end
end, "rocket")

local snow, snowSpeed = true, 1
slider(visL, "Snow speed", 1, 5, 1, function(n) snowSpeed = n end)
toggle(visR, "Snowfall", "Festive snow in the menu", true, function(v)
	for _, f in flakes do f.f.Visible = v end
end, "snow")

-- ESP (rewritten)
local ESP_MODES = {"Outline", "Box", "Skeleton", "Chams", "Tracers"}
local ESP_COLORS = {
	{"Red", Color3.fromRGB(255, 60, 60)},
	{"Blue", Color3.fromRGB(60, 200, 255)},
	{"Green", Color3.fromRGB(80, 255, 120)},
	{"Yellow", Color3.fromRGB(255, 200, 60)},
	{"Purple", Color3.fromRGB(200, 120, 255)},
	{"Rainbow", Color3.fromRGB(255, 255, 255)},
}
local espEnabled, espMode, espColorIdx, espRange, espTeamCheck, espNames = false, 1, 1, 500, false, false
local espObjs = {}
local espFolder = new("Folder", {Name = "FantasyESPObjects"}, gui)

local function espColor()
	if ESP_COLORS[espColorIdx][1] == "Rainbow" then
		return Color3.fromHSV((os.clock() * 0.4) % 1, 1, 1)
	end
	return ESP_COLORS[espColorIdx][2]
end

local function clearEsp(p)
	local o = espObjs[p]
	if not o then return end
	if o.highlight then o.highlight:Destroy() end
	if o.name then o.name:Destroy() end
	for _, l in (o.lines or {}) do if l.Parent then l:Destroy() end end
	if o.tracer then o.tracer:Destroy() end
	espObjs[p] = nil
end

local function inRange(p)
	local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
	local myRoot = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if not hrp or not myRoot then return false end
	return (hrp.Position - myRoot.Position).Magnitude <= espRange
end
local function teamBlocked(p)
	return espTeamCheck and player.Team ~= nil and p.Team == player.Team
end

local function boneList(char)
	local parts = {}
	for _, n in {"Head", "UpperTorso", "LowerTorso", "LeftUpperArm", "LeftLowerArm", "LeftHand",
		"RightUpperArm", "RightLowerArm", "RightHand", "LeftUpperLeg", "LeftLowerLeg", "LeftFoot",
		"RightUpperLeg", "RightLowerLeg", "RightFoot", "Torso"} do
		local pt = char:FindFirstChild(n)
		if pt then table.insert(parts, pt) end
	end
	return parts
end

local function applyEsp()
	for _, p in Players:GetPlayers() do
		if p == player then continue end
		local ok = espEnabled and p.Character and inRange(p) and not teamBlocked(p)
		if not ok then clearEsp(p) continue end
		local char = p.Character
		local o = espObjs[p] or {}
		espObjs[p] = o
		local col = espColor()
		if espMode == 1 or espMode == 2 then
			if not o.highlight or not o.highlight.Parent then
				o.highlight = Instance.new("Highlight")
				o.highlight.Name = "FantasyHL"
				o.highlight.FillTransparency = 1
				o.highlight.OutlineTransparency = 0
				o.highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
				o.highlight.Parent = espFolder
			end
			o.highlight.OutlineColor = col
			o.highlight.Adornee = char
		elseif espMode == 4 then
			if not o.highlight or not o.highlight.Parent then
				o.highlight = Instance.new("Highlight")
				o.highlight.Name = "FantasyChams"
				o.highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
				o.highlight.Parent = espFolder
			end
			o.highlight.FillColor = col
			o.highlight.OutlineColor = col
			o.highlight.FillTransparency = 0.15
			o.highlight.OutlineTransparency = 0.35
			o.highlight.Adornee = char
		elseif o.highlight then
			o.highlight:Destroy()
			o.highlight = nil
		end
		if espNames then
			if not o.name or not o.name.Parent then
				o.name = new("BillboardGui", {Name = "FantasyName",
					Size = UDim2.new(0, 100, 0, 20), StudsOffset = Vector3.new(0, 2, 0), AlwaysOnTop = true}, espFolder)
				new("TextLabel", {Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = p.DisplayName,
					TextColor3 = col, TextStrokeTransparency = 0, TextStrokeColor3 = Color3.new(), Font = BOLD, TextSize = 14}, o.name)
			end
			o.name.Adornee = char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
		elseif o.name then
			o.name:Destroy() o.name = nil
		end
	end
end

local function renderEsp()
	if not espEnabled then return end
	local col = espColor()
	local cam2 = workspace.CurrentCamera
	for _, p in Players:GetPlayers() do
		if p == player then continue end
		local char = p.Character
		if not char or not inRange(p) or teamBlocked(p) then
			clearEsp(p) continue
		end
		local hrp = char:FindFirstChild("HumanoidRootPart")
		if not hrp then continue end
		local o = espObjs[p] or {}
		espObjs[p] = o
		if espMode == 3 then
			for _, l in (o.lines or {}) do if l.Parent then l:Destroy() end end
			o.lines = {}
			local pts = {}
			for _, pt in boneList(char) do
				local sp, onscreen = cam2:WorldToViewportPoint(pt.Position)
				if onscreen then table.insert(pts, Vector2.new(sp.X, sp.Y)) end
			end
			for i = 1, #pts - 1 do
				local a, b = pts[i], pts[i + 1]
				local line = new("Frame", {BackgroundColor3 = col, BorderSizePixel = 0,
					Position = UDim2.fromOffset(a.X, a.Y),
					Size = UDim2.fromOffset((b - a).Magnitude, 2),
					AnchorPoint = Vector2.new(0, 0.5),
					Rotation = math.deg(math.atan2(b.Y - a.Y, b.X - a.X))}, gui)
				table.insert(o.lines, line)
			end
		elseif espMode == 5 then
			local sp, onscreen = cam2:WorldToViewportPoint(hrp.Position)
			local line = o.tracer
			if not line or not line.Parent then
				line = new("Frame", {BackgroundColor3 = col, BorderSizePixel = 0, AnchorPoint = Vector2.new(0, 0.5)}, gui)
				o.tracer = line
			end
			if onscreen then
				local screenBottom = Vector2.new(cam2.ViewportSize.X / 2, cam2.ViewportSize.Y)
				local pos = Vector2.new(sp.X, sp.Y)
				local diff = pos - screenBottom
				line.BackgroundColor3 = col
				line.Position = UDim2.fromOffset(screenBottom.X, screenBottom.Y)
				line.Size = UDim2.fromOffset(diff.Magnitude, 2)
				line.Rotation = math.deg(math.atan2(diff.Y, diff.X))
				line.Visible = true
			else
				line.Visible = false
			end
		end
	end
end

connect(RS.RenderStepped, function()
	if not espEnabled then return end
	if espMode == 3 or espMode == 5 or ESP_COLORS[espColorIdx][1] == "Rainbow" then
		renderEsp()
	end
	if espMode == 1 or espMode == 2 or espMode == 4 then
		for _, p in Players:GetPlayers() do
			if p ~= player then
				local o = espObjs[p]
				if o and o.highlight then
					o.highlight.OutlineColor = espColor()
					if espMode == 4 then o.highlight.FillColor = espColor() end
				end
			end
		end
	end
end)

connect(Players.PlayerRemoving, function(p) clearEsp(p) end)
for _, p in Players:GetPlayers() do
	if p ~= player then p.CharacterAdded:Connect(function() task.wait(0.2) applyEsp() end) end
end
connect(Players.PlayerAdded, function(p)
	p.CharacterAdded:Connect(function() task.wait(0.2) applyEsp() end)
end)

local espCard = card(visL, 210, "Custom ESP")
tile(espCard, "eye", 9, 9, 32)
label(espCard, "Custom ESP", 49, 8, 130, 16, 13, WHITE, BOLD)
label(espCard, "Player tracking options", 49, 27, 130, 13, 10, MUTED)
local espBtn = button(espCard, "Off", 0, 0, 90, 24, nil, CARD)
espBtn.AnchorPoint, espBtn.Position = Vector2.new(1, 0.5), UDim2.new(1, -10, 0.5, 0)

local espDrop = box(espCard, 9, 50, 0, 0, BG, 0, 10)
espDrop.Size = UDim2.new(1, -18, 0, 0)
espDrop.Visible = false
espDrop.ClipsDescendants = true
local espDropScroll = new("ScrollingFrame", {Position = dim(0, 0), Size = UDim2.new(1, 0, 1, 0),
	BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3,
	CanvasSize = dim(0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y}, espDrop)
new("UIPadding", {PaddingTop = UDim.new(0, 6), PaddingBottom = UDim.new(0, 6),
	PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 6)}, espDropScroll)
local espDropList = new("Frame", {Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1}, espDropScroll)
new("UIListLayout", {Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder}, espDropList)

local espExpanded = false
local espRowOrder = 0
local function espRow(text)
	espRowOrder += 1
	local r = button(espDropList, text, 0, 0, 0, 24, nil, CARD)
	r.Size, r.LayoutOrder = UDim2.new(1, 0, 0, 24), espRowOrder
	return r
end

for i, name in ESP_MODES do
	local r = espRow(name)
	connect(r.Activated, function()
		if not espEnabled then espEnabled = true espBtn.Text = "On" end
		espMode = i
		for p in espObjs do clearEsp(p) end
		applyEsp()
		notify("ESP", "Mode: " .. name)
	end)
end

local colourLabel = label(espDropList, "Colour", 0, 0, 100, 16, 11, MUTED, BOLD)
colourLabel.LayoutOrder = 100
local colourRow = new("Frame", {Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1, LayoutOrder = 101}, espDropList)
for i, c in ESP_COLORS do
	button(colourRow, "", (i - 1) * 30, 0, 24, 24, function()
		espColorIdx = i
		applyEsp()
		notify("ESP", "Colour: " .. c[1])
	end, c[2])
end

local rangeLabel = label(espDropList, "Range: " .. espRange, 0, 0, 160, 16, 11, MUTED, BOLD)
rangeLabel.LayoutOrder = 102
local rangeRow = new("Frame", {Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1, LayoutOrder = 103}, espDropList)
local rRail = box(rangeRow, 0, 10, 0, 6, BG)
rRail.Size = UDim2.new(1, 0, 0, 6)
local rFill = box(rRail, 0, 0, 0, 6, ACCENT)
local rKnob = box(rRail, 0, 0, 14, 14, WHITE, 0, 7)
rKnob.AnchorPoint = Vector2.new(0.5, 0.5)
local function rShow(n)
	local a = (n - 50) / 1950
	rFill.Size, rKnob.Position = UDim2.fromScale(a, 1), UDim2.fromScale(a, 0.5)
	rangeLabel.Text = "Range: " .. n
end
rShow(espRange)
local rHit = new("TextButton", {Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", AutoButtonColor = false}, rangeRow)
local function rSlide(pos)
	local a = math.clamp((pos.X - rRail.AbsolutePosition.X) / rRail.AbsoluteSize.X, 0, 1)
	espRange = math.round(50 + 1950 * a)
	rShow(espRange)
	applyEsp()
end
drag(rHit, function(p) rSlide(p) end, rSlide)

local tcRow = new("Frame", {Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1, LayoutOrder = 104}, espDropList)
label(tcRow, "Team check", 0, 4, 110, 18, 11, WHITE, BOLD)
local tcBtn = button(tcRow, "Off", 0, 2, 60, 22, nil, CARD)
tcBtn.AnchorPoint, tcBtn.Position = Vector2.new(1, 0), UDim2.new(1, 0, 0, 2)
connect(tcBtn.Activated, function()
	espTeamCheck = not espTeamCheck
	tcBtn.Text = espTeamCheck and "On" or "Off"
	applyEsp()
end)

local nmRow = new("Frame", {Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1, LayoutOrder = 105}, espDropList)
label(nmRow, "Show names", 0, 4, 110, 18, 11, WHITE, BOLD)
local nmBtn = button(nmRow, "Off", 0, 2, 60, 22, nil, CARD)
nmBtn.AnchorPoint, nmBtn.Position = Vector2.new(1, 0), UDim2.new(1, 0, 0, 2)
connect(nmBtn.Activated, function()
	espNames = not espNames
	nmBtn.Text = espNames and "On" or "Off"
	applyEsp()
end)

local offBtn = espRow("Turn Off")
offBtn.LayoutOrder = 106
connect(offBtn.Activated, function()
	espEnabled = false
	espBtn.Text = "Off"
	for p in espObjs do clearEsp(p) end
end)

local ESP_CONTENT_H = 6 + 5 * 28 + 18 + 26 + 18 + 26 + 26 + 26 + 6 + 20
local function updateEspHeight(expanded)
	local h = expanded and ESP_CONTENT_H or 0
	espDrop.Visible = expanded
	espDrop.Size = UDim2.new(1, -18, 0, h)
	espDropScroll.Size = UDim2.new(1, 0, 1, 0)
	espCard.Size = UDim2.new(1, 0, 0, 50 + h + 8)
end
connect(espBtn.Activated, function()
	espExpanded = not espExpanded
	updateEspHeight(espExpanded)
end)
updateEspHeight(false)

-- ============ COMBAT ============
local crosshairOn = false
local crosshairSize = 14
local crosshairColor = Color3.fromRGB(255, 255, 255)
local crosshairGui = new("Frame", {Name = "FantasyCrosshair", Size = UDim2.fromOffset(0, 0),
	Position = UDim2.fromScale(0.5, 0.5), AnchorPoint = Vector2.new(0.5, 0.5),
	BackgroundTransparency = 1, Visible = false}, gui)
local crosshairLines = {}
for i = 1, 4 do
	local l = new("Frame", {BackgroundColor3 = crosshairColor, BorderSizePixel = 0, BackgroundTransparency = 0}, crosshairGui)
	table.insert(crosshairLines, l)
end
local function drawCrosshair()
	local s, t = crosshairSize, 2
	crosshairLines[1].Position = UDim2.fromOffset(-s, -t/2); crosshairLines[1].Size = UDim2.fromOffset(s * 2, t)
	crosshairLines[2].Position = UDim2.fromOffset(-s, -t/2); crosshairLines[2].Size = UDim2.fromOffset(s * 2, t)
	crosshairLines[3].Position = UDim2.fromOffset(-t/2, -s); crosshairLines[3].Size = UDim2.fromOffset(t, s * 2)
	crosshairLines[4].Position = UDim2.fromOffset(-t/2, -s); crosshairLines[4].Size = UDim2.fromOffset(t, s * 2)
	for _, l in crosshairLines do l.BackgroundColor3 = crosshairColor end
end
drawCrosshair()
toggle(combatL, "Crosshair", "Draw a crosshair", false, function(v) crosshairOn = v crosshairGui.Visible = v end, "eye")
slider(combatR, "Crosshair size", 4, 30, 14, function(n) crosshairSize = n drawCrosshair() end)

local aimbotOn, aimbotFov, aimbotPart, aimbotTeam = false, 120, "Head", false
local function getTargetInFov(fovRadius, partName)
	local cam2 = workspace.CurrentCamera
	local closest, closestDist = nil, fovRadius
	for _, p in Players:GetPlayers() do
		if p == player or not p.Character then continue end
		if aimbotTeam and player.Team and p.Team == player.Team then continue end
		local targetPart = p.Character:FindFirstChild(partName) or p.Character:FindFirstChild("HumanoidRootPart")
		if targetPart then
			local sp, onscreen = cam2:WorldToViewportPoint(targetPart.Position)
			if onscreen then
				local center = Vector2.new(cam2.ViewportSize.X / 2, cam2.ViewportSize.Y / 2)
				local dist = (Vector2.new(sp.X, sp.Y) - center).Magnitude
				if dist < closestDist then closest, closestDist = p, dist end
			end
		end
	end
	return closest
end

toggle(combatL, "Aimbot", "Lock onto nearest player", false, function(v) aimbotOn = v end, "combat")
slider(combatR, "Aimbot FOV", 20, 500, 120, function(n) aimbotFov = n end)
toggle(combatL, "Aimbot team check", "Ignore teammates", false, function(v) aimbotTeam = v end, "users")
local aimPartRow = card(combatR, 58, "Aimbot target")
tile(aimPartRow, "combat", 9, 9, 32)
label(aimPartRow, "Target part", 49, 8, 130, 16, 13, WHITE, BOLD)
local aimPartBtn = button(aimPartRow, "Head", 0, 0, 80, 24, nil, ACCENT)
aimPartBtn.AnchorPoint, aimPartBtn.Position = Vector2.new(1, 0.5), UDim2.new(1, -10, 0.5, 0)
local aimParts = {"Head", "HumanoidRootPart", "Torso", "UpperTorso"}
local aimPartDrop = box(aimPartRow, 9, 40, 0, 0, BG, 0, 8)
aimPartDrop.Size = UDim2.new(1, -18, 0, 0)
aimPartDrop.Visible = false
aimPartDrop.ClipsDescendants = true
local aimPartList = new("Frame", {Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1}, aimPartDrop)
new("UIListLayout", {Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder}, aimPartList)
local aimPartExpanded = false
for i, n in aimParts do
	local r = button(aimPartList, n, 0, 0, 0, 24, function()
		aimbotPart = n
		aimPartBtn.Text = n
		notify("Aimbot", "Target: " .. n)
	end, CARD)
	r.Size, r.LayoutOrder = UDim2.new(1, 0, 0, 24), i
end
connect(aimPartBtn.Activated, function()
	aimPartExpanded = not aimPartExpanded
	aimPartDrop.Visible = aimPartExpanded
	aimPartDrop.Size = UDim2.new(1, -18, 0, aimPartExpanded and 116 or 0)
	aimPartRow.Size = UDim2.new(1, 0, 0, aimPartExpanded and 172 or 58)
end)

connect(RS.RenderStepped, function()
	if not aimbotOn then return end
	local target = getTargetInFov(aimbotFov, aimbotPart)
	if target and target.Character then
		local part = target.Character:FindFirstChild(aimbotPart) or target.Character:FindFirstChild("HumanoidRootPart")
		if part then
			local cam2 = workspace.CurrentCamera
			cam2.CFrame = CFrame.new(cam2.CFrame.Position, part.Position)
		end
	end
end)

-- Silent aim (guarded for executors without raw metamethod access)
local silentOn, silentFov, silentPart = false, 140, "Head"
local silentHooked = false
local function silentHook()
	if silentHooked then return end
	local getraw = rawget and rawget(_G, "getrawmetatable")
	local setro = rawget and rawget(_G, "setreadonly")
	local newcc = rawget and rawget(_G, "newcclosure")
	local getname = rawget and rawget(_G, "getnamecallmethod")
	if not (getraw and setro and newcc and getname) then
		notify("Silent aim", "Not supported by executor")
		silentOn = false
		return
	end
	local mt = getraw(game)
	if not mt then return end
	setro(mt, false)
	local oldIndex = mt.__namecall
	mt.__namecall = newcc(function(self, ...)
		local method = getname()
		if silentOn and (method == "FindPartOnRayWithIgnoreList" or method == "FindPartOnRay"
			or method == "Raycast" or method == "FindPartOnRayWithWhitelist") then
			local target = getTargetInFov(silentFov, silentPart)
			if target and target.Character then
				local part = target.Character:FindFirstChild(silentPart) or target.Character:FindFirstChild("HumanoidRootPart")
				if part then
					if method == "Raycast" then
						-- modify args: Raycast(origin, direction, params)
						-- can't easily swap part; skip complex rewrite
					else
						local args = {...}
						args[2] = part
					end
				end
			end
		end
		return oldIndex(self, ...)
	end)
	setro(mt, true)
	silentHooked = true
end

toggle(combatR, "Silent Aim", "Redirect hits to nearest player", false, function(v)
	silentOn = v
	if v then pcall(silentHook) end
end, "combat")
slider(combatL, "Silent aim FOV", 20, 500, 140, function(n) silentFov = n end)

-- ============ SETTINGS ============
local th = card(setL, 70, "Theme colour")
label(th, "Theme colour", 11, 9, 200, 16, 13, WHITE, BOLD)
for i, h in {"7C5CFF", "2F8CFF", "F21D47", "13B981", "F59E0B"} do
	button(th, "", 11 + (i - 1) * 40, 34, 28, 26, function()
		ACCENT = hex(h)
		for _, f in themed do f() end
		notify("Theme", "Colour updated")
	end, hex(h))
end
info(setL, "Hide or show menu", "Right Ctrl", "keyboard")

local muted, volumes = false, {}
local function hush(o)
	if muted and o:IsA("Sound") and volumes[o] == nil then volumes[o], o.Volume = o.Volume, 0 end
end
connect(game.DescendantAdded, function(o) pcall(hush, o) end)
local function mute(v)
	muted = v
	if v then
		for _, r in {workspace, game:GetService("SoundService"), playerGui} do
			for _, o in r:GetDescendants() do hush(o) end
		end
	else
		for o, vol in volumes do o.Volume = vol end
		table.clear(volumes)
	end
end
toggle(setL, "Mute game audio", "Silences all game sounds", false, mute, "mute")

local rj = card(setR, 36, "Rejoin")
button(rj, "Rejoin server", 0, 0, 0, 36, function()
	confirm("Rejoin this game?", "You’ll leave this server and join again.", "Rejoin", function()
		game:GetService("TeleportService"):Teleport(game.PlaceId, player)
	end)
end).Size = UDim2.fromScale(1, 1)

local sh = card(setR, 36, "Server hop")
button(sh, "Server hop", 0, 0, 0, 36, function()
	confirm("Server hop?", "Join a different server of this game.", "Hop", function()
		local url = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100"
		local ok, res = pcall(function() return game:HttpGet(url) end)
		if ok then
			local data = game:GetService("HttpService"):JSONDecode(res)
			for _, s in (data.data or {}) do
				if s.id ~= game.JobId then
					game:GetService("TeleportService"):TeleportToPlaceInstance(game.PlaceId, s.id, player)
					return
				end
			end
		end
		notify("Server hop", "No server found")
	end)
end).Size = UDim2.fromScale(1, 1)

toggle(setR, "Keep menu on spawn", "Stays open after respawn", true, function() end, "settings")
toggle(setR, "Show notifications", "Toast popups on actions", true, function() end, "bell")
info(setL, "UI version", "FANTASY v1.0", "palette")
info(setL, "Device", UIS.TouchEnabled and "Touch" or "Desktop", "monitor")

local ul = card(setR, 36, "Unload")
ul.BackgroundTransparency = 1

local function unload()
	mute(false)
	core(true)
	cc:Destroy()
	blur:Destroy()
	for p in espObjs do clearEsp(p) end
	table.clear(espObjs)
	espFolder:Destroy()
	Lighting.ExposureCompensation, player.CameraMaxZoomDistance = exposure, zoom
	if saved.fx then
		Lighting.GlobalShadows = saved.shadows
		for _, e in saved.fx do e.Enabled = true end
	end
	workspace.CurrentCamera.FieldOfView, Lighting.ClockTime = fov, clock
	for _, c in connections do c:Disconnect() end
	gui:Destroy()
end
local function askUnload()
	confirm("Turn off FANTASY?", "Everything goes back to normal. Run the script again to reopen.", "Turn off", unload)
end
button(ul, "Unload FANTASY", 0, 0, 0, 36, askUnload, hex("5B3DF5")).Size = UDim2.fromScale(1, 1)

actionButton(prisonL, "Nightfall", "Tap to run Prison Life Nightfall", function()
	notify("Nightfall", "Loading Prison Life script...")
	local ok, err = pcall(function()
		loadstring(game:HttpGet("https://scriptblox.com/raw/Prison-Life-NightFall-232019"))()
	end)
	if not ok then notify("Nightfall", "Failed to load") warn(err) end
end, "prison")

connect(search:GetPropertyChangedSignal("Text"), function()
	local q = search.Text:lower():gsub("^%s+", ""):gsub("%s+$", "")
	for c, name in rows do
		local show = q == "" or name:find(q, 1, true) ~= nil
		c.Visible = show
	end
	if q ~= "" then
		for c, name in rows do
			if c.Visible and c.Parent.Parent ~= pages[current] then
				for n, p in pages do if c.Parent.Parent == p then select(n) break end end
				break
			end
		end
	end
end)

---------------- HEADER BUTTONS + ORB ----------------
local orb = new("ImageButton", {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0, 60, 0.5, 0),
	Size = dim(58, 58), BackgroundColor3 = BG, AutoButtonColor = false, Visible = false,
	Image = DECAL}, gui)
corner(orb, 29)
local ring = stroke(orb, ACCENT, 0, 2)
theme(function() ring.Color = ACCENT end)

local open = false
local function setOpen(v)
	open = v
	orb.Visible = not v
	if v then
		root.Visible, mainScale.Scale = true, fit() * 0.75
		tween(mainScale, 0.4, {Scale = fit()}, Enum.EasingStyle.Back)
	else
		local t = tween(mainScale, 0.2, {Scale = 0})
		t.Completed:Once(function() if not open then root.Visible = false end end)
	end
end
local moved = false
local from
drag(orb, function() from, moved = orb.Position, false end, function(_, d)
	if d.Magnitude > 6 then moved = true end
	orb.Position = from + dim(d.X, d.Y)
end)
connect(orb.Activated, function() if not moved then setOpen(true) end end)

local who = button(header, "", 490, 11, 30, 30, function() select("Home") end)
new("ImageLabel", {Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Image = HEAD}, who)
local inbox = box(main, 376, 48, 256, 226, CARD, 0, 12)
inbox.ZIndex, inbox.Visible, inbox.Active = 8, false, true
stroke(inbox, ACCENT, 0.3)
label(inbox, "Notifications", 12, 9, 150, 18, 14, WHITE, BOLD)
local list = new("ScrollingFrame", {Position = dim(10, 36), Size = dim(238, 182), BackgroundTransparency = 1,
	BorderSizePixel = 0, ScrollBarThickness = 3, CanvasSize = dim(0, 0),
	AutomaticCanvasSize = Enum.AutomaticSize.Y}, inbox)
new("UIListLayout", {Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder}, list)
refresh = function()
	for _, c in list:GetChildren() do
		if c:IsA("TextLabel") then c:Destroy() end
	end
	for i, msg in history do
		local l = label(list, msg, 0, 0, 230, 32, 11, WHITE)
		l.LayoutOrder, l.TextWrapped = i, true
	end
	if #history == 0 then label(list, "Nothing new yet.", 0, 0, 230, 30, 11, MUTED) end
end
button(inbox, "Clear", 190, 7, 56, 22, function() table.clear(history) refresh() end)
local bell = button(header, "", 526, 11, 30, 30, function()
	unread, badge.Visible = 0, false
	inbox.Visible = not inbox.Visible
	refresh()
end)
icon(bell, "bell", 7, 7, 16)
badge = label(bell, "", 20, -5, 15, 15, 9, WHITE, BOLD, true)
badge.BackgroundTransparency, badge.Visible = 0, false
corner(badge, 8)
theme(function() badge.BackgroundColor3 = ACCENT end)
icon(button(header, "", 562, 11, 30, 30, function() setOpen(false) end), "minus", 7, 7, 16)
icon(button(header, "", 598, 11, 30, 30, askUnload), "x", 7, 7, 16)

---------------- LIVE UPDATES ----------------
local frames, elapsed = 0, 0
connect(RS.RenderStepped, function(dt)
	frames += 1
	elapsed += dt
	edgeGrad.Rotation = (os.clock() * 45) % 360
	for i, o in blobs do
		o.b.Position = dim(o.x + math.sin(os.clock() * 0.5 + i * 2) * 50, o.y + math.cos(os.clock() * 0.4 + i) * 35)
	end
	ring.Transparency = 0.25 + 0.25 * math.sin(os.clock() * 3)
	if snow and root.Visible then
		for _, s in flakes do
			s.y = (s.y + s.v * dt * snowSpeed) % 360
			s.f.Position = dim(s.x + math.sin(os.clock() + s.v) * 6, s.y)
		end
	end
	if elapsed >= 0.5 then
		local f, p = math.round(frames / elapsed), math.round(player:GetNetworkPing() * 1000)
		fps.Text, ping.Text = f .. " fps", p .. " ms"
		mem.Text = math.round(Stats:GetTotalMemoryUsageMb()) .. " MB"
		count.Text = #Players:GetPlayers() .. " / " .. Players.MaxPlayers
		hudText.Text = f .. " FPS  |  " .. p .. " ms"
		frames, elapsed = 0, 0
	end
end)

---------------- CINEMATIC LOADER ----------------
select("Home")
core(false)
local top = playerGui
pcall(function()
	local cg = game:GetService("CoreGui")
	local old = cg:FindFirstChild("FantasyBoot")
	if old then old:Destroy() end
	local probe = Instance.new("ScreenGui")
	probe.Parent = cg
	probe:Destroy()
	top = cg
end)
local boot = new("ScreenGui", {Name = "FantasyBoot", ResetOnSpawn = false, DisplayOrder = 2147483647,
	ScreenInsets = Enum.ScreenInsets.None, IgnoreGuiInset = true}, top)
gui.Destroying:Connect(function() boot:Destroy() end)
task.spawn(function()
	local screen = new("Frame", {Size = UDim2.fromScale(1, 1), BackgroundColor3 = WHITE,
		BorderSizePixel = 0, Active = true}, boot)
	new("UIGradient", {Rotation = 55, Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, hex("070518")), ColorSequenceKeypoint.new(0.5, hex("2C1A7A")),
		ColorSequenceKeypoint.new(1, hex("071B45"))})}, screen)
	local sparks = {}
	for i = 1, 45 do
		local d = box(screen, 0, 0, 3, 3, rgb(180,195,255), math.random(20, 70) / 100, 2)
		table.insert(sparks, {d = d, x = math.random(), y = math.random(), v = math.random(3, 12) / 100})
	end
	local sparkLoop = connect(RS.RenderStepped, function(dt)
		for _, p in sparks do
			p.y = (p.y - p.v * dt) % 1
			p.d.Position = UDim2.fromScale(p.x, p.y)
		end
	end)
	local mid = box(screen, 0, 0, 440, 230, BG, 1)
	mid.AnchorPoint, mid.Position = Vector2.new(0.5, 0.5), UDim2.fromScale(0.5, 0.5)
	local view = workspace.CurrentCamera.ViewportSize
	local s = new("UIScale", {Scale = math.min(1.6, view.X / 480, view.Y / 270)}, mid)
	new("ImageLabel", {Position = dim(-45, -55), Size = dim(240, 240), BackgroundTransparency = 1,
		Image = "rbxassetid://8992230677", ScaleType = Enum.ScaleType.Slice,
		SliceCenter = Rect.new(99, 99, 99, 99), ImageColor3 = ACCENT}, mid)
	local spin = box(mid, 28, 18, 94, 94, hex("150F36"), 0, 47)
	local spinGrad = new("UIGradient", {Transparency = NumberSequence.new(0, 1)},
		stroke(spin, ACCENT:Lerp(WHITE, 0.25), 0, 3))
	logo(mid, 45, 35, 60)
	local orbit = {}
	for i = 1, 10 do orbit[i] = box(mid, 0, 0, 5, 5, rgb(120,200,255), i / 12, 3) end
	local name = label(mid, "FANTASY", 145, 35, 290, 40, 40, WHITE, BLACK)
	new("UIGradient", {Color = ColorSequence.new(WHITE, rgb(150,175,255))}, name)
	label(mid, "UNIVERSAL INTERFACE", 147, 79, 250, 16, 12, rgb(155,140,255), BOLD)
	local rail = box(mid, 20, 150, 400, 6, hex("261D58"))
	local fill = box(rail, 0, 0, 0, 6, ACCENT)
	local dot = box(rail, 0, -3, 12, 12, WHITE, 0, 6)
	stroke(dot, ACCENT, 0.45, 5)
	local status = label(mid, "", 20, 166, 250, 16, 12, MUTED)
	local pct = label(mid, "0%", 370, 166, 50, 16, 13, WHITE, BOLD)
	pct.TextXAlignment = Enum.TextXAlignment.Right
	label(mid, "UNIVERSAL  |  VERSION 1", 20, 208, 400, 16, 10, MUTED, BOLD, true)
	local t = 0
	while t < 1 and gui.Parent do
		local dt = RS.RenderStepped:Wait()
		t = math.min(1, t + dt / 3)
		local a = TS:GetValue(t, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut)
		fill.Size, dot.Position = UDim2.fromScale(a, 1), UDim2.new(a, -6, 0, -3)
		pct.Text = math.floor(a * 100) .. "%"
		status.Text = a < 0.35 and "Loading assets..." or a < 0.7 and "Building interface..."
			or a < 1 and "Adding the finishing touches..." or "Ready!"
		spinGrad.Rotation = (os.clock() * 260) % 360
		for i, d in orbit do
			local an = os.clock() * 2.4 - i * 0.28
			d.Position = dim(73 + math.cos(an) * 62, 63 + math.sin(an) * 62)
		end
	end
	if not gui.Parent then return end
	task.wait(0.35)
	mid:Destroy()

	local GREEN, RED, AMBER = rgb(60,215,135), rgb(255,75,95), rgb(255,190,90)
	local full = math.min(1.8, view.X * 0.6 / 340, view.Y / 300)
	local side = new("Frame", {Size = UDim2.fromScale(0.36, 1), BackgroundColor3 = WHITE, BorderSizePixel = 0}, screen)
	new("UIGradient", {Rotation = 70, Color = ColorSequence.new(ACCENT, hex("101A5C"))}, side)
	local function holder(parent, x, w, h)
		local f = new("Frame", {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(x, 0.5),
			Size = dim(w, h), BackgroundTransparency = 1}, parent)
		local sc = new("UIScale", {Scale = 0}, f)
		tween(sc, 0.45, {Scale = full}, Enum.EasingStyle.Back)
		return f
	end
	local brand = holder(side, 0.5, 180, 220)
	logo(brand, 56, 0, 68)
	label(brand, "FANTASY", 0, 64, 180, 28, 26, WHITE, BLACK, true)
	label(brand, "UNIVERSAL V1", 0, 94, 180, 14, 10, WHITE, BOLD, true)
	local pic = new("ImageLabel", {Position = dim(62, 126), Size = dim(56, 56), Image = HEAD,
		BackgroundColor3 = BG}, brand)
	corner(pic, 28)
	stroke(pic, WHITE, 0.2, 2)
	label(brand, player.DisplayName, 0, 190, 180, 18, 14, WHITE, BOLD, true)

	local form = holder(screen, 0.68, 292, 224)
	label(form, "Unlock your menu", 0, 0, 292, 28, 24, WHITE, BLACK)
	label(form, "Paste your access key to continue.", 0, 32, 292, 16, 12, MUTED)
	local field = box(form, 0, 60, 292, 44, hex("211750"), 0, 11)
	local fieldLine = stroke(field, ACCENT, 0.3, 1.5)
	icon(field, "key", 12, 14, 16, MUTED)
	local input = new("TextBox", {Position = dim(38, 0), Size = dim(244, 44), BackgroundTransparency = 1,
		Text = "", PlaceholderText = "Your key", PlaceholderColor3 = MUTED, TextColor3 = WHITE, Font = BOLD,
		TextSize = 14, ClearTextOnFocus = false, ClipsDescendants = true,
		TextXAlignment = Enum.TextXAlignment.Left}, field)
	local status = label(form, "", 0, 110, 292, 18, 11, MUTED)
	local function say(msg, color) status.Text, status.TextColor3 = msg, color or MUTED end

	local verifyButton = button(form, "Verify key", 0, 134, 292, 42, nil, ACCENT)
	local mark = icon(verifyButton, "lock", 94, 13, 16)
	local canSave = writefile and readfile and isfile
	local busy, remember, FILE = false, false, "fantasy_key.txt"

	local function shake()
		fieldLine.Color = RED
		task.spawn(function()
			for _, x in {-12, 11, -8, 6, -3, 0} do
				tween(form, 0.04, {Position = UDim2.new(0.68, x, form.Position.Y.Scale, 0)})
				task.wait(0.045)
			end
		end)
	end
	local function verify()
		if busy or not form.Parent then return end
		local key = input.Text:gsub("%s", ""):upper()
		if key == "" then say("Enter a key first.", AMBER) shake() return end
		busy = true
		say("Checking your key...")
		mark.Image = "rbxassetid://" .. ICON.loader
		local spinner = TS:Create(mark, TweenInfo.new(0.8, Enum.EasingStyle.Linear,
			Enum.EasingDirection.Out, -1), {Rotation = 360})
		spinner:Play()
		task.wait(0.8)
		spinner:Cancel()
		mark.Rotation = 0
		if not form.Parent then return end
		if not KEYS[key] then
			mark.Image = "rbxassetid://" .. ICON.lock
			say("Wrong key. Check it and try again.", RED)
			shake()
			busy = false
			return
		end
		mark.Image = "rbxassetid://" .. ICON.check
		fieldLine.Color, verifyButton.BackgroundColor3 = GREEN, GREEN
		say("Access granted. Welcome!", GREEN)
		if canSave then pcall(function() writefile(FILE, remember and key or "") end) end
		task.wait(0.8)
		if not gui.Parent then return end
		sparkLoop:Disconnect()
		boot:Destroy()
		core(true)
		setOpen(true)
		connect(UIS.InputBegan, function(i, typing)
			if not typing and i.KeyCode == Enum.KeyCode.RightControl then setOpen(not open) end
		end)
		notify("FANTASY unlocked", "Welcome back, " .. player.DisplayName)
	end
	connect(verifyButton.Activated, verify)
	connect(input.Focused, function()
		if UIS.TouchEnabled then tween(form, 0.25, {Position = UDim2.fromScale(0.68, 0.32)}) end
	end)
	connect(input.FocusLost, function(enter)
		tween(form, 0.25, {Position = UDim2.fromScale(0.68, 0.5)})
		if enter then verify() end
	end)
	local get = button(form, "Get key", 0, 184, canSave and 142 or 292, 36, function()
		if setclipboard then
			setclipboard(KEY_LINK)
			say("Link copied. Open it in your browser.", GREEN)
		else
			say(KEY_LINK, WHITE)
		end
	end)
	icon(get, "copy", 14, 11, 14)
	local quit = button(screen, "", 0, 0, 30, 30, unload)
	quit.Position = UDim2.new(1, -72, 0, 22)
	icon(quit, "x", 7, 7, 16)
	if canSave then
		local save
		save = button(form, "Remember: off", 150, 184, 142, 36, function()
			remember = not remember
			save.Text = remember and "Remember: on" or "Remember: off"
		end)
		pcall(function()
			if isfile(FILE) and readfile(FILE) ~= "" then
				input.Text, remember, save.Text = readfile(FILE), true, "Remember: on"
				task.delay(0.6, verify)
			end
		end)
	end
end)
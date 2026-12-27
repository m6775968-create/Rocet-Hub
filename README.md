-- 🔵 ROCER HUB v2.7 | FTAP
-- v19: ФИКС ЛИМИТА: как только спавн не прошёл (CanSpawnToy=false или сервер не выдал вещь),
--      скрипт ПОЛНОСТЬЮ отключает спавн (limitReached) и до конца сессии берёт недостающие
--      вещи С КАРТЫ: проход по папкам игрушек игроков + глубокий скан всего Workspace,
--      с ретраями SetNetworkOwner + телепорта (3 попытки), метка RocerSpiderPart, корректное удаление.
-- v18: ТРИПОД v4: ×3 выше (ноги 3×лестница, тонкий stretch ×2), купол-полусфера (6+6 паллет, загиб вниз),
--      фонарь-ГЛАЗ спереди + маяк сверху (lamp/lantern/torch + неон), кабина Grass box, езда ПОД куполом.
-- Шахед: дельта-крылья, кили, винт. Паук 4×2. Take Me (Ride) -> WASD / джойстик.
-- F5 спавн • F6 вещи • F7 follow • F8 взять • F9 слезть • F10 удалить • F11 anti-grab

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local player = Players.LocalPlayer
local camera = Workspace.CurrentCamera
local PlayerGui = player:WaitForChild("PlayerGui")
for _, n in ipairs({"RocerHub", "SpiderGUI", "RocerNotifs"}) do
	if PlayerGui:FindFirstChild(n) then PlayerGui[n]:Destroy() end
end
if Workspace:FindFirstChild("LadderSpider") then Workspace.LadderSpider:Destroy() end

local T = {
	bg = Color3.fromRGB(18,18,18), side = Color3.fromRGB(12,12,12), card = Color3.fromRGB(26,26,26),
	el = Color3.fromRGB(34,34,34), border = Color3.fromRGB(42,42,42), accent = Color3.fromRGB(66,135,245),
	gold = Color3.fromRGB(245,200,80), text = Color3.fromRGB(240,240,240), gray = Color3.fromRGB(150,150,150),
	good = Color3.fromRGB(90,220,130), bad = Color3.fromRGB(240,90,90), ember = Color3.fromRGB(255,110,40),
	notifBg = Color3.fromRGB(12,18,34), notifBar = Color3.fromRGB(30,40,70),
}
local function corner(o,r) local c=Instance.new("UICorner",o) c.CornerRadius=UDim.new(0,r) return c end
local function stroke(o,col) local s=Instance.new("UIStroke",o) s.Color=col s.Thickness=1 return s end
local function lbl(parent,text,size,color,bold,x,y)
	local l=Instance.new("TextLabel",parent) l.BackgroundTransparency=1 l.Text=text l.TextSize=size l.TextColor3=color
	l.Font=bold and Enum.Font.GothamBold or Enum.Font.Gotham l.Position=x l.Size=y l.TextXAlignment="Left" l.TextTruncate="AtEnd"
	return l
end

local gui=Instance.new("ScreenGui") gui.Name="RocerHub" gui.ResetOnSpawn=false gui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling gui.DisplayOrder=50 gui.Parent=PlayerGui
local Main=Instance.new("Frame",gui) Main.AnchorPoint=Vector2.new(0.5,0.5) Main.Position=UDim2.new(0.5,0,0.5,0) Main.Size=UDim2.new(0,680,0,440) Main.BackgroundColor3=T.bg Main.BorderSizePixel=0 corner(Main,10) stroke(Main,T.border)
local vp=camera.ViewportSize
local mainScale=math.min(1,(vp.X-16)/700,(vp.Y-16)/460)
if mainScale<1 then local s=Instance.new("UIScale",Main) s.Scale=mainScale end
local Sidebar=Instance.new("Frame",Main) Sidebar.Size=UDim2.new(0,56,1,-26) Sidebar.BackgroundColor3=T.side Sidebar.BorderSizePixel=0 corner(Sidebar,10)
local tabList=Instance.new("Frame",Sidebar) tabList.Position=UDim2.new(0,0,0,10) tabList.Size=UDim2.new(1,0,1,-14) tabList.BackgroundTransparency=1
local tl=Instance.new("UIListLayout",tabList) tl.Padding=UDim.new(0,6) tl.HorizontalAlignment=Enum.HorizontalAlignment.Center
local Header=Instance.new("Frame",Main) Header.Position=UDim2.new(0,56,0,0) Header.Size=UDim2.new(1,-56,0,64) Header.BackgroundTransparency=1
local TitleLbl=lbl(Header,"Home",17,T.text,true,UDim2.new(0,16,0,8),UDim2.new(0.4,0,0,24))
local Subtitle=lbl(Header,"Rocer Hub загружен",12,T.gray,false,UDim2.new(0,16,0,34),UDim2.new(0.4,0,0,20))
local SearchBox=Instance.new("Frame",Header) SearchBox.Position=UDim2.new(0.45,0,0,16) SearchBox.Size=UDim2.new(0.55,-60,0,32) SearchBox.BackgroundColor3=T.el SearchBox.BorderSizePixel=0 corner(SearchBox,6) stroke(SearchBox,T.border)
local SearchTxt=Instance.new("TextBox",SearchBox) SearchTxt.Position=UDim2.new(0,12,0,0) SearchTxt.Size=UDim2.new(1,-24,1,0) SearchTxt.BackgroundTransparency=1 SearchTxt.PlaceholderText="Search" SearchTxt.Text="" SearchTxt.TextColor3=T.text SearchTxt.TextSize=14 SearchTxt.Font=Enum.Font.Gotham SearchTxt.TextXAlignment="Left"
local dragIcon=lbl(Header,"::",22,T.gray,true,UDim2.new(1,-36,0,18),UDim2.new(0,28,0,28)) dragIcon.TextXAlignment="Center"
local Content=Instance.new("ScrollingFrame",Main) Content.Position=UDim2.new(0,56,0,64) Content.Size=UDim2.new(1,-56,1,-90) Content.BackgroundTransparency=1 Content.BorderSizePixel=0 Content.ScrollBarThickness=4 Content.ScrollBarImageColor3=T.accent Content.CanvasSize=UDim2.new(0,0,0,0)
local Footer=Instance.new("Frame",Main) Footer.Position=UDim2.new(0,0,1,-26) Footer.Size=UDim2.new(1,0,0,26) Footer.BackgroundColor3=T.side Footer.BorderSizePixel=0
local footTxt=Instance.new("TextLabel",Footer) footTxt.BackgroundTransparency=1 footTxt.Size=UDim2.new(1,0,1,0) footTxt.Text="Rocer Hub v2.7 | FTAP" footTxt.TextColor3=T.gray footTxt.Font=Enum.Font.GothamBold footTxt.TextSize=12
local dragging,dragStart,mainStart=false,nil,nil
Header.InputBegan:Connect(function(i)
	if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
		local sp=SearchBox.AbsolutePosition
		if i.Position.X>sp.X-4 and i.Position.Y>sp.Y-4 and i.Position.Y<sp.Y+SearchBox.AbsoluteSize.Y+4 then return end
		dragging=true dragStart=i.Position mainStart=Main.Position
	end
end)
UserInputService.InputChanged:Connect(function(i)
	if dragging and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
		local d=i.Position-dragStart
		Main.Position=UDim2.new(mainStart.X.Scale,mainStart.X.Offset+d.X,mainStart.Y.Scale,mainStart.Y.Offset+d.Y)
	end
end)
UserInputService.InputEnded:Connect(function(i)
	if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dragging=false end
end)

local Hub={tabs={},current=nil}
local activeDropdown=nil
local function closeDropdown() if activeDropdown then activeDropdown:Destroy() activeDropdown=nil end end
local function refreshPage(tab)
	for ci,col in ipairs(tab.cols) do
		local h=8
		for _,c in ipairs(col:GetChildren()) do
			if c:IsA("Frame") and c.Name=="Card" then
				c.Position=UDim2.new(0,0,0,h)
				h+=c.Size.Y.Offset+10
			end
		end
		tab.colH[ci]=h
	end
	Content.CanvasSize=UDim2.new(0,0,0,math.max(tab.colH[1],tab.colH[2])+10)
end
local function applyFilter(tab)
	local q=SearchTxt.Text:lower()
	for _,sec in ipairs(tab.sections) do
		for _,el in ipairs(sec.elements) do
			el.frame.Visible=(q=="" or el.name:find(q,1,true)~=nil) and not el.tabHidden
		end
		sec:Relayout()
	end
	refreshPage(tab)
end
SearchTxt:GetPropertyChangedSignal("Text"):Connect(function() closeDropdown() if Hub.current then applyFilter(Hub.current) end end)

function Hub.NewTab(name,icon)
	local tab={name=name,sections={},cols={},colH={8,8}}
	local btn=Instance.new("TextButton",tabList) btn.Size=UDim2.new(0,44,0,44) btn.BackgroundColor3=Color3.fromRGB(0,0,0) btn.BackgroundTransparency=1 btn.Text="" corner(btn,8)
	local ic=lbl(btn,icon or "*",20,T.accent,false,UDim2.new(0,0,0,0),UDim2.new(1,0,1,0)) ic.TextXAlignment="Center" ic.TextYAlignment="Center"
	local bar=Instance.new("Frame",btn) bar.Size=UDim2.new(0,3,0,22) bar.Position=UDim2.new(0,0,0.5,-11) bar.BackgroundColor3=T.accent bar.BorderSizePixel=0 bar.Visible=false corner(bar,2)
	tab.btn,tab.bar,tab.ic=btn,bar,ic
	local page=Instance.new("Frame",Content) page.Size=UDim2.new(1,0,1,0) page.BackgroundTransparency=1 page.Visible=false tab.page=page
	for ci=1,2 do
		local col=Instance.new("Frame",page) col.Name="Col"..ci col.Position=UDim2.new((ci-1)*0.5,ci==1 and 4 or 2,0,0) col.Size=UDim2.new(0.5,-6,1,0) col.BackgroundTransparency=1 tab.cols[ci]=col
	end
	btn.MouseButton1Click:Connect(function() Hub.Select(tab) end)
	table.insert(Hub.tabs,tab)
	if not Hub.current then Hub.Select(tab) end
	return tab
end
function Hub.Select(tab)
	closeDropdown() Hub.current=tab
	for _,t in ipairs(Hub.tabs) do
		t.page.Visible=(t==tab) t.bar.Visible=(t==tab)
		t.btn.BackgroundColor3=(t==tab) and Color3.fromRGB(30,30,30) or Color3.fromRGB(0,0,0)
		t.btn.BackgroundTransparency=(t==tab) and 0 or 1
		t.ic.TextTransparency=(t==tab) and 0 or 0.45
	end
	TitleLbl.Text=tab.name footTxt.Text="Rocer Hub v2.7 | "..tab.name
	applyFilter(tab)
end
function Hub.NewSection(tab,title,icon,forceCol)
	local ci=forceCol or ((tab.colH[1]<=tab.colH[2]) and 1 or 2)
	local col=tab.cols[ci]
	local card=Instance.new("Frame",col) card.Name="Card" card.Size=UDim2.new(1,0,0,40) card.BackgroundColor3=T.card card.BorderSizePixel=0 corner(card,8) stroke(card,T.border)
	local sic=lbl(card,icon or "-",16,T.gold,false,UDim2.new(0,10,0,0),UDim2.new(0,24,0,40)) sic.TextYAlignment="Center"
	lbl(card,title,15,T.text,true,UDim2.new(0,38,0,0),UDim2.new(1,-80,0,40)).TextYAlignment="Center"
	local chev=Instance.new("TextButton",card) chev.Size=UDim2.new(0,32,0,32) chev.Position=UDim2.new(1,-36,0,4) chev.BackgroundTransparency=1 chev.Text="v" chev.TextColor3=T.gray chev.TextSize=16 chev.Font=Enum.Font.GothamBold
	local content=Instance.new("Frame",card) content.Name="Content" content.Position=UDim2.new(0,8,0,42) content.Size=UDim2.new(1,-16,0,0) content.BackgroundTransparency=1
	local sec={elements={},content=content,card=card,collapsed=false,tab=tab}
	function sec:Relayout()
		local y=0
		for _,el in ipairs(self.elements) do
			if el.frame.Visible then el.frame.Position=UDim2.new(0,0,0,y) y+=el.h+6 end
		end
		local ch=math.max(0,y-6)
		content.Size=UDim2.new(1,-16,0,ch)
		card.Size=UDim2.new(1,0,0,self.collapsed and 40 or (48+ch))
		refreshPage(self.tab)
	end
	chev.MouseButton1Click:Connect(function()
		closeDropdown() sec.collapsed=not sec.collapsed content.Visible=not sec.collapsed
		chev.Text=sec.collapsed and "^" or "v" sec:Relayout()
	end)
	table.insert(tab.sections,sec)
	return sec
end
local function register(sec,frame,h,name)
	local rec={frame=frame,h=h,name=name:lower(),tabHidden=false}
	table.insert(sec.elements,rec) sec:Relayout() return rec
end
function Hub.NewToggle(sec,name,def,cb)
	local row=Instance.new("Frame",sec.content) row.Size=UDim2.new(1,0,0,28) row.BackgroundTransparency=1
	local box=Instance.new("TextButton",row) box.Size=UDim2.new(0,22,0,22) box.Position=UDim2.new(0,2,0,3) box.BackgroundColor3=T.el box.BorderSizePixel=0 box.Text="" corner(box,6) stroke(box,T.border)
	local chk=lbl(box,"✓",14,Color3.fromRGB(255,255,255),true,UDim2.new(0,0,0,0),UDim2.new(1,0,1,0)) chk.TextXAlignment="Center" chk.TextYAlignment="Center"
	lbl(row,name,14,T.text,false,UDim2.new(0,32,0,0),UDim2.new(1,-34,0,28)).TextYAlignment="Center"
	local state=def or false
	local function apply() box.BackgroundColor3=state and T.accent or T.el chk.Visible=state end
	apply()
	box.MouseButton1Click:Connect(function() state=not state apply() if cb then cb(state) end end)
	register(sec,row,28,name)
	return {Set=function(v) state=v apply() end,Get=function() return state end}
end
function Hub.NewButton(sec,name,cb)
	local b=Instance.new("TextButton",sec.content) b.Size=UDim2.new(1,0,0,30) b.BackgroundColor3=T.el b.BorderSizePixel=0 b.Text=name b.TextColor3=T.text b.TextSize=13 b.Font=Enum.Font.GothamMedium corner(b,6) stroke(b,T.border)
	b.MouseButton1Click:Connect(function() if cb then cb() end end)
	register(sec,b,30,name) return b
end
function Hub.NewSlider(sec,name,min,max,def,cb)
	local row=Instance.new("Frame",sec.content) row.Size=UDim2.new(1,0,0,26) row.BackgroundColor3=T.el row.BorderSizePixel=0 corner(row,6) stroke(row,T.border)
	local fill=Instance.new("Frame",row) fill.BackgroundColor3=T.accent fill.BorderSizePixel=0 corner(fill,6)
	local lab=Instance.new("TextLabel",row) lab.BackgroundTransparency=1 lab.Size=UDim2.new(1,0,1,0) lab.TextColor3=T.text lab.Font=Enum.Font.GothamBold lab.TextSize=12
	local val=def
	local function apply() local pct=(val-min)/(max-min) fill.Size=UDim2.new(pct,0,1,0) lab.Text=name..": "..val end
	apply()
	local sliding=false
	local function setFromX(px)
		local pct=math.clamp((px-row.AbsolutePosition.X)/row.AbsoluteSize.X,0,1)
		val=math.floor(min+(max-min)*pct+0.5) apply() if cb then cb(val) end
	end
	row.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then sliding=true setFromX(i.Position.X) end end)
	UserInputService.InputChanged:Connect(function(i) if sliding and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then setFromX(i.Position.X) end end)
	UserInputService.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then sliding=false end end)
	register(sec,row,26,name)
	return {Set=function(v) val=v apply() end}
end
function Hub.NewLabel(sec,text) local l=lbl(sec.content,text,12,T.gray,false,UDim2.new(0,2,0,0),UDim2.new(1,-4,0,20)) local rec=register(sec,l,20,text) return l,rec end
function Hub.NewImage(sec,height,url) local img=Instance.new("ImageLabel",sec.content) img.Size=UDim2.new(1,0,0,height) img.BackgroundTransparency=1 img.Image=url img.ScaleType=Enum.ScaleType.Fit register(sec,img,height,"avatar") return img end
function Hub.NewDropdown(sec,name,options,def,cb)
	local row=Instance.new("Frame",sec.content) row.Size=UDim2.new(1,0,0,30) row.BackgroundColor3=T.el row.BorderSizePixel=0 corner(row,6) stroke(row,T.border)
	lbl(row,name,12,T.gray,false,UDim2.new(0,10,0,0),UDim2.new(0.38,0,1,0)).TextYAlignment="Center"
	local btn=Instance.new("TextButton",row) btn.Position=UDim2.new(0.38,0,0,0) btn.Size=UDim2.new(0.62,-8,1,0) btn.BackgroundTransparency=1 btn.Text=options[def] or "None" btn.TextColor3=T.text btn.TextSize=12 btn.Font=Enum.Font.GothamMedium btn.TextTruncate=Enum.TextTruncate.AtEnd
	local current=def or 1
	register(sec,row,30,name)
	local function open()
		closeDropdown()
		local panel=Instance.new("Frame",Main) panel.BackgroundColor3=T.card panel.BorderSizePixel=0 panel.ZIndex=60 corner(panel,6) stroke(panel,T.accent)
		local pos=(row.AbsolutePosition-Main.AbsolutePosition)/mainScale
		panel.Position=UDim2.new(0,pos.X,0,pos.Y+32)
		panel.Size=UDim2.new(0,row.AbsoluteSize.X/mainScale,0,math.min(#options*26+8,190))
		local sf=Instance.new("ScrollingFrame",panel) sf.Size=UDim2.new(1,-8,1,-8) sf.Position=UDim2.new(0,4,0,4) sf.BackgroundTransparency=1 sf.BorderSizePixel=0 sf.ScrollBarThickness=4 sf.ScrollBarImageColor3=T.accent sf.CanvasSize=UDim2.new(0,0,0,#options*26) sf.ZIndex=61
		for i,opt in ipairs(options) do
			local ob=Instance.new("TextButton",sf) ob.Size=UDim2.new(1,0,0,26) ob.Position=UDim2.new(0,0,0,(i-1)*26) ob.BackgroundColor3=(i==current) and T.accent or T.el ob.BackgroundTransparency=(i==current) and 0 or 0.35 ob.BorderSizePixel=0 ob.Text="  "..opt ob.TextColor3=T.text ob.TextSize=12 ob.Font=Enum.Font.Gotham ob.TextXAlignment=Enum.TextXAlignment.Left ob.TextTruncate=Enum.TextTruncate.AtEnd ob.ZIndex=62 corner(ob,4)
			ob.MouseButton1Click:Connect(function() current=i btn.Text=opt closeDropdown() if cb then cb(i,opt) end end)
		end
		activeDropdown=panel
	end
	btn.MouseButton1Click:Connect(open)
	return {
		Set=function(i) current=math.clamp(i,1,#options) btn.Text=options[current] end,
		Get=function() return current end,
		Refresh=function(newOpts) options=newOpts current=math.clamp(current,1,math.max(1,#options)) btn.Text=options[current] or "None" closeDropdown() end,
	}
end
function Hub.setStatus(t) Subtitle.Text=t end
UserInputService.InputBegan:Connect(function(i)
	if not activeDropdown then return end
	if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
		local p,s=activeDropdown.AbsolutePosition,activeDropdown.AbsoluteSize
		if i.Position.X<p.X or i.Position.X>p.X+s.X or i.Position.Y<p.Y or i.Position.Y>p.Y+s.Y then closeDropdown() end
	end
end)

-- ═══════════ УВЕДОМЛЕНИЯ ═══════════
local NotifGui=Instance.new("ScreenGui") NotifGui.Name="RocerNotifs" NotifGui.ResetOnSpawn=false NotifGui.DisplayOrder=60 NotifGui.Parent=PlayerGui
local notifHolder=Instance.new("Frame",NotifGui) notifHolder.BackgroundTransparency=1 notifHolder.Size=UDim2.new(1,0,1,0)
local notifs={}
local function restackNotifs()
	for i,n in ipairs(notifs) do
		TweenService:Create(n.frame,TweenInfo.new(0.25,Enum.EasingStyle.Quad),{Position=UDim2.new(1,-336,0,70+(i-1)*112)}):Play()
	end
end
local function Notify(title,text,dur)
	dur=dur or 4
	local f=Instance.new("Frame",notifHolder)
	f.Position=UDim2.new(1,40,0,70)
	f.Size=UDim2.new(0,320,0,100)
	f.BackgroundColor3=T.notifBg f.BorderSizePixel=0
	corner(f,10) stroke(f,T.accent)
	local ic=Instance.new("Frame",f) ic.Position=UDim2.new(0,12,0,14) ic.Size=UDim2.new(0,26,0,26) ic.BackgroundColor3=T.accent ic.BorderSizePixel=0 corner(ic,13)
	local icT=lbl(ic,"R",14,Color3.fromRGB(255,255,255),true,UDim2.new(0,0,0,0),UDim2.new(1,0,1,0)) icT.TextXAlignment="Center" icT.TextYAlignment="Center"
	lbl(f,title,15,T.text,true,UDim2.new(0,46,0,10),UDim2.new(1,-56,0,22))
	local bd=lbl(f,text,12,T.gray,false,UDim2.new(0,46,0,34),UDim2.new(1,-56,0,44))
	bd.TextWrapped=true bd.TextTruncate=Enum.TextTruncate.None
	local barBg=Instance.new("Frame",f) barBg.Position=UDim2.new(0,10,1,-12) barBg.Size=UDim2.new(1,-20,0,4) barBg.BackgroundColor3=T.notifBar barBg.BorderSizePixel=0 corner(barBg,2)
	local bar=Instance.new("Frame",barBg) bar.Size=UDim2.new(1,0,1,0) bar.BackgroundColor3=T.accent bar.BorderSizePixel=0 corner(bar,2)
	local rec={frame=f}
	table.insert(notifs,rec)
	restackNotifs()
	TweenService:Create(bar,TweenInfo.new(dur,Enum.EasingStyle.Linear),{Size=UDim2.new(0,0,1,0)}):Play()
	task.delay(dur,function()
		local idx=table.find(notifs,rec)
		if idx then table.remove(notifs,idx) end
		local y=f.Position.Y.Offset
		TweenService:Create(f,TweenInfo.new(0.25),{Position=UDim2.new(1,40,0,y)}):Play()
		task.wait(0.26)
		f:Destroy()
		restackNotifs()
	end)
	return f
end

-- ═══════════ ПАУК / ШАХЕД / ТРИПОД ═══════════
local TWO_PI,BODY_W,WALK_SPEED
local modelKind,FLY_SPEED,flightHeight="spider",30,14
local spider,body,rpSpider,groundUnder,bodyPos,bodyYcur,yaw
local riding,carried,frozen,followMode,fetchMode,liftPhase,phaseT
local sdPhase,sdT,sdFrom,sdMid,sdTo,pendingDelete
local stats,sessionStart,fpsSmooth,setStatus,getPlayerHRP
local recordDecor,applyDecor,tryCloneToy
local rayGround,getMoveWorld,updateFrame,spawnItems,setFrozen
local deleteSpider,requestDelete,liftMe,dismount,safeSpawn
local followTog,spiderTog,antiTog
local destroyToyServer,serverSetOwner
do
	TWO_PI=math.pi*2
	local UPPER_LEN,FOOT_LEN=16,14
	local LEG_ANGLES={45,135,225,315}
	local HIP_R,HIP_Y=5.2,0.3
	WALK_SPEED=16
	BODY_W=11.2
	-- ТРИПОД v4: геометрия/гейт
	local TR_LEG_ANGLES={0,120,240}
	local TR_TILT=30
	local TR_SWING=TWO_PI*0.30
	local TR_FOOT_R,TR_DROP,trRideY=6,7,3
	local TR_STRETCH=2
	local eyeGlows={}
	local HIP_HOR,NOM_DROP,R_P,NOM_BODY_H
	local function recalcGeom()
		HIP_HOR=UPPER_LEN*math.cos(math.rad(15))+FOOT_LEN*math.cos(math.rad(65))
		NOM_DROP=UPPER_LEN*math.sin(math.rad(15))+FOOT_LEN*math.sin(math.rad(65))
		R_P=HIP_R+HIP_HOR
		NOM_BODY_H=NOM_DROP-HIP_Y
	end
	recalcGeom()
	local SWING_DUR=TWO_PI*0.35
	spider,body=nil,nil
	local legs={}
	rpSpider=nil
	groundUnder=0
	bodyPos=Vector3.new(0,0,0)
	bodyYcur=0
	yaw=0
	local gaitT,amp=0,0
	local pitchCur,rollCur=0,0
	riding,carried,frozen=false,false,false
	followMode,fetchMode=false,false
	liftPhase,phaseT=0,0
	local boardStart=Vector3.new(0,0,0)
	local liftFrom=Vector3.new(0,0,0)
	local RIDING_Y=3.0
	local propAngle,bankCur,pitchS,hoverT=0,0,0,0
	local SH_RIDE_Y,SH_RIDE_Z=3,0
	local lastStepStatus=""
	sdPhase,sdT=0,0
	sdFrom,sdMid,sdTo=Vector3.new(),Vector3.new(),Vector3.new()
	pendingDelete=false
	local armUpperC,armFootC=40,10
	stats={spawns=0,lifts=0,effects=0,blocked=0,toggles=0,rockets=0}
	sessionStart=os.clock()
	fpsSmooth=60
	setStatus=Hub.setStatus
	function getPlayerHRP()
		local char=player.Character
		return char and char:FindFirstChild("HumanoidRootPart") or nil
	end
	local function smooth(t) return t*t*(3-2*t) end
	function recordDecor(parts,rootCF)
		local decor={} local inv=rootCF:Inverse()
		for _,p in ipairs(parts) do table.insert(decor,{part=p,off=inv*p.CFrame}) end
		return decor
	end
	function applyDecor(decor,cf) for _,d in ipairs(decor) do d.part.CFrame=cf*d.off end end
	local function partsBBox(parts)
		local minv,maxv=nil,nil
		for _,p in ipairs(parts) do
			local cf,h=p.CFrame,p.Size*0.5
			for _,sx in ipairs({-1,1}) do for _,sy in ipairs({-1,1}) do for _,sz in ipairs({-1,1}) do
				local c=(cf*CFrame.new(sx*h.X,sy*h.Y,sz*h.Z)).Position
				if not minv then minv,maxv=c,c
				else
					minv=Vector3.new(math.min(minv.X,c.X),math.min(minv.Y,c.Y),math.min(minv.Z,c.Z))
					maxv=Vector3.new(math.max(maxv.X,c.X),math.max(maxv.Y,c.Y),math.max(maxv.Z,c.Z))
				end
			end end end
		end
		if not minv then return Vector3.new(),Vector3.new() end
		return (minv+maxv)*0.5,(maxv-minv)
	end
	local function collectParts(d)
		local parts={}
		for _,p in ipairs(d:GetDescendants()) do if p:IsA("BasePart") then table.insert(parts,p) end end
		if d:IsA("BasePart") then table.insert(parts,d) end
		return parts
	end
	local function prepareClone(clone)
		local parts={}
		for _,d in ipairs(clone:GetDescendants()) do
			if d:IsA("BasePart") then d.Anchored=true d.CanCollide=false d.Massless=true table.insert(parts,d)
			elseif d:IsA("Script") or d:IsA("LocalScript") then d:Destroy() end
		end
		if clone:IsA("BasePart") then clone.Anchored=true clone.CanCollide=false clone.Massless=true table.insert(parts,clone) end
		return parts
	end
	local LADDER_NAMES={"ladder","stepladder"}
	local PALLET_NAMES={"pallet","wooden pallet","palletwood","woodpallet"}
	local BALL_NAMES={"ball","beachball","soccerball"}
	local GRASS_NAMES={"grass box","grassbox","grass"}
	local GLOW_NAMES={"lamp","lantern","torch","light","glow","neon","candle","campfire"}
	local toyCache={}
	local function toySizeOK(d)
		local parts=collectParts(d) if #parts==0 then return false end
		local _,sz=partsBBox(parts) local m=math.max(sz.X,sz.Y,sz.Z) return m>=2 and m<=40
	end
	local function getToyTemplate(kind,names)
		local c=toyCache[kind] if c and c.Parent then return c end
		local ok,found=pcall(function()
			for _,loc in ipairs({ReplicatedStorage,Workspace}) do
				for _,d in ipairs(loc:GetDescendants()) do
					if (d:IsA("Model") or d:IsA("BasePart")) then
						local nl=d.Name:lower() local match=false
						for _,name in ipairs(names) do if nl:find(name,1,true) then match=true break end end
						if match then
							if not (spider and d:IsDescendantOf(spider)) then
								local rp=d
								if d:IsA("Model") then rp=d.PrimaryPart or d:FindFirstChildWhichIsA("BasePart") end
								local char=player.Character
								if rp and not (char and d:IsDescendantOf(char)) and toySizeOK(d) then return d end
							end
						end
					end
				end
			end
			return nil
		end)
		local result=(ok and found) or nil
		if result then toyCache[kind]=result end
		return result
	end
	local function normalizeAndScale(parts,targetLen,flat)
		if #parts==0 then return false end
		local center,size=partsBBox(parts)
		local dims={size.X,size.Y,size.Z}
		if dims[1]<=0 or dims[2]<=0 or dims[3]<=0 then return false end
		local li,ti=1,1
		for i=2,3 do if dims[i]>dims[li] then li=i end if dims[i]<dims[ti] then ti=i end end
		if li==ti then return false end
		local Xi,Yi,Zi
		if flat then
			Yi=ti local rest={}
			for i=1,3 do if i~=ti then table.insert(rest,i) end end
			if dims[rest[1]]>=dims[rest[2]] then Zi,Xi=rest[1],rest[2] else Zi,Xi=rest[2],rest[1] end
		else
			Zi,Yi,Xi=li,ti,6-li-ti
		end
		local AV={Vector3.new(1,0,0),Vector3.new(0,1,0),Vector3.new(0,0,1)}
		local Xv,Yv,Zv=AV[Xi],AV[Yi],AV[Zi]
		if Yv:Cross(Zv):Dot(Xv)<0 then Xv=-Xv end
		local M=CFrame.fromMatrix(center,Xv,Yv,Zv)
		local base=M:Inverse()
		for _,p in ipairs(parts) do p.CFrame=base*p.CFrame end
		local s=targetLen/dims[Zi]
		for _,p in ipairs(parts) do p.Size=p.Size*s p.CFrame=CFrame.new(p.CFrame.Position*s)*p.CFrame.Rotation end
		local c2=partsBBox(parts)
		local delta=flat and (Vector3.new(0,0,0)-c2) or (Vector3.new(0,0,targetLen/2)-c2)
		for _,p in ipairs(parts) do p.CFrame=CFrame.new(delta)*p.CFrame end
		return true
	end
	function tryCloneToy(kind,names,parent,targetLen,flat)
		local tpl=getToyTemplate(kind,names) if not tpl then return nil end
		local ok,parts=pcall(function()
			local clone=tpl:Clone() clone.Parent=parent
			local ps=prepareClone(clone)
			if #ps==0 then clone:Destroy() return nil end
			if not normalizeAndScale(ps,targetLen,flat) then clone:Destroy() return nil end
			return ps
		end)
		if ok and parts then return parts end
		return nil
	end
	local MenuToys=ReplicatedStorage:FindFirstChild("MenuToys")
	local GrabEvents=ReplicatedStorage:FindFirstChild("GrabEvents")
	local SpawnToyRF=MenuToys and (MenuToys:FindFirstChild("SpawnToyRemoteFunction") or MenuToys:FindFirstChild("SpawnToy"))
	local DestroyToyRE=MenuToys and MenuToys:FindFirstChild("DestroyToy")
	local SetOwnerRE=GrabEvents and GrabEvents:FindFirstChild("SetNetworkOwner")
	local toysFolder=Workspace:FindFirstChild(player.Name.."SpawnedInToys")
	local repOK=(SpawnToyRF and SetOwnerRE and DestroyToyRE and toysFolder) and true or false
	local limitReached=false -- v19: спавн отключён навсегда, берём только с карты
	function destroyToyServer(m)
		if m and m.Parent and DestroyToyRE then pcall(function() DestroyToyRE:FireServer(m) end) end
	end
	function serverSetOwner(root)
		if root and SetOwnerRE then pcall(function() SetOwnerRE:FireServer(root,root.CFrame) end) end
	end
	local repToys,repBinds={},{}
	local scavList={}
	local repActive=false
	local ownerTimer=0
	if repOK then
		for _,c in ipairs(toysFolder:GetChildren()) do
			if c:FindFirstChild("RocerSpiderPart") then destroyToyServer(c) end
		end
	end
	local function refreshSpiderFilter()
		if not rpSpider then return end
		local f={spider}
		if player.Character then table.insert(f,player.Character) end
		if toysFolder then table.insert(f,toysFolder) end
		for _,m in ipairs(scavList) do if m.Parent then table.insert(f,m) end end
		rpSpider.FilterDescendantsInstances=f
	end
	function rayGround(x,z,fromY)
		if repActive then refreshSpiderFilter() end
		local hit=Workspace:Raycast(Vector3.new(x,fromY,z),Vector3.new(0,-300,0),rpSpider)
		return hit and hit.Position.Y or nil
	end
	local function destroyRepToys()
		for _,m in ipairs(repToys) do destroyToyServer(m) end
		repToys,repBinds={},{} scavList={} repActive=false eyeGlows={}
	end
	local function ownedToyNames()
		local names={}
		pcall(function()
			local contents=player.PlayerGui.MenuGui.Menu.TabContents.Toys.Contents
			for _,v in ipairs(contents:GetChildren()) do
				if not v:IsA("UIGridLayout") and not v:IsA("UIListLayout") then names[#names+1]=v.Name end
			end
		end)
		return names
	end
	local function pickToy(kind,fallbacks)
		for _,n in ipairs(ownedToyNames()) do if n:lower():find(kind,1,true) then return n end end
		if MenuToys then
			for _,d in ipairs(MenuToys:GetChildren()) do
				if (d:IsA("Model") or d:IsA("BasePart")) and d.Name:lower():find(kind,1,true) then return d.Name end
			end
		end
		local names=kind=="ladder" and LADDER_NAMES or kind=="ball" and BALL_NAMES or kind=="grass" and GRASS_NAMES or kind=="lamp" and GLOW_NAMES or PALLET_NAMES
		local tpl=getToyTemplate(kind,names)
		if tpl then return tpl.Name end
		if MenuToys then for _,n in ipairs(fallbacks) do if MenuToys:FindFirstChild(n) then return n end end end
		return nil
	end
	local function toyRoot(model)
		if model:IsA("BasePart") then return model end
		return model.PrimaryPart or model:FindFirstChild("SoundPart") or model:FindFirstChild("Main") or model:FindFirstChild("Body") or model:FindFirstChildWhichIsA("BasePart",true)
	end
	local function acquireToy(name,pos,mySpider)
		if not repOK then return nil end
		if limitReached then return nil end -- v19: спавн выключен
		local can=player:FindFirstChild("CanSpawnToy")
		if can then
			local t0=os.clock()
			while not can.Value and os.clock()-t0<2 do task.wait(0.02) end
			if not can.Value then return nil end
		end
		local before={}
		for _,c in ipairs(toysFolder:GetChildren()) do before[c]=true end
		local got
		local conn=toysFolder.ChildAdded:Connect(function(c)
			if not before[c] and (c:IsA("Model") or c:IsA("BasePart")) then got=c end
		end)
		local ok=pcall(function() SpawnToyRF:InvokeServer(name,CFrame.new(pos),Vector3.new(0,0,0)) end)
		local t0=os.clock()
		while not got and os.clock()-t0<3 do task.wait(0.02) end
		conn:Disconnect()
		if not ok or not got then return nil end
		if spider~=mySpider then destroyToyServer(got) return nil end
		local root=toyRoot(got)
		if not root then destroyToyServer(got) return nil end
		serverSetOwner(root)
		for _,p in ipairs(collectParts(got)) do p.CanCollide=false end
		local mark=Instance.new("StringValue") mark.Name="RocerSpiderPart" mark.Value="1" mark.Parent=got
		table.insert(repToys,got)
		refreshSpiderFilter()
		return got,root
	end
	-- ═══════════ v19: ЗАБОР С КАРТЫ (глубокий поиск + ретраи владельца) ═══════════
	local function scavengeToy(names,pos,mySpider)
		if not repOK then return nil end
		local function match(nl)
			for _,s in ipairs(names) do if nl:find(s,1,true) then return true end end
			return false
		end
		local function tryTake(m)
			if not (m and (m:IsA("Model") or m:IsA("BasePart"))) then return nil end
			if m:IsA("Model") and m:FindFirstChildOfClass("Humanoid") then return nil end
			if not match(m.Name:lower()) then return nil end
			if m:FindFirstChild("RocerSpiderPart") then return nil end
			if spider and m:IsDescendantOf(spider) then return nil end
			local char=player.Character
			if char and m:IsDescendantOf(char) then return nil end
			for _,r in ipairs(repToys) do if r==m then return nil end end
			if not toySizeOK(m) then return nil end
			local root=m:IsA("BasePart") and m or (m.PrimaryPart or m:FindFirstChildWhichIsA("BasePart"))
			if not root then return nil end
			serverSetOwner(root)
			for _,p in ipairs(collectParts(m)) do p.CanCollide=false p.Anchored=false p.Massless=true end
			local mark=Instance.new("StringValue") mark.Name="RocerSpiderPart" mark.Value="1" mark.Parent=m
			table.insert(repToys,m) table.insert(scavList,m)
			refreshSpiderFilter()
			pcall(function()
				for attempt=1,3 do
					root.CFrame=CFrame.new(pos)
					root.AssemblyLinearVelocity=Vector3.new(0,0,0)
					root.AssemblyAngularVelocity=Vector3.new(0,0,0)
					task.wait(0.12)
					if (root.Position-pos).Magnitude<6 then break end
					serverSetOwner(root) -- владелец не встал с 1-го раза → пробуем снова
				end
			end)
			return m,root
		end
		-- проход 1: папки игрушек всех игроков
		for _,plr in ipairs(Players:GetPlayers()) do
			local f=Workspace:FindFirstChild(plr.Name.."SpawnedInToys")
			if f then
				for _,m in ipairs(f:GetChildren()) do
					local mm,rr=tryTake(m) if mm then return mm,rr end
				end
			end
		end
		-- проход 2: глубокий скан ВСЕГО Workspace (карта, комнаты, любые папки)
		local okDesc,desc=pcall(function() return Workspace:GetDescendants() end)
		if okDesc and desc then
			for _,m in ipairs(desc) do
				local mm,rr=tryTake(m) if mm then return mm,rr end
			end
		end
		return nil
	end
	local function acquireAny(name,names,pos,mySpider)
		if not limitReached then
			local can=player:FindFirstChild("CanSpawnToy")
			local spawnBlocked=(can and not can.Value)
			local m,r
			if not spawnBlocked then
				m,r=acquireToy(name,pos,mySpider)
			end
			if m then return m,r end
			-- лимит достигнут: навсегда выключаем спавн, дальше только карта
			limitReached=true
			setStatus("♻️ Лимит спавна! Спавн ВЫКЛЮЧЕН, беру вещи с карты...")
			Notify("Rocer Hub","♻️ Лимит: спавн отключён, вещи берутся с карты",4)
		end
		local m,r=scavengeToy(names,pos,mySpider)
		if not m then
			setStatus("♻️ На карте нет: "..name.." — пропускаю деталь")
		end
		return m,r
	end
	local function axisCF(pos,zdir)
		local z=(zdir.Magnitude>0.001) and zdir.Unit or Vector3.new(0,0,1)
		local x=Vector3.new(0,1,0):Cross(z)
		if x.Magnitude<0.01 then x=Vector3.new(1,0,0) else x=x.Unit end
		local y=z:Cross(x)
		return CFrame.fromMatrix(pos,x,y,z)
	end
	local function toyAxisFrame(parts,bodyMode,refCF)
		local inv=refCF:Inverse()
		local minv,maxv=nil,nil
		for _,p in ipairs(parts) do
			local cf,h=inv*p.CFrame,p.Size*0.5
			for _,sx in ipairs({-1,1}) do for _,sy in ipairs({-1,1}) do for _,sz in ipairs({-1,1}) do
				local c=(cf*CFrame.new(sx*h.X,sy*h.Y,sz*h.Z)).Position
				if not minv then minv,maxv=c,c
				else
					minv=Vector3.new(math.min(minv.X,c.X),math.min(minv.Y,c.Y),math.min(minv.Z,c.Z))
					maxv=Vector3.new(math.max(maxv.X,c.X),math.max(maxv.Y,c.Y),math.max(maxv.Z,c.Z))
				end
			end end end
		end
		if not minv then return nil end
		local center=(minv+maxv)*0.5
		local size=maxv-minv
		local dims={size.X,size.Y,size.Z}
		if dims[1]<=0 or dims[2]<=0 or dims[3]<=0 then return nil end
		local li,ti=1,1
		for i=2,3 do if dims[i]>dims[li] then li=i end if dims[i]<dims[ti] then ti=i end end
		if li==ti then return nil end
		local Xi,Yi,Zi
		Yi=ti
		if bodyMode then Xi=li Zi=6-Xi-Yi else Zi=li Xi=6-Zi-Yi end
		local AV={Vector3.new(1,0,0),Vector3.new(0,1,0),Vector3.new(0,0,1)}
		local Xv,Yv,Zv=AV[Xi],AV[Yi],AV[Zi]
		if Yv:Cross(Zv):Dot(Xv)<0 then Xv=-Xv end
		return CFrame.fromMatrix(center,Xv,Yv,Zv)
	end
	-- растяг игрушки ТОЛЬКО вдоль её длинной оси (тонкие длинные шесты для ног)
	local function stretchToy(parts,root,k)
		if not root or k==1 or #parts==0 then return end
		pcall(function()
			local M=toyAxisFrame(parts,false,root.CFrame)
			if not M then return end
			local rcf=root.CFrame
			local Minv=M:Inverse()
			for _,p in ipairs(parts) do
				local loc=rcf:Inverse()*p.CFrame
				local rel=Minv*loc
				local npos=M:PointToWorldSpace(rel.Position*Vector3.new(1,1,k))
				local axes={rel.RightVector,rel.UpVector,rel.LookVector}
				local comps={p.Size.X,p.Size.Y,p.Size.Z}
				local li=1
				for i2=2,3 do if comps[i2]>comps[li] then li=i2 end end
				if math.abs(axes[li].Z)>0.85 then
					comps[li]=comps[li]*k
					p.Size=Vector3.new(comps[1],comps[2],comps[3])
				end
				p.CFrame=rcf*CFrame.new(npos)*loc.Rotation
				p.Massless=true
			end
		end)
	end
	local function bindToy(model,root,getCF,bodyMode)
		local M=toyAxisFrame(collectParts(model),bodyMode,root.CFrame)
		local rel=M and M:Inverse() or CFrame.new()
		table.insert(repBinds,{root=root,model=model,rel=rel,getCF=getCF})
		return true
	end
	local function newRoot(parent)
		local p=Instance.new("Part",parent) p.Size=Vector3.new(0.2,0.2,0.2) p.Transparency=1 p.CanCollide=false p.Anchored=true p.Massless=true
		return p
	end
	local function fail(msg)
		destroyRepToys()
		if spider then spider:Destroy() end
		spider,body,legs=nil,nil,{}
		setFrozen(false)
		if spiderTog then spiderTog.Set(false) end
		setStatus("❌ "..msg)
		Notify("Rocer Hub","❌ "..msg,4)
	end
	local function repSync(dt)
		if not repActive then return end
		for i=#repBinds,1,-1 do
			local b=repBinds[i]
			if not b.root.Parent or not b.model.Parent then table.remove(repBinds,i)
			else
				b.root.CFrame=b.getCF()*b.rel
				b.root.AssemblyLinearVelocity=Vector3.new(0,0,0)
				b.root.AssemblyAngularVelocity=Vector3.new(0,0,0)
			end
		end
		ownerTimer+=dt
		if ownerTimer>0.6 then
			ownerTimer=0
			local hrp=getPlayerHRP()
			if not hrp then return end
			for _,b in ipairs(repBinds) do
				local po=b.root:FindFirstChild("PartOwner")
				if (not po or po.Value~=player.Name) and (b.root.Position-hrp.Position).Magnitude<28 then
					serverSetOwner(b.root)
				end
			end
		end
	end
	-- ═══════════ ШАХЕД: сборка из игрушек + полёт ═══════════
	local function spawnShahed()
		if not repOK then
			setStatus("❌ Нет remote'ов игры")
			if spiderTog then spiderTog.Set(false) end
			return
		end
		setStatus(limitReached and "♻️ Лимит: строю Шахед из вещей с карты..." or "✈️ Ищу паллету и лестницы для Шахеда...")
		local palletName=pickToy("pallet",{"PalletLightBrown","Pallet"})
		local ladderName=pickToy("ladder",{"LadderLightwood","LadderLightWood","Ladder"})
		if not palletName then return fail("паллета не найдена среди купленных/карты") end
		if not ladderName then return fail("лестница не найдена среди купленных/карты") end
		spider=Instance.new("Model",Workspace) spider.Name="LadderSpider"
		spider:SetAttribute("RocerKind","shahed")
		rpSpider=RaycastParams.new() rpSpider.FilterType=Enum.RaycastFilterType.Exclude
		refreshSpiderFilter()
		local mySpider=spider
		local function alive() return spider==mySpider end
		local hrp=getPlayerHRP()
		local base=(hrp and hrp.Position or Vector3.new(0,10,0))+Vector3.new(0,3,0)
		local pallet,palletRoot=acquireAny(palletName,PALLET_NAMES,base+Vector3.new(0,2,8),mySpider)
		if not alive() then return end
		if not pallet then return fail("паллета не найдена (спавн и карта)") end
		local ladders,roots={},{}
		for i=1,11 do
			if not alive() then return end
			local a=math.rad(i*33)
			local pos=base+Vector3.new(math.sin(a)*12,2,math.cos(a)*12)
			local m,r=acquireAny(ladderName,LADDER_NAMES,pos,mySpider)
			if not m then break end
			ladders[#ladders+1],roots[#roots+1]=m,r
			setStatus("✈️ Лестницы: "..#ladders.."/11...")
		end
		if not alive() then return end
		if #ladders<8 then return fail("нужно минимум 8 лестниц (спавн или карта)") end
		local _,lSize=partsBBox(collectParts(ladders[1]))
		local dims={lSize.X,lSize.Y,lSize.Z}
		table.sort(dims)
		local L,Wd=dims[3],dims[2]
		local _,pSize=partsBBox(collectParts(pallet))
		local P=math.max(pSize.X,pSize.Y,pSize.Z)
		local TH=math.min(pSize.X,pSize.Y,pSize.Z)
		if L<2 or P<2 then return fail("не удалось измерить игрушки") end
		BODY_W=P
		SH_RIDE_Y=TH/2+2.8
		SH_RIDE_Z=0.05*L
		local spawnPos=hrp and hrp.Position or base
		local ray=Workspace:Raycast(spawnPos+Vector3.new(0,3,0),Vector3.new(0,-100,0),rpSpider)
		groundUnder=ray and ray.Position.Y or (spawnPos.Y-10)
		bodyPos=Vector3.new(spawnPos.X,0,spawnPos.Z)
		bodyYcur=groundUnder+flightHeight
		body=newRoot(spider)
		legs={}
		yaw=0
		if hrp then local lv=hrp.CFrame.LookVector yaw=math.atan2(lv.X,lv.Z) end
		propAngle,bankCur,pitchS,hoverT=0,0,0,0
		lastStepStatus=""
		stats.spawns+=1
		repBinds={}
		local function cfAlong(c,dir) return CFrame.new(c)*CFrame.Angles(0,math.atan2(dir.X,dir.Z),0) end
		local function wing(side)
			local root=Vector3.new(side*P*0.30,0,0.30*L)
			local a1,a2=math.rad(65),math.rad(78)
			local d1=Vector3.new(side*math.cos(a1),0,-math.sin(a1))
			local d2=Vector3.new(side*math.cos(a2),0,-math.sin(a2))
			local c1=root+d1*(L*0.5)
			local tip1=root+d1*(L*0.92)
			local st2=tip1-d2*(Wd*0.35)
			local c2=st2+d2*(L*0.5)
			local tip2=st2+d2*(L*0.96)
			return cfAlong(c1,d1),cfAlong(c2,d2),tip2
		end
		local inR,outR,tipR=wing(1)
		local inL,outL,tipL=wing(-1)
		local finRot=CFrame.fromMatrix(Vector3.new(),Vector3.new(0,0,1),Vector3.new(1,0,0))
		if not bindToy(pallet,palletRoot,function() return body.CFrame*CFrame.new(0,0,0.05*L) end,true) then return fail("не удалось привязать паллету") end
		bindToy(ladders[1],roots[1],function() return body.CFrame*CFrame.new(0,0,0.42*L) end,false)
		bindToy(ladders[2],roots[2],function() return body.CFrame*CFrame.new(0,0,-0.42*L) end,false)
		bindToy(ladders[3],roots[3],function() return body.CFrame*inR end,false)
		bindToy(ladders[4],roots[4],function() return body.CFrame*inL end,false)
		bindToy(ladders[5],roots[5],function() return body.CFrame*outR end,false)
		bindToy(ladders[6],roots[6],function() return body.CFrame*outL end,false)
		bindToy(ladders[7],roots[7],function() return body.CFrame*CFrame.new(tipR.X,0,tipR.Z)*finRot end,false)
		bindToy(ladders[8],roots[8],function() return body.CFrame*CFrame.new(tipL.X,0,tipL.Z)*finRot end,false)
		if ladders[9] then
			bindToy(ladders[9],roots[9],function()
				return body.CFrame*CFrame.new(0,0,-0.95*L)*CFrame.Angles(0,0,propAngle)*CFrame.Angles(0,math.rad(90),0)
			end,false)
		end
		if ladders[10] then bindToy(ladders[10],roots[10],function() return body.CFrame*CFrame.new(P*0.30+L*0.32,0,-0.42*L)*CFrame.Angles(0,math.rad(90),0) end,false) end
		if ladders[11] then bindToy(ladders[11],roots[11],function() return body.CFrame*CFrame.new(-(P*0.30+L*0.32),0,-0.42*L)*CFrame.Angles(0,math.rad(-90),0) end,false) end
		local ballName=pickToy("ball",{"Ball","BeachBall","SoccerBall"})
		if ballName then
			local bm,br=acquireAny(ballName,BALL_NAMES,base+Vector3.new(0,2,12),mySpider)
			if alive() and bm then
				local _,bSize=partsBBox(collectParts(bm))
				local bR=math.max(bSize.X,bSize.Y,bSize.Z)*0.5
				bindToy(bm,br,function() return body.CFrame*CFrame.new(0,0,0.92*L+bR*0.7) end,true)
			end
		end
		if not alive() then return end
		repActive=true
		setStatus("✅ Шахед ВИДЕН ВСЕМ! 1 паллета + "..#ladders.." лестниц")
		Notify("Rocer Hub","✅ Шахед заспавнен и виден всем",4)
	end
	local function updateShahed(dt,mv)
		local mvMag=math.min(1,mv.Magnitude)
		hoverT+=dt
		propAngle=(propAngle+dt*(10+55*mvMag))%TWO_PI
		local prevYaw=yaw
		if mvMag>0.05 then
			local targetYaw=math.atan2(mv.X,mv.Z)
			local d=(targetYaw-yaw+math.pi)%TWO_PI-math.pi
			yaw=yaw+d*math.min(1,dt*2.5)
			bodyPos=bodyPos+mv.Unit*FLY_SPEED*dt*mvMag
		end
		local g=rayGround(bodyPos.X,bodyPos.Z,bodyYcur+80) or groundUnder
		groundUnder=g
		local climb=(g+flightHeight)-bodyYcur
		bodyYcur=bodyYcur+climb*math.min(1,dt*1.8)
		local yawRate=(yaw-prevYaw)/math.max(dt,1e-4)
		local bankT=math.clamp(-yawRate*0.55,-0.55,0.55)
		bankCur=bankCur+(bankT-bankCur)*math.min(1,dt*4)
		local pitchT=math.clamp(-climb*0.03,-0.2,0.2)+0.03*mvMag
		pitchS=pitchS+(pitchT-pitchS)*math.min(1,dt*3)
		local bob=math.sin(hoverT*2.2)*0.25
		local bodyCF=CFrame.new(bodyPos.X,bodyYcur+bob,bodyPos.Z)*CFrame.Angles(0,yaw,0)*CFrame.Angles(pitchS,0,bankCur)
		body.CFrame=bodyCF
		local hrp=getPlayerHRP()
		if hrp and riding then
			local ridePos=(bodyCF*CFrame.new(0,SH_RIDE_Y,SH_RIDE_Z)).Position
			hrp.CFrame=CFrame.new(ridePos)*CFrame.Angles(0,yaw,0)
		end
		local st=mvMag>0.05 and "✈️ Лечу" or "✈️ Висю"
		if st~=lastStepStatus then lastStepStatus=st setStatus(st) end
		repSync(dt)
	end
	-- ═══════════ ТРИПОД v4: ×3 выше, купол-полусфера с загибом вниз, фонарь-глаз ═══════════
	local function spawnTripod()
		if not repOK then
			setStatus("❌ Нет remote'ов игры")
			if spiderTog then spiderTog.Set(false) end
			return
		end
		setStatus(limitReached and "♻️ Лимит: строю Трипод из вещей с карты..." or "🦿 Ищу 9 лестниц, 12 паллет, Grass box и светильники...")
		local palletName=pickToy("pallet",{"PalletLightBrown","Pallet"})
		local ladderName=pickToy("ladder",{"LadderLightwood","LadderLightWood","Ladder"})
		local grassName=pickToy("grass",{"GrassBox","Grass box","Grass"})
		local glowName=pickToy("lamp",{"Lamp","Lantern","Torch","Light"})
		if not palletName then return fail("паллета не найдена (купленные/карта)") end
		if not ladderName then return fail("лестница не найдена (купленные/карта)") end
		spider=Instance.new("Model",Workspace) spider.Name="LadderSpider"
		spider:SetAttribute("RocerKind","tripod")
		rpSpider=RaycastParams.new() rpSpider.FilterType=Enum.RaycastFilterType.Exclude
		refreshSpiderFilter()
		local mySpider=spider
		local function alive() return spider==mySpider end
		local hrp=getPlayerHRP()
		local base=(hrp and hrp.Position or Vector3.new(0,10,0))+Vector3.new(0,3,0)
		local cage,cageRoot,cageIsGrass=nil,nil,false
		if grassName then
			cage,cageRoot=acquireAny(grassName,GRASS_NAMES,base+Vector3.new(0,2,6),mySpider)
			cageIsGrass=cage and true or false
		end
		if not cage then
			setStatus("🦿 Нет Grass box — кабина из паллеты...")
			cage,cageRoot=acquireAny(palletName,PALLET_NAMES,base+Vector3.new(0,2,6),mySpider)
		end
		if not alive() then return end
		if not cage then return fail("кабина (Grass box/паллета) не найдена") end
		local legM,legR={},{}
		local totalL=0
		for i=1,9 do
			if not alive() then return end
			local a=math.rad(i*53)
			local pos=base+Vector3.new(math.sin(a)*11,2,math.cos(a)*11)
			local m,r=acquireAny(ladderName,LADDER_NAMES,pos,mySpider)
			if not m then break end
			stretchToy(collectParts(m),r,TR_STRETCH)
			local li=((i-1)%3)+1
			legM[li]=legM[li] or {} legR[li]=legR[li] or {}
			table.insert(legM[li],m) table.insert(legR[li],r)
			totalL+=1
			setStatus("🦿 Лестницы: "..totalL.."/9...")
		end
		if not alive() then return end
		if not (legM[1] and legM[2] and legM[3]) then return fail("нужно минимум 3 лестницы (по одной на ногу)") end
		local dpal,droots={},{}
		for i=1,12 do
			if not alive() then return end
			local a=math.rad(i*90)
			local pos=base+Vector3.new(math.sin(a)*13,2,math.cos(a)*13)
			local m,r=acquireAny(palletName,PALLET_NAMES,pos,mySpider)
			if not m then break end
			dpal[#dpal+1],droots[#droots+1]=m,r
			setStatus("🦿 Паллеты купола: "..#dpal.."/12...")
		end
		if not alive() then return end
		if #dpal<3 then return fail("нужно минимум 3 паллеты на купол") end
		local glowM,glowR={},{}
		if glowName then
			for i=1,2 do
				if not alive() then return end
				local pos=base+Vector3.new(math.sin(i*2.1)*8,2,math.cos(i*2.1)*8)
				local m,r=acquireAny(glowName,GLOW_NAMES,pos,mySpider)
				if not m then break end
				glowM[#glowM+1],glowR[#glowR+1]=m,r
			end
		end
		local _,lSize=partsBBox(collectParts(legM[1][1]))
		local Ls=math.max(lSize.X,lSize.Y,lSize.Z)
		local _,cSize=partsBBox(collectParts(cage))
		local cageHY=cSize.Y*0.5
		local G=math.max(cSize.X,cSize.Z)
		local frontZ=cSize.Z*0.5
		local _,dSize=partsBBox(collectParts(dpal[1]))
		local P=math.max(dSize.X,dSize.Y,dSize.Z)
		if Ls<2 or P<2 then return fail("не удалось измерить игрушки") end
		BODY_W=G
		HIP_R=math.max(1.6,G*0.45)
		local sinT,cosT=math.sin(math.rad(TR_TILT)),math.cos(math.rad(TR_TILT))
		local a1,a2=math.rad(35),math.rad(78)
		local domeH=P*math.sin(a1)+P*math.sin(a2)+0.2*P
		local avgLen=0
		for i=1,3 do avgLen+=Ls*#legM[i] end
		avgLen=avgLen/3
		TR_FOOT_R=HIP_R+avgLen*sinT*0.92
		TR_DROP=avgLen*cosT
		trRideY=cageHY+2.0
		local EYE_CF=CFrame.new(0,cageHY*0.3,frontZ+0.6)
		local spawnPos=hrp and hrp.Position or base
		local ray=Workspace:Raycast(spawnPos+Vector3.new(0,3,0),Vector3.new(0,-100,0),rpSpider)
		groundUnder=ray and ray.Position.Y or (spawnPos.Y-10)
		bodyPos=Vector3.new(spawnPos.X,0,spawnPos.Z)
		body=newRoot(spider)
		legs={}
		local gSum=0
		for i,angle in ipairs(TR_LEG_ANGLES) do
			local len=Ls*#legM[i]
			local footR=HIP_R+len*sinT*0.92
			local dirW=Vector3.new(math.sin(math.rad(angle)),0,math.cos(math.rad(angle)))
			local px,pz=bodyPos.X+dirW.X*footR,bodyPos.Z+dirW.Z*footR
			local g=rayGround(px,pz,groundUnder+40) or groundUnder
			gSum+=g
			local legRoot=newRoot(spider)
			table.insert(legs,{root=legRoot,angle=angle,phase=(i-1)*(TWO_PI/#TR_LEG_ANGLES),planted=Vector3.new(px,g,pz),footTarget=Vector3.new(px,g,pz),ideal=Vector3.new(px,g,pz),swingFrom=nil,wasSwing=false,len=len,footR=footR,seg=#legM[i]})
		end
		bodyYcur=(gSum/#legs)+TR_DROP-HIP_Y
		yaw,amp,gaitT=0,0,0
		pitchCur,rollCur=0,0
		lastStepStatus=""
		stats.spawns+=1
		repBinds={}
		eyeGlows={}
		if not bindToy(cage,cageRoot,function() return body.CFrame end,true) then return fail("не удалось привязать кабину") end
		for i,leg in ipairs(legs) do
			local s=leg.seg
			for j=1,s do
				local m,r=legM[i][j],legR[i][j]
				local off=(j-(s+1)/2)*(leg.len/s)
				bindToy(m,r,function() return leg.root.CFrame*CFrame.new(0,0,off) end,false)
			end
		end
		local n1=math.min(6,#dpal)
		for i=1,n1 do
			local ak=math.rad((i-1)*60)
			local uk=Vector3.new(math.sin(ak),0,math.cos(ak))
			local dir1=(uk*math.cos(a1)+Vector3.new(0,-math.sin(a1),0)).Unit
			local c1=Vector3.new(0,cageHY+domeH,0)+uk*(P*0.10)+dir1*(P*0.5)
			bindToy(dpal[i],droots[i],function() return axisCF(body.CFrame*c1,body.CFrame:VectorToWorldSpace(dir1)) end,false)
		end
		for j=7,math.min(12,#dpal) do
			local i=((j-1)%6)+1
			local ak=math.rad((i-1)*60)
			local uk=Vector3.new(math.sin(ak),0,math.cos(ak))
			local dir1=(uk*math.cos(a1)+Vector3.new(0,-math.sin(a1),0)).Unit
			local dir2=(uk*math.cos(a2)+Vector3.new(0,-math.sin(a2),0)).Unit
			local e1=Vector3.new(0,cageHY+domeH,0)+uk*(P*0.10)+dir1*P
			local c2=e1+dir2*(P*0.5)
			bindToy(dpal[j],droots[j],function() return axisCF(body.CFrame*c2,body.CFrame:VectorToWorldSpace(dir2)) end,false)
		end
		if glowM[1] then bindToy(glowM[1],glowR[1],function() return body.CFrame*EYE_CF end,false) end
		if glowM[2] then bindToy(glowM[2],glowR[2],function() return body.CFrame*CFrame.new(0,cageHY+domeH+0.6,0) end,true) end
		local function mkGlow(localCF,size,color)
			local p=Instance.new("Part",spider) p.Name="RocerGlow" p.Shape=Enum.PartType.Ball p.Size=Vector3.new(size,size,size)
			p.Material=Enum.Material.Neon p.Color=color p.CanCollide=false p.Anchored=true p.Massless=true p.CanQuery=false p.CanTouch=false
			local pl=Instance.new("PointLight",p) pl.Color=color pl.Range=28 pl.Brightness=3
			table.insert(eyeGlows,{part=p,cf=localCF})
		end
		mkGlow(EYE_CF,1.5,Color3.fromRGB(255,240,160))
		mkGlow(CFrame.new(0,cageHY+domeH+0.7,0),1.1,Color3.fromRGB(160,240,255))
		if not alive() then return end
		repActive=true
		setStatus("✅ Трипод ×3 ВИДЕН ВСЕМ! Купол-полусфера с загибом, глаз-фонарь, кабина "..(cageIsGrass and "Grass box" or "паллета"))
		Notify("Rocer Hub","✅ Трипод v4: высокий, купол полусфера, фонарь-глаз, езда под куполом",4)
	end
	local function updateTripod(dt,mv)
		local mvMag=math.min(1,mv.Magnitude)
		amp=amp+(mvMag-amp)*math.min(1,dt*5)
		if mvMag>0.05 then
			local targetYaw=math.atan2(mv.X,mv.Z)
			local d=(targetYaw-yaw+math.pi)%TWO_PI-math.pi
			yaw=yaw+d*math.min(1,dt*5)
			gaitT=gaitT+dt*(2.0+2.6*mvMag)
			bodyPos=bodyPos+mv.Unit*WALK_SPEED*dt*mvMag
		end
		for _,leg in ipairs(legs) do
			local a=yaw+math.rad(leg.angle)
			local dirW=Vector3.new(math.sin(a),0,math.cos(a))
			local px,pz=bodyPos.X+dirW.X*leg.footR,bodyPos.Z+dirW.Z*leg.footR
			local g=rayGround(px,pz,bodyYcur+35) or (bodyYcur-TR_DROP)
			leg.ideal=Vector3.new(px,g,pz)
			local c=(gaitT+leg.phase)%TWO_PI
			local swinging=amp>0.05 and c<TR_SWING
			if leg.wasSwing and not swinging then leg.planted=leg.ideal end
			if swinging and not leg.wasSwing then leg.swingFrom=leg.planted end
			leg.wasSwing=swinging
			if swinging then
				local t=math.clamp(c/TR_SWING,0,1)
				local from=leg.swingFrom or leg.planted
				local p=from:Lerp(leg.ideal,t)
				local lift=(2.6+math.max(0,leg.ideal.Y-from.Y)*0.8)*math.sin(t*math.pi)
				leg.footTarget=p+Vector3.new(0,lift,0)
			else
				leg.footTarget=leg.planted
			end
		end
		local gSum=0 local fS,fN,bS,bN,lS,lN,rS,rN=0,0,0,0,0,0,0,0 local maxDev=0
		for _,leg in ipairs(legs) do
			local g=leg.planted.Y gSum+=g
			local ca,sa=math.cos(math.rad(leg.angle)),math.sin(math.rad(leg.angle))
			if ca>=0.5 then fS,fN=fS+g,fN+1 elseif ca<=-0.5 then bS,bN=bS+g,bN+1 end
			if sa>=0.5 then rS,rN=rS+g,rN+1 elseif sa<=-0.5 then lS,lN=lS+g,lN+1 end
			maxDev=math.max(maxDev,math.abs(g-(bodyYcur-TR_DROP+HIP_Y)))
		end
		local gAvg=gSum/#legs
		bodyYcur=bodyYcur+((gAvg+TR_DROP-HIP_Y)-bodyYcur)*math.min(1,dt*3)
		local pitchT,rollT=0,0
		if fN>0 and bN>0 then pitchT=math.clamp(-math.atan(((fS/fN)-(bS/bN))/(2*TR_FOOT_R)),-0.3,0.3) end
		if rN>0 and lN>0 then rollT=math.clamp(math.atan(((rS/rN)-(lS/lN))/(2*TR_FOOT_R)),-0.3,0.3) end
		pitchCur=pitchCur+(pitchT-pitchCur)*math.min(1,dt*3)
		rollCur=rollCur+(rollT-rollCur)*math.min(1,dt*3)
		local bob=amp*math.sin(gaitT*2)*0.15
		local bodyCF=CFrame.new(bodyPos.X,bodyYcur+bob,bodyPos.Z)*CFrame.Angles(0,yaw,0)*CFrame.Angles(pitchCur,0,rollCur)
		body.CFrame=bodyCF
		for _,g in ipairs(eyeGlows) do
			if g.part.Parent then g.part.CFrame=bodyCF*g.cf end
		end
		for _,leg in ipairs(legs) do
			local hipLocal=CFrame.Angles(0,math.rad(leg.angle),0)*Vector3.new(0,HIP_Y,HIP_R)
			local hipPos=bodyCF*hipLocal
			local ft=leg.footTarget
			local dir=ft-hipPos
			if dir.Magnitude<0.5 then dir=Vector3.new(0,-1,0) end
			local z=dir.Unit
			if dir.Magnitude>leg.len then ft=hipPos+z*leg.len end
			local mid=hipPos+z*(leg.len*0.5)
			leg.root.CFrame=axisCF(mid,z)
		end
		local stepKey
		if maxDev>1.8 and mvMag>0.05 then stepKey="step" elseif mvMag>0.05 then stepKey="walk" else stepKey="idle" end
		if stepKey~=lastStepStatus then
			lastStepStatus=stepKey
			if stepKey=="step" then setStatus("🦿 Перешагиваю") elseif stepKey=="walk" then setStatus("🦿 Иду") else setStatus("✅ Стою") end
		end
		local hrp=getPlayerHRP()
		if hrp and riding then
			local ridePos=(bodyCF*CFrame.new(0,trRideY,0)).Position
			hrp.CFrame=CFrame.new(ridePos)*CFrame.Angles(0,yaw,0)
		end
		repSync(dt)
	end
	local function spawnSpider()
		if spider then spider:Destroy() end
		destroyRepToys()
		riding,carried,liftPhase,phaseT=false,false,0,0
		sdPhase,sdT,pendingDelete=0,0,false
		spider,body,legs=nil,nil,{}
		eyeGlows={}
		if modelKind=="shahed" then return spawnShahed() end
		if modelKind=="tripod" then return spawnTripod() end
		if not repOK then
			setStatus("❌ Нет remote'ов игры")
			if spiderTog then spiderTog.Set(false) end
			return
		end
		setStatus(limitReached and "♻️ Лимит: строю Паука из вещей с карты..." or "🕷️ Ищу паллету и лестницы...")
		local palletName=pickToy("pallet",{"PalletLightBrown","Pallet"})
		local ladderName=pickToy("ladder",{"LadderLightwood","LadderLightWood","Ladder"})
		if not palletName then return fail("паллета не найдена среди купленных/карты") end
		if not ladderName then return fail("лестница не найдена среди купленных/карты") end
		spider=Instance.new("Model",Workspace) spider.Name="LadderSpider"
		rpSpider=RaycastParams.new() rpSpider.FilterType=Enum.RaycastFilterType.Exclude
		refreshSpiderFilter()
		local mySpider=spider
		local function alive() return spider==mySpider end
		local hrp=getPlayerHRP()
		local base=(hrp and hrp.Position or Vector3.new(0,10,0))+Vector3.new(0,3,0)
		local pallet,palletRoot=acquireAny(palletName,PALLET_NAMES,base+Vector3.new(0,2,8),mySpider)
		if not alive() then return end
		if not pallet then return fail("паллета не заспавнилась и не найдена на карте") end
		local ladders,roots={},{}
		for i=1,8 do
			if not alive() then return end
			local a=math.rad(i*45)
			local pos=base+Vector3.new(math.sin(a)*10,2,math.cos(a)*10)
			local m,r=acquireAny(ladderName,LADDER_NAMES,pos,mySpider)
			if not m then break end
			ladders[#ladders+1],roots[#roots+1]=m,r
			setStatus("🕷️ Лестницы: "..#ladders.."/8...")
		end
		if not alive() then return end
		if #ladders<8 then return fail("нужно 8 лестниц (спавн или карта)") end
		local _,lSize=partsBBox(collectParts(ladders[1]))
		local L=math.max(lSize.X,lSize.Y,lSize.Z)
		local _,pSize=partsBBox(collectParts(pallet))
		local P=math.max(pSize.X,pSize.Y,pSize.Z)
		local TH=math.min(pSize.X,pSize.Y,pSize.Z)
		if L<2 or P<2 then return fail("не удалось измерить игрушки") end
		UPPER_LEN,FOOT_LEN=L,L
		BODY_W=P
		HIP_R=math.max(2,P*0.45)
		recalcGeom()
		RIDING_Y=TH/2+2.6
		local spawnPos=hrp and hrp.Position or base
		local ray=Workspace:Raycast(spawnPos+Vector3.new(0,3,0),Vector3.new(0,-100,0),rpSpider)
		groundUnder=ray and ray.Position.Y or (spawnPos.Y-10)
		bodyPos=Vector3.new(spawnPos.X,0,spawnPos.Z)
		body=newRoot(spider)
		legs={}
		local gSum=0
		for i,angle in ipairs(LEG_ANGLES) do
			local dirW=Vector3.new(math.sin(math.rad(angle)),0,math.cos(math.rad(angle)))
			local px,pz=bodyPos.X+dirW.X*R_P,bodyPos.Z+dirW.Z*R_P
			local g=rayGround(px,pz,groundUnder+40) or groundUnder
			gSum+=g
			local upperRoot,footRoot=newRoot(spider),newRoot(spider)
			table.insert(legs,{root=upperRoot,foot=footRoot,angle=angle,phase=(i-1)*(TWO_PI/#LEG_ANGLES),planted=Vector3.new(px,g,pz),footTarget=Vector3.new(px,g,pz),ideal=Vector3.new(px,g,pz),swingFrom=nil,wasSwing=false,isArm=(i==1)})
		end
		bodyYcur=(gSum/#legs)+NOM_BODY_H
		yaw,amp,gaitT=0,0,0
		pitchCur,rollCur=0,0
		lastStepStatus=""
		stats.spawns+=1
		repBinds={}
		if not bindToy(pallet,palletRoot,function() return body.CFrame end,true) then return fail("не удалось привязать паллету") end
		for i,leg in ipairs(legs) do
			bindToy(ladders[2*i-1],roots[2*i-1],function() return leg.root.CFrame*CFrame.new(0,0,UPPER_LEN/2) end,false)
			bindToy(ladders[2*i],roots[2*i],function() return leg.foot.CFrame*CFrame.new(0,0,FOOT_LEN/2) end,false)
		end
		repActive=true
		setStatus("✅ Паук ВИДЕН ВСЕМ! 1 паллета + 8 лестниц")
		Notify("Rocer Hub","✅ Паук заспавнен и виден всем",4)
	end
	function getMoveWorld()
		local char=player.Character
		local hum=char and char:FindFirstChildOfClass("Humanoid")
		local md=hum and hum.MoveDirection or Vector3.new(0,0,0)
		md=Vector3.new(md.X,0,md.Z)
		if md.Magnitude<0.1 then
			local x,y=0,0
			if UserInputService:IsKeyDown(Enum.KeyCode.W) then y+=1 end
			if UserInputService:IsKeyDown(Enum.KeyCode.S) then y-=1 end
			if UserInputService:IsKeyDown(Enum.KeyCode.A) then x-=1 end
			if UserInputService:IsKeyDown(Enum.KeyCode.D) then x+=1 end
			if x~=0 or y~=0 then
				local cf=camera.CFrame
				local fwd=cf.LookVector*Vector3.new(1,0,1) fwd=fwd.Magnitude>0.01 and fwd.Unit or Vector3.new(0,0,1)
				local rgt=cf.RightVector*Vector3.new(1,0,1) rgt=rgt.Magnitude>0.01 and rgt.Unit or Vector3.new(1,0,0)
				md=fwd*y+rgt*x
			end
		end
		if md.Magnitude>1 then md=md.Unit end
		return md
	end
	local function armPose()
		if sdPhase==1 then return -100,180 end
		if sdPhase==2 then return 30,20 end
		if liftPhase==2 or liftPhase==3 then return 40,10 end
		if liftPhase==4 or liftPhase==5 then return -100,180 end
		return nil
	end
	function updateFrame(dt,mv)
		if not spider or not body then return end
		if modelKind=="shahed" then updateShahed(dt,mv) return end
		if modelKind=="tripod" then updateTripod(dt,mv) return end
		local mvMag=math.min(1,mv.Magnitude)
		amp=amp+(mvMag-amp)*math.min(1,dt*5)
		if mvMag>0.05 then
			local targetYaw=math.atan2(mv.X,mv.Z)
			local d=(targetYaw-yaw+math.pi)%TWO_PI-math.pi
			yaw=yaw+d*math.min(1,dt*5)
			gaitT=gaitT+dt*(2.6+3.2*mvMag)
		end
		if mvMag>0.05 then bodyPos=bodyPos+mv.Unit*WALK_SPEED*dt*mvMag end
		local poseU,poseE=armPose()
		if poseU then
			armUpperC=armUpperC+(poseU-armUpperC)*math.min(1,dt*3)
			armFootC=armFootC+(poseE-armFootC)*math.min(1,dt*3)
		end
		local gSum,maxDev=0,0
		local fS,fN,bS,bN,lS,lN,rS,rN=0,0,0,0,0,0,0,0
		for _,leg in ipairs(legs) do
			local a=yaw+math.rad(leg.angle)
			local dirW=Vector3.new(math.sin(a),0,math.cos(a))
			local px,pz=bodyPos.X+dirW.X*R_P,bodyPos.Z+dirW.Z*R_P
			local g=rayGround(px,pz,bodyYcur+35) or (bodyYcur-NOM_BODY_H)
			leg.ideal=Vector3.new(px,g,pz)
			local c=(gaitT+leg.phase)%TWO_PI
			local swinging=amp>0.05 and c<SWING_DUR
			if leg.wasSwing and not swinging then leg.planted=leg.ideal end
			if swinging and not leg.wasSwing then leg.swingFrom=leg.planted end
			leg.wasSwing=swinging
			if swinging then
				local t=math.clamp(c/SWING_DUR,0,1)
				local from=leg.swingFrom or leg.planted
				local p=from:Lerp(leg.ideal,t)
				local lift=(2.4+math.max(0,leg.ideal.Y-from.Y)*0.8)*math.sin(t*math.pi)
				leg.footTarget=p+Vector3.new(0,lift,0)
			else
				leg.footTarget=leg.planted
			end
		end
		for _,leg in ipairs(legs) do
			local g=leg.planted.Y
			gSum+=g
			local ca,sa=math.cos(math.rad(leg.angle)),math.sin(math.rad(leg.angle))
			if ca>=0.5 then fS,fN=fS+g,fN+1 elseif ca<=-0.5 then bS,bN=bS+g,bN+1 end
			if sa>=0.5 then rS,rN=rS+g,rN+1 elseif sa<=-0.5 then lS,lN=lS+g,lN+1 end
			maxDev=math.max(maxDev,math.abs(g-bodyYcur+NOM_BODY_H))
		end
		local gAvg=gSum/#legs
		bodyYcur=bodyYcur+((gAvg+NOM_BODY_H)-bodyYcur)*math.min(1,dt*3)
		local pitchT,rollT=0,0
		if fN>0 and bN>0 then pitchT=math.clamp(-math.atan(((fS/fN)-(bS/bN))/(2*R_P)),-0.35,0.35) end
		if rN>0 and lN>0 then rollT=math.clamp(math.atan(((rS/rN)-(lS/lN))/(2*R_P)),-0.35,0.35) end
		pitchCur=pitchCur+(pitchT-pitchCur)*math.min(1,dt*3)
		rollCur=rollCur+(rollT-rollCur)*math.min(1,dt*3)
		local bob=amp*math.sin(gaitT*2)*0.12
		local bodyCF=CFrame.new(bodyPos.X,bodyYcur+bob,bodyPos.Z)*CFrame.Angles(0,yaw,0)*CFrame.Angles(pitchCur,0,rollCur)
		body.CFrame=bodyCF
		local armUpperCF,armFootCF=nil,nil
		for _,leg in ipairs(legs) do
			local hipLocal=CFrame.Angles(0,math.rad(leg.angle),0)*Vector3.new(0,HIP_Y,HIP_R)
			local hipPos=bodyCF*hipLocal
			local ft=leg.footTarget
			local dx,dz=ft.X-hipPos.X,ft.Z-hipPos.Z
			local dh=math.sqrt(dx*dx+dz*dz)
			if dh<0.5 then local a=yaw+math.rad(leg.angle) dx,dz=math.sin(a)*0.5,math.cos(a)*0.5 dh=0.5 end
			local drop=hipPos.Y-ft.Y
			local maxD=UPPER_LEN+FOOT_LEN-0.4
			local minD=math.abs(UPPER_LEN-FOOT_LEN)+0.4
			local dist=math.sqrt(dh*dh+drop*drop)
			if dist>maxD then local k=maxD/dist dh,drop=dh*k,drop*k dist=maxD
			elseif dist<minD then drop=math.sqrt(math.max(minD*minD-dh*dh,0.25)) dist=math.sqrt(dh*dh+drop*drop) end
			local phi=math.atan2(drop,dh)
			local alpha=math.acos(math.clamp((UPPER_LEN*UPPER_LEN+dist*dist-FOOT_LEN*FOOT_LEN)/(2*UPPER_LEN*dist),-1,1))
			local beta=math.acos(math.clamp((UPPER_LEN*UPPER_LEN+FOOT_LEN*FOOT_LEN-dist*dist)/(2*UPPER_LEN*FOOT_LEN),-1,1))
			local upperPitch=phi-alpha
			local footExtra=math.pi-beta
			local legYaw=math.atan2(dx,dz)
			if leg.isArm then
				local blendT=nil
				if liftPhase==6 then blendT=math.clamp(phaseT/0.4,0,1) end
				if sdPhase==3 then blendT=math.clamp(sdT/0.3,0,1) end
				if poseU then
					local a=yaw+math.rad(leg.angle)
					legYaw=math.atan2(math.sin(a),math.cos(a))
					upperPitch,footExtra=math.rad(armUpperC),math.rad(armFootC)
				elseif blendT then
					upperPitch=math.rad(armUpperC)+(upperPitch-math.rad(armUpperC))*blendT
					footExtra=math.rad(armFootC)+(footExtra-math.rad(armFootC))*blendT
				end
			end
			leg.root.CFrame=CFrame.new(hipPos)*CFrame.Angles(0,legYaw,0)*CFrame.Angles(upperPitch,0,0)
			leg.foot.CFrame=leg.root.CFrame*CFrame.new(0,0,UPPER_LEN)*CFrame.Angles(footExtra,0,0)
			if leg.isArm then armUpperCF,armFootCF=leg.root.CFrame,leg.foot.CFrame end
		end
		local stepKey
		if maxDev>1.6 and mvMag>0.05 then stepKey="step" elseif mvMag>0.05 then stepKey="walk" else stepKey="idle" end
		if stepKey~=lastStepStatus then
			lastStepStatus=stepKey
			if stepKey=="step" then setStatus("🐾 Перешагиваю") elseif stepKey=="walk" then setStatus("🚶 Иду") else setStatus("✅ Стою") end
		end
		local hrp=getPlayerHRP()
		if hrp then
			local ridePos=(bodyCF*CFrame.new(0,RIDING_Y,0)).Position
			if sdPhase==1 then
				local t=smooth(math.clamp(phaseT/0.6,0,1))
				local held=(bodyCF*CFrame.new(0,RIDING_Y+2.0,2)).Position
				hrp.CFrame=CFrame.new(sdFrom:Lerp(held,t))*CFrame.Angles(0,yaw,0)
			elseif sdPhase==2 then
				local t=smooth(math.clamp(phaseT/1.0,0,1))
				local a=sdFrom:Lerp(sdMid,t) local b=sdMid:Lerp(sdTo,t)
				hrp.CFrame=CFrame.new(a:Lerp(b,t))*CFrame.Angles(0,yaw,0)
			elseif liftPhase==3 then
				local t=smooth(math.clamp(phaseT/0.7,0,1))
				local grab=(armFootCF*CFrame.new(0,2.6,FOOT_LEN)).Position
				hrp.CFrame=CFrame.new(boardStart:Lerp(grab,t))*CFrame.Angles(0,yaw,0)
			elseif liftPhase==4 then
				local t=smooth(math.clamp(phaseT/1.0,0,1))
				local hover=(bodyCF*CFrame.new(0,RIDING_Y+2.5,2)).Position
				hrp.CFrame=CFrame.new(liftFrom:Lerp(hover,t))*CFrame.Angles(0,yaw,0)
			elseif liftPhase==5 then
				local t=smooth(math.clamp(phaseT/0.9,0,1))
				hrp.CFrame=CFrame.new(liftFrom:Lerp(ridePos,t))*CFrame.Angles(0,yaw,0)
			elseif riding then
				hrp.CFrame=CFrame.new(ridePos)*CFrame.Angles(0,yaw,0)
			end
		end
		repSync(dt)
	end
	function spawnItems()
		local hrp=getPlayerHRP()
		local center=hrp and hrp.Position or Vector3.new(0,5,0)
		local cfgs={
			{Vector3.new(2.2,1.7,2.2),Color3.fromRGB(139,90,43)},{Vector3.new(2.2,1.7,2.2),Color3.fromRGB(210,180,140)},
			{Vector3.new(2.2,1.7,2.2),Color3.fromRGB(90,60,35)},{Vector3.new(2.6,3,2.2),Color3.fromRGB(120,80,50)},
			{Vector3.new(2.6,3,2.2),Color3.fromRGB(205,185,150)},{Vector3.new(1.7,2.2,1.7),Color3.fromRGB(255,150,200)},
			{Vector3.new(1.7,2.2,1.7),Color3.fromRGB(150,210,255)},{Vector3.new(1.7,2.2,1.7),Color3.fromRGB(160,255,160)},
			{Vector3.new(2.2,1.7,2.2),Color3.fromRGB(245,245,245)},
		}
		for i,cfg in ipairs(cfgs) do
			local p=Instance.new("Part",Workspace) p.Name="Item_"..i p.Size=cfg[1] p.Color=cfg[2]
			p.Position=center+Vector3.new(math.random(-14,14),math.random(5,10),math.random(-14,14))
			p.Material=Enum.Material.SmoothPlastic
		end
		setStatus("✅ Вещи заспавнены")
	end
	function setFrozen(v)
		local char=player.Character
		local hum=char and char:FindFirstChildOfClass("Humanoid")
		local hrp=char and char:FindFirstChild("HumanoidRootPart")
		if hum and hrp then hum.WalkSpeed=v and 0 or 16 hrp.Anchored=v end
		frozen=v
	end
	local function startSetdown(deleteAfter)
		if not spider then return end
		if modelKind=="shahed" or modelKind=="tripod" then
			local hrp=getPlayerHRP()
			if hrp and body then
				local side=body.CFrame*CFrame.new(6,0,0)
				local g=rayGround(side.Position.X,side.Position.Z,bodyYcur+40) or groundUnder
				hrp.CFrame=CFrame.new(side.Position.X,g+3,side.Position.Z)
			end
			riding=false
			setFrozen(false)
			if deleteAfter then deleteSpider() else setStatus(modelKind=="shahed" and "🚪 Ты слез с Шахеда" or "🚪 Ты слез с Трипода") end
			return
		end
		local hrp=getPlayerHRP()
		if not hrp then deleteSpider() return end
		pendingDelete=deleteAfter
		sdPhase,phaseT=1,0
		sdFrom=hrp.Position
		liftPhase=0 carried=false fetchMode=false
		setStatus(deleteAfter and "🕷️ Ставлю тебя и ухожу..." or "🕷️ Ставлю тебя...")
	end
	deleteSpider=function()
		setFrozen(false)
		riding,carried=false,false
		sdPhase,liftPhase,pendingDelete=0,0,false
		destroyRepToys()
		if spider then spider:Destroy() end
		spider,body,legs=nil,nil,{}
		followMode,fetchMode=false,false
		if followTog then followTog.Set(false) end
		local kindName=modelKind=="shahed" and "Шахед" or modelKind=="tripod" and "Трипод" or "Паук"
		setStatus("🗑️ "..kindName.." удалён, ты на земле")
		Notify("Rocer Hub","🗑️ "..kindName.." удалён",3)
	end
	function requestDelete()
		if spider and (riding or carried or liftPhase>0) then startSetdown(true) else deleteSpider() end
	end
	function liftMe()
		if not spider then setStatus("❌ Сначала включи модель!") return end
		if riding or sdPhase>0 then return end
		if modelKind=="shahed" then
			riding=true stats.lifts+=1
			setFrozen(true)
			local hrp=getPlayerHRP()
			if hrp and body then
				local ridePos=(body.CFrame*CFrame.new(0,SH_RIDE_Y,SH_RIDE_Z)).Position
				hrp.CFrame=CFrame.new(ridePos)*CFrame.Angles(0,yaw,0)
			end
			setStatus("✅ Ты на Шахеде! WASD/джойстик — полёт")
			Notify("Rocer Hub","✈️ Взлёт! Управление: WASD / джойстик",3)
			return
		end
		if modelKind=="tripod" then
			riding=true stats.lifts+=1
			setFrozen(true)
			local hrp=getPlayerHRP()
			if hrp and body then
				local ridePos=(body.CFrame*CFrame.new(0,trRideY,0)).Position
				hrp.CFrame=CFrame.new(ridePos)*CFrame.Angles(0,yaw,0)
			end
			setStatus("✅ Ты ПОД куполом трипода! WASD/джойстик — ходьба")
			Notify("Rocer Hub","🦿 Посадка под куполом! Управление: WASD / джойстик",3)
			return
		end
		fetchMode=true liftPhase,phaseT=0,0 stats.lifts+=1
		setStatus("⬆️ Паук идёт поднимать тебя лапой...")
	end
	function dismount()
		if not spider then setStatus("❌ Модель не заспавнена") return end
		if riding or carried then startSetdown(false)
		else
			local hrp=getPlayerHRP()
			if hrp and body then
				local front=body.CFrame*CFrame.new(0,0,BODY_W+1)
				local r=Workspace:Raycast(front.Position+Vector3.new(0,5,0),Vector3.new(0,-60,0),rpSpider)
				local gy=r and r.Position.Y or groundUnder
				hrp.CFrame=CFrame.new(front.Position.X,gy+3,front.Position.Z)
			end
			setFrozen(false)
			setStatus("🚪 Ты слез")
		end
	end
	function safeSpawn()
		local ok,err=pcall(spawnSpider)
		if not ok then
			warn("🕷️ Spider spawn error:",err)
			fail("ошибка: "..tostring(err))
		end
	end
end

-- ═══════════ ANTI-GRAB v3 (мгновенный перехват GrabParts) ═══════════
local antiGrab=false
local noTarget=false
local grabConn=nil
local lastGrabNotify=0
local function ownSet()
	local char=player.Character local set={}
	if char then for _,p in ipairs(char:GetDescendants()) do if p:IsA("BasePart") then set[p]=true end end end
	return set,char
end
local function killLink(d,set,char)
	if d:IsA("Weld") or d:IsA("WeldConstraint") then
		local p0,p1=d.Part0,d.Part1
		if p0 and p1 then
			local a,b=set[p0] or false,set[p1] or false
			if a~=b then d:Destroy() return true end
			if a and b and not d:IsDescendantOf(char) then d:Destroy() return true end
		end
		return false
	end
	if d:IsA("BallSocketConstraint") or d:IsA("HingeConstraint") or d:IsA("SocketConstraint") or d:IsA("RopeConstraint") or d:IsA("RodConstraint") or d:IsA("SpringConstraint") then
		local a0,a1=d.Attachment0,d.Attachment1
		local p0=a0 and a0.Parent local p1=a1 and a1.Parent
		local a=p0 and set[p0] or false local b=p1 and set[p1] or false
		if a or b then d:Destroy() return true end
		return false
	end
	if d:IsA("AlignPosition") or d:IsA("AlignOrientation") or d:IsA("VectorForce") or d:IsA("Torque") or d:IsA("BodyPosition") or d:IsA("BodyVelocity") or d:IsA("BodyThrust") or d:IsA("BodyGyro") or d:IsA("BodyAngularVelocity") or d:IsA("RocketPropulsion") or d:IsA("LineForce") then
		local host=d.Parent local a0=d.Attachment0 local p0=a0 and a0.Parent
		if (host and set[host]) or (p0 and set[p0]) then
			if not d.Name:find("^Rocer") then d:Destroy() return true end
		end
		return false
	end
	return false
end
local function fireStruggle()
	local ce=ReplicatedStorage:FindFirstChild("CharacterEvents")
	if ce then local st=ce:FindFirstChild("Struggle") if st then pcall(function() st:FireServer() end) end end
	local gce=ReplicatedStorage:FindFirstChild("GameCorrectionEvents")
	if gce then local sv=gce:FindFirstChild("StopAllVelocity") if sv then pcall(function() sv:FireServer() end) end end
end
local function breakGrab(model)
	local set,char=ownSet()
	if char then
		for _,d in ipairs(model:GetDescendants()) do if killLink(d,set,char) then stats.blocked+=1 end end
		for _,d in ipairs(char:GetDescendants()) do if killLink(d,set,char) then stats.blocked+=1 end end
	end
	local gp=model:FindFirstChild("GrabPart")
	if gp then
		for _,d in ipairs(gp:GetChildren()) do
			if d:IsA("WeldConstraint") or d:IsA("Weld") then d:Destroy() stats.blocked+=1 end
		end
	end
	fireStruggle()
	local c=player.Character
	if c then
		local hum=c:FindFirstChildOfClass("Humanoid")
		local hrp=c:FindFirstChild("HumanoidRootPart")
		if hum then hum.PlatformStand=false hum.Sit=false hum:ChangeState(Enum.HumanoidStateType.GettingUp) end
		if hrp then hrp.AssemblyLinearVelocity=Vector3.new(0,0,0) hrp.AssemblyAngularVelocity=Vector3.new(0,0,0) end
	end
	if os.clock()-lastGrabNotify>1 then
		lastGrabNotify=os.clock()
		Notify("Rocer Hub","🛡️ Grab перехвачен и разорван",2)
	end
end
local function onGrabParts(model)
	task.spawn(function()
		for _=1,3 do
			if not model.Parent then break end
			breakGrab(model)
			task.wait(0.05)
		end
	end)
end
local function setAntiGrab(on)
	antiGrab=on
	if on and not grabConn then
		grabConn=Workspace.ChildAdded:Connect(function(c)
			if c.Name=="GrabParts" then onGrabParts(c) end
		end)
		local ex=Workspace:FindFirstChild("GrabParts")
		if ex then onGrabParts(ex) end
	elseif not on and grabConn then
		grabConn:Disconnect() grabConn=nil
	end
end
local function setNoTarget(on)
	noTarget=on
	local char=player.Character
	if char then
		for _,p in ipairs(char:GetDescendants()) do
			if p:IsA("BasePart") then p.CanQuery=not on p.CanTouch=not on end
		end
	end
end
player.CharacterAdded:Connect(function(char)
	if noTarget then
		task.spawn(function()
			char:WaitForChild("HumanoidRootPart",3)
			for _,p in ipairs(char:GetDescendants()) do
				if p:IsA("BasePart") then p.CanQuery=false p.CanTouch=false end
			end
		end)
	end
end)
local function antiGrabFast()
	if noTarget then
		local char=player.Character
		if char then
			for _,p in ipairs(char:GetDescendants()) do
				if p:IsA("BasePart") and (p.CanQuery or p.CanTouch) then p.CanQuery=false p.CanTouch=false end
			end
		end
	end
	if not antiGrab then return end
	local set,char=ownSet()
	if not char then return end
	local hum=char:FindFirstChildOfClass("Humanoid")
	local hrp=char:FindFirstChild("HumanoidRootPart")
	local touched=false
	for _,d in ipairs(char:GetDescendants()) do
		if d:IsA("Attachment") then
			if not d.Name:find("^Rocer") then d:Destroy() touched=true stats.blocked+=1 end
		elseif d:IsA("Motor6D") then
			if not d.Enabled then d.Enabled=true touched=true end
		else
			if killLink(d,set,char) then touched=true stats.blocked+=1 end
		end
	end
	if hum then
		if hum.PlatformStand then hum.PlatformStand=false touched=true end
		if hum.Sit then hum.Sit=false touched=true end
		if touched then hum:ChangeState(Enum.HumanoidStateType.GettingUp) end
	end
	if touched and hrp then
		hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
		hrp.AssemblyAngularVelocity=Vector3.new(0,0,0)
	end
end
local function antiGrabSlow()
	if not antiGrab then return end
	local set,char=ownSet()
	if not char then return end
	local touched=false
	for _,plr in ipairs(Players:GetPlayers()) do
		if plr~=player and plr.Character then
			for _,d in ipairs(plr.Character:GetDescendants()) do
				if killLink(d,set,char) then touched=true stats.blocked+=1 end
			end
		end
	end
	for _,d in ipairs(Workspace:GetDescendants()) do
		if d:IsA("Weld") or d:IsA("WeldConstraint") or d:IsA("Constraint") or d:IsA("AlignPosition") or d:IsA("AlignOrientation") or d:IsA("VectorForce") or d:IsA("BodyPosition") or d:IsA("BodyVelocity") or d:IsA("BodyGyro") or d:IsA("BodyThrust") or d:IsA("RocketPropulsion") or d:IsA("LineForce") or d:IsA("Torque") then
			if not (char and d:IsDescendantOf(char)) then
				if killLink(d,set,char) then touched=true stats.blocked+=1 end
			end
		end
	end
	if touched then
		local hrp=char:FindFirstChild("HumanoidRootPart")
		if hrp then hrp.AssemblyLinearVelocity=Vector3.new(0,0,0) hrp.AssemblyAngularVelocity=Vector3.new(0,0,0) end
		local hum=char:FindFirstChildOfClass("Humanoid")
		if hum then hum:ChangeState(Enum.HumanoidStateType.GettingUp) end
	end
end

-- ═══════════ EFFECT 1 ═══════════
local chase={}
local targetList={}
local loopSelected,loopServer=false,false
local function ragdollOn(plr)
	local char=plr.Character if not char then return nil end
	local hum=char:FindFirstChildOfClass("Humanoid")
	local motors={}
	for _,d in ipairs(char:GetDescendants()) do if d:IsA("Motor6D") and d.Enabled then d.Enabled=false table.insert(motors,d) end end
	if hum then hum.PlatformStand=true end
	return motors
end
local function ragdollOff(entry)
	for _,m in ipairs(entry.motors or {}) do if m.Parent then m.Enabled=true end end
	local char=entry.plr.Character
	local hum=char and char:FindFirstChildOfClass("Humanoid")
	if hum then hum.PlatformStand=false hum:ChangeState(Enum.HumanoidStateType.GettingUp) end
end
local function applyChase(plr)
	if plr==player then return false end
	local char=plr.Character
	local hrp=char and char:FindFirstChild("HumanoidRootPart")
	local myHrp=getPlayerHRP()
	if not hrp or not myHrp then return false end
	if chase[plr] then return true end
	local entry={plr=plr,motors=ragdollOn(plr) or {}}
	local att0=Instance.new("Attachment",hrp) att0.Name="RocerChaseA"
	local att1=Instance.new("Attachment",myHrp) att1.Name="RocerChaseB" att1.Position=Vector3.new(0,2.5,-6)
	local ap=Instance.new("AlignPosition",hrp) ap.Attachment0=att0 ap.Attachment1=att1 ap.Mode=Enum.PositionAlignmentMode.TwoAttachment ap.Responsiveness=10 ap.MaxForce=60000 ap.RigidityEnabled=false
	local ao=Instance.new("AlignOrientation",hrp) ao.Attachment0=att0 ao.Attachment1=att1 ao.Mode=Enum.OrientationAlignmentMode.TwoAttachment ao.Responsiveness=6 ao.MaxTorque=60000
	entry.att0,entry.att1,entry.ap,entry.ao=att0,att1,ap,ao
	chase[plr]=entry stats.effects+=1
	return true
end
local function clearChase(plr)
	local e=chase[plr] if not e then return end
	for _,k in ipairs({"ap","ao","att0","att1"}) do if e[k] then e[k]:Destroy() end end
	ragdollOff(e) chase[plr]=nil
end
local function clearAllChase() for plr in pairs(chase) do clearChase(plr) end end
local function chaseTick(dt)
	local myHrp=getPlayerHRP() if not myHrp then return end
	local behind=myHrp.Position-myHrp.CFrame.LookVector*6+Vector3.new(0,2.5,0)
	for plr,e in pairs(chase) do
		local char=plr.Character
		local hrp=char and char:FindFirstChild("HumanoidRootPart")
		if not hrp then clearChase(plr)
		else
			if e.att1 and e.att1.Parent==myHrp then e.att1.Position=Vector3.new(0,2.5,-6) end
			local hum=char:FindFirstChildOfClass("Humanoid")
			if hum and not hum.PlatformStand then hum.PlatformStand=true end
			for _,d in ipairs(char:GetDescendants()) do if d:IsA("Motor6D") and d.Enabled then d.Enabled=false end end
			local k=1-math.exp(-dt*3.2)
			local nxt=hrp.Position:Lerp(behind,k)
			hrp.CFrame=CFrame.lookAt(nxt,myHrp.Position)*CFrame.Angles(math.rad(70),0,0)
			hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
			hrp.AssemblyAngularVelocity=Vector3.new(0,0,0)
		end
	end
end

-- ═══════════ EFFECT 2 ═══════════
local rockets={}
local rocketCount=3
local ROCKET_NAMES={"rocket","firework","missile"}
local function buildRocketParts(parent)
	local parts={}
	local RED=Color3.fromRGB(196,62,62) local DARK=Color3.fromRGB(140,30,36) local GEM=Color3.fromRGB(235,20,30)
	local function mk(size,cf,color,shape)
		local p=Instance.new("Part",parent) p.Size=size p.CFrame=cf p.Color=color p.Material=Enum.Material.SmoothPlastic p.CanCollide=false p.Anchored=true p.Massless=true
		if shape then p.Shape=shape end
		table.insert(parts,p) return p
	end
	mk(Vector3.new(1,3,1),CFrame.new(0,0,0),RED,Enum.PartType.Cylinder)
	for i=0,3 do local a=math.rad(i*90) mk(Vector3.new(0.5,1.1,0.5),CFrame.new(math.sin(a)*0.22,2,math.cos(a)*0.22)*CFrame.Angles(0,a,math.rad(20)),DARK,Enum.PartType.Wedge) end
	for _,y in ipairs({-1.4,0.2}) do for i=0,3 do local a=math.rad(i*90+45) mk(Vector3.new(0.16,1.1,0.8),CFrame.new(math.sin(a)*0.62,y,math.cos(a)*0.62)*CFrame.Angles(0,a,0),DARK,Enum.PartType.Wedge) end end
	mk(Vector3.new(0.5,0.5,0.12),CFrame.new(0,0.1,0.55)*CFrame.Angles(0,0,math.rad(45)),GEM)
	return parts
end
local function makeRocket()
	local root=Instance.new("Part",Workspace) root.Name="RocerRocket" root.Size=Vector3.new(0.2,0.2,0.2) root.Transparency=1 root.CanCollide=false root.Anchored=true root.Massless=true
	local parts=tryCloneToy("rocket",ROCKET_NAMES,root,4.2,false)
	if not parts then parts=buildRocketParts(root) end
	local decor=recordDecor(parts,root.CFrame)
	local host=parts[1]
	local att=Instance.new("Attachment",host) att.Name="RocerTrail"
	local fire=Instance.new("ParticleEmitter",att) fire.Texture="rbxasset://textures/particles/fire_main.dds" fire.Color=ColorSequence.new(Color3.fromRGB(255,200,80),Color3.fromRGB(255,70,20)) fire.Size=NumberSequence.new(1.2,0.2) fire.Lifetime=NumberRange.new(0.25,0.5) fire.Rate=90 fire.Speed=NumberRange.new(2,6) fire.SpreadAngle=Vector2.new(20,20) fire.LightEmission=1
	local smoke=Instance.new("ParticleEmitter",att) smoke.Texture="rbxasset://textures/particles/smoke_main.dds" smoke.Color=ColorSequence.new(Color3.fromRGB(120,120,120)) smoke.Size=NumberSequence.new(0.8,2.2) smoke.Lifetime=NumberRange.new(0.5,0.9) smoke.Rate=40 smoke.Speed=NumberRange.new(1,3) smoke.Transparency=NumberSequence.new(0.5,1)
	local light=Instance.new("PointLight",host) light.Color=Color3.fromRGB(255,140,50) light.Range=14 light.Brightness=2.5
	return root,decor
end
local function explodeAt(pos,targetPlr)
	local ball=Instance.new("Part",Workspace) ball.Name="RocerBoom" ball.Shape=Enum.PartType.Ball ball.Anchored=true ball.CanCollide=false ball.Material=Enum.Material.Neon ball.Color=Color3.fromRGB(255,160,50) ball.Size=Vector3.new(1,1,1) ball.CFrame=CFrame.new(pos)
	local light=Instance.new("PointLight",ball) light.Color=Color3.fromRGB(255,150,60) light.Range=34 light.Brightness=7
	local fire=Instance.new("ParticleEmitter",ball) fire.Texture="rbxasset://textures/particles/fire_main.dds" fire.Color=ColorSequence.new(Color3.fromRGB(255,210,90),Color3.fromRGB(255,60,20)) fire.Size=NumberSequence.new(3.5,0.4) fire.Lifetime=NumberRange.new(0.3,0.6) fire.Speed=NumberRange.new(22,48) fire.SpreadAngle=Vector2.new(180,180) fire.LightEmission=1 fire.Rate=0 fire:Emit(45)
	local smoke=Instance.new("ParticleEmitter",ball) smoke.Texture="rbxasset://textures/particles/smoke_main.dds" smoke.Color=ColorSequence.new(Color3.fromRGB(90,90,90)) smoke.Size=NumberSequence.new(2,5) smoke.Lifetime=NumberRange.new(0.6,1.1) smoke.Speed=NumberRange.new(8,20) smoke.SpreadAngle=Vector2.new(180,180) smoke.Transparency=NumberSequence.new(0.4,1) smoke.Rate=0 smoke:Emit(25)
	TweenService:Create(ball,TweenInfo.new(0.45,Enum.EasingStyle.Quad,Enum.EasingDirection.Out),{Size=Vector3.new(15,15,15),Transparency=1}):Play()
	TweenService:Create(light,TweenInfo.new(0.45),{Brightness=0}):Play()
	task.delay(0.8,function() if ball then ball:Destroy() end end)
	if targetPlr then
		local char=targetPlr.Character
		if char then
			pcall(function() char:BreakJoints() end)
			for _,p in ipairs(char:GetDescendants()) do
				if p:IsA("BasePart") then
					pcall(function()
						local dir=(p.Position-pos) dir=dir.Magnitude>0.1 and dir.Unit or Vector3.new(0,1,0)
						p.AssemblyLinearVelocity=dir*60+Vector3.new(0,40,0)
						p.AssemblyAngularVelocity=Vector3.new(math.random(-8,8),math.random(-8,8),math.random(-8,8))
					end)
				end
			end
			task.delay(0.55,function() if char and char.Parent then char:Destroy() end end)
		end
	end
end
local function launchRocket(targetPlr,idx)
	if #rockets>80 then return end
	local myHrp=getPlayerHRP()
	local tchar=targetPlr.Character
	local thrp=tchar and tchar:FindFirstChild("HumanoidRootPart")
	if not myHrp or not thrp then return end
	local root,decor=makeRocket()
	local a=(idx or 1)*2.4+math.random()*1.5
	local origin=myHrp.Position+Vector3.new(math.sin(a)*14,20+math.random(0,8),math.cos(a)*14)
	root.CFrame=CFrame.new(origin)
	applyDecor(decor,root.CFrame)
	local dir=(thrp.Position-origin) dir=dir.Magnitude>0.1 and dir.Unit or Vector3.new(0,-1,0)
	table.insert(rockets,{root=root,decor=decor,vel=dir*40,speed=68+math.random(0,22),target=targetPlr,lastPos=thrp.Position,t=0})
	stats.rockets+=1 stats.effects+=1
end
local function rocketsTick(dt)
	for i=#rockets,1,-1 do
		local r=rockets[i]
		r.t+=dt
		local tchar=r.target.Character
		local thrp=tchar and tchar:FindFirstChild("HumanoidRootPart")
		if thrp then r.lastPos=thrp.Position end
		local aim=r.lastPos
		local pos=r.root.Position
		local to=aim-pos
		local dist=to.Magnitude
		local dir=dist>0.1 and to.Unit or r.vel.Unit
		local k=math.min(1,dt*4.5)
		r.vel=r.vel:Lerp(dir*r.speed,k)
		local nxt=pos+r.vel*dt
		r.root.CFrame=CFrame.lookAt(nxt,nxt+r.vel)*CFrame.Angles(math.rad(-90),0,0)
		applyDecor(r.decor,r.root.CFrame)
		if dist<3.6 or r.t>14 then
			explodeAt(nxt,thrp and r.target or nil)
			r.root:Destroy()
			table.remove(rockets,i)
		end
	end
end
local function clearAllRockets() for _,r in ipairs(rockets) do if r.root then r.root:Destroy() end end rockets={} end
local function launchWave(targets)
	local n=0
	for _,plr in ipairs(targets) do
		if plr and plr~=player and plr.Parent then
			for i=1,rocketCount do launchRocket(plr,i+n) end
			n+=1
		end
	end
	return n
end
local effectDropRef=nil
local function currentEffect() return effectDropRef and effectDropRef.Get() or 1 end
local function applyEffectTo(targets)
	local eff=currentEffect() local n=0
	if eff==1 then for _,plr in ipairs(targets) do if applyChase(plr) then n+=1 end end
	else n=launchWave(targets) end
	return n
end
local function refreshLoopTargets()
	if loopSelected then
		local list=#targetList>0 and targetList or nil
		if list then applyEffectTo(list) end
	end
	if loopServer then
		local all={}
		for _,plr in ipairs(Players:GetPlayers()) do if plr~=player then table.insert(all,plr) end end
		applyEffectTo(all)
	end
end
Players.PlayerRemoving:Connect(function(plr)
	clearChase(plr)
	for i=#targetList,1,-1 do if targetList[i]==plr then table.remove(targetList,i) end end
end)
player.CharacterAdded:Connect(function(char)
	riding,carried,frozen=false,false,false
	liftPhase,phaseT,sdPhase=0,0,0
	pendingDelete=false
	char:WaitForChild("HumanoidRootPart")
	char:WaitForChild("Humanoid")
	if rpSpider and spider then
		rpSpider.FilterDescendantsInstances={spider,char}
		fetchMode=true
		setStatus(modelKind=="shahed" and "🔄 Респавн! Шахед летит за тобой..." or modelKind=="tripod" and "🔄 Респавн! Трипод идёт за тобой..." or "🔄 Респавн! Паук идёт за тобой...")
	end
end)

-- ═══════════ GUI: HOME ═══════════
local homeTab=Hub.NewTab("Home","⌂")
local welcomeSec=Hub.NewSection(homeTab,"Welcome Back","♛")
Hub.NewImage(welcomeSec,150,"rbxthumb://type=AvatarHeadShot&id="..player.UserId.."&w=420&h=420")
local hour=tonumber(os.date("*t").hour) or 12
local greet=(hour<6 and "Good night") or (hour<12 and "Good morning") or (hour<18 and "Good afternoon") or "Good evening"
Hub.NewLabel(welcomeSec,"Rocer Hub v2.7")
local greetLbl=Hub.NewLabel(welcomeSec,greet..", "..player.DisplayName..".")
greetLbl.TextColor3=T.text
Hub.NewLabel(welcomeSec,"Made by Rocer • FTAP edition")
local quickRow=Instance.new("Frame",welcomeSec.content) quickRow.Size=UDim2.new(1,0,0,32) quickRow.BackgroundTransparency=1
local function quickBtn(x,w,text,tab)
	local b=Instance.new("TextButton",quickRow) b.Position=UDim2.new(x,0,0,0) b.Size=UDim2.new(w,-4,1,0) b.BackgroundColor3=T.el b.BorderSizePixel=0 b.Text=text b.TextColor3=T.text b.TextSize=12 b.Font=Enum.Font.GothamMedium corner(b,6) stroke(b,T.border)
	b.MouseButton1Click:Connect(function() Hub.Select(tab) end) return b
end
register(welcomeSec,quickRow,32,"quick access")
local overviewSec=Hub.NewSection(homeTab,"Overview","📈")
local subBar=Instance.new("Frame",overviewSec.content) subBar.Size=UDim2.new(1,0,0,32) subBar.BackgroundTransparency=1
local subTabs,subPanels={},{}
local function statRow(parent,y,key)
	lbl(parent,key,12,T.gray,false,UDim2.new(0,4,0,y),UDim2.new(0.5,0,0,22)).TextYAlignment="Center"
	local v=lbl(parent,"-",12,T.text,true,UDim2.new(0.5,0,0,y),UDim2.new(0.5,-4,0,22)) v.TextXAlignment="Right" v.TextYAlignment="Center" return v
end
local statVals={}
local function makePanel(name,keys)
	local panel=Instance.new("Frame",overviewSec.content) panel.Size=UDim2.new(1,0,0,176) panel.BackgroundColor3=T.el panel.BackgroundTransparency=0.4 panel.BorderSizePixel=0 corner(panel,6)
	statVals[name]={}
	for i,k in ipairs(keys) do statVals[name][k]=statRow(panel,(i-1)*28+4,k) end
	local rec=register(overviewSec,panel,176,name) rec.tabHidden=(name~="Session") panel.Visible=(name=="Session") subPanels[name]=rec
	return panel
end
makePanel("Session",{"Time","FPS","Players","Spider","Anti-Grab","Rockets live"})
makePanel("License",{"Product","Build","Access","Executor","Place"})
makePanel("Usage",{"Spawns","Lifts","Effects applied","Grabs blocked","Rockets fired"})
local function selectSub(name)
	for n,rec in pairs(subPanels) do rec.tabHidden=(n~=name) end
	for n,b in pairs(subTabs) do b.BackgroundColor3=(n==name) and T.accent or T.el b.BackgroundTransparency=(n==name) and 0 or 0.4 end
	overviewSec:Relayout()
end
for i,name in ipairs({"Session","License","Usage"}) do
	local b=Instance.new("TextButton",subBar) b.Position=UDim2.new((i-1)/3,2,0,0) b.Size=UDim2.new(1/3,-4,1,0) b.BackgroundColor3=T.el b.BorderSizePixel=0 b.Text=name b.TextColor3=T.text b.TextSize=12 b.Font=Enum.Font.GothamMedium corner(b,6) stroke(b,T.border)
	b.MouseButton1Click:Connect(function() selectSub(name) end) subTabs[name]=b
end
register(overviewSec,subBar,32,"session license usage")
selectSub("Session")
local execName="Unknown"
pcall(function() if identifyexecutor then execName=identifyexecutor() end end)
statVals.License.Product.Text="Rocer Hub"
statVals.License.Build.Text="v2.7"
statVals.License.Access.Text="Free / keyless"
statVals.License.Executor.Text=execName
statVals.License.Place.Text="FTAP"

-- ═══════════ GUI: PLAYER ═══════════
local playerTab=Hub.NewTab("Player","P")
local guardSec=Hub.NewSection(playerTab,"Protection","🛡")
antiTog=Hub.NewToggle(guardSec,"Anti-Grab (никто не схватит)",false,function(on)
	setAntiGrab(on)
	stats.toggles+=1
	setStatus(on and "🛡️ Anti-Grab ВКЛ (перехват GrabParts)" or "🛡️ Anti-Grab ВЫКЛ")
	Notify("Rocer Hub",on and "🛡️ Anti-Grab ВКЛ: граб рвётся мгновенно" or "🛡️ Anti-Grab ВЫКЛ",3)
end)
Hub.NewToggle(guardSec,"No-Target (локально: лучи/тачи не видят)",false,function(on)
	setNoTarget(on)
	Notify("Rocer Hub",on and "👻 No-Target ВКЛ (локально)" or "👻 No-Target ВЫКЛ",3)
end)
Hub.NewLabel(guardSec,"Чужой прицел клиентом не убрать; граб ломается перехватом GrabParts + Struggle")
Hub.NewButton(guardSec,"Reset Character",function()
	local hum=player.Character and player.Character:FindFirstChildOfClass("Humanoid")
	if hum then hum.Health=0 end
end)
local pCtrlSec=Hub.NewSection(playerTab,"Control","C")
Hub.NewSlider(pCtrlSec,"My WalkSpeed",16,120,16,function(v)
	local hum=player.Character and player.Character:FindFirstChildOfClass("Humanoid")
	if hum and not frozen then hum.WalkSpeed=v end
end)
Hub.NewLabel(pCtrlSec,"F11 = Anti-Grab вкл/выкл")
Hub.NewLabel(pCtrlSec,"Паук/Шахед/Трипод, Cleaner и Aura во вкладке Fun")

-- ═══════════ GUI: FUN ═══════════
local funTab=Hub.NewTab("Fun","★")
local spiderSec=Hub.NewSection(funTab,"Spider / Shahed / Tripod","S",1)
local liftBtn
Hub.NewDropdown(spiderSec,"Model",{"Паук (Spider)","Шахед (Shahed)","Трипод (WoW Tripod)"},1,function(i)
	modelKind=(i==2) and "shahed" or (i==3) and "tripod" or "spider"
	if liftBtn then liftBtn.Text=(modelKind=="spider") and "Lift Me (Leg)" or "Take Me (Ride)" end
	setStatus(i==2 and "✈️ Модель: Шахед" or (i==3 and "🦿 Модель: Трипод (War of the Worlds)" or "🕷️ Модель: Паук"))
	if spider then deleteSpider() safeSpawn() end
end)
spiderTog=Hub.NewToggle(spiderSec,"Spider / Shahed / Tripod Enabled",false,function(on)
	stats.toggles+=1
	if on then safeSpawn() else requestDelete() end
	Notify("Rocer Hub",on and (modelKind=="shahed" and "✈️ Шахед ВКЛ (строится)" or modelKind=="tripod" and "🦿 Трипод ВКЛ (строится)" or "🕷️ Паук ВКЛ (строится)") or "🚫 Модель ВЫКЛ",3)
end)
followTog=Hub.NewToggle(spiderSec,"Follow Mode",false,function(on)
	followMode=on if on then fetchMode=false end
	setStatus(on and "🎯 Следование ВКЛ" or "🎯 Следование ВЫКЛ")
end)
liftBtn=Hub.NewButton(spiderSec,"Lift Me (Leg)",liftMe)
Hub.NewButton(spiderSec,"Dismount",dismount)
Hub.NewButton(spiderSec,"AUTO (Spawn+Lift)",function()
	if not spider then spiderTog.Set(true) safeSpawn() end
	if modelKind=="spider" then fetchMode=true setStatus("🔄 Авто: паук идёт поднимать!") else liftMe() end
end)
Hub.NewSlider(spiderSec,"Walk Speed (Spider/Tripod)",4,40,16,function(v) WALK_SPEED=v end)
Hub.NewSlider(spiderSec,"Fly Speed (Shahed)",8,120,30,function(v) FLY_SPEED=v end)
Hub.NewSlider(spiderSec,"Fly Height (Shahed)",4,80,14,function(v) flightHeight=v end)
Hub.NewLabel(spiderSec,"Шахед: паллета + лестницы • дельта-крылья, кили, винт")
Hub.NewLabel(spiderSec,"Трипод v4: ×3 выше, купол-полусфера с загибом, фонарь-глаз, кабина Grass box")
Hub.NewLabel(spiderSec,"♻️ v2.7: лимит → спавн ВЫКЛЮЧАЕТСЯ, недостающее берётся с карты (весь мир)")
Hub.NewLabel(spiderSec,"F5 спавн • F7 follow • F8 взять • F9 слезть • F10 удалить")

local effSec=Hub.NewSection(funTab,"Effects","✦",2)
local function playerOptions()
	local opts,map={},{}
	for _,plr in ipairs(Players:GetPlayers()) do
		if plr~=player then table.insert(opts,plr.DisplayName.." (@"..plr.Name..")") table.insert(map,plr) end
	end
	if #opts==0 then opts={"None"} map={nil} end
	return opts,map
end
local pOpts,pMap=playerOptions()
local selectedIdx=1
local targetDrop=Hub.NewDropdown(effSec,"Targets",pOpts,1,function(i) selectedIdx=i end)
local listLbl
local addRow=Instance.new("Frame",effSec.content) addRow.Size=UDim2.new(1,0,0,30) addRow.BackgroundTransparency=1
lbl(addRow,"Add To List",13,T.text,false,UDim2.new(0,4,0,0),UDim2.new(0.6,0,1,0)).TextYAlignment="Center"
local addBtn=Instance.new("TextButton",addRow) addBtn.Position=UDim2.new(0.6,0,0,0) addBtn.Size=UDim2.new(0.4,-4,1,0) addBtn.BackgroundColor3=T.el addBtn.BorderSizePixel=0 addBtn.Text="None" addBtn.TextColor3=T.text addBtn.TextSize=12 addBtn.Font=Enum.Font.GothamMedium corner(addBtn,6) stroke(addBtn,T.border)
register(effSec,addRow,30,"add to list")
listLbl=Hub.NewLabel(effSec,"Список: пусто")
local function refreshListLbl()
	if #targetList==0 then listLbl.Text="Список: пусто" addBtn.Text="None"
	else
		local names={} for _,plr in ipairs(targetList) do table.insert(names,plr.DisplayName) end
		listLbl.Text="Список: "..table.concat(names,", ") addBtn.Text=tostring(#targetList)
	end
end
addBtn.MouseButton1Click:Connect(function()
	local plr=pMap[selectedIdx]
	if not plr then setStatus("❌ Нет выбранного игрока") return end
	for _,v in ipairs(targetList) do if v==plr then setStatus("ℹ️ Уже в списке") return end end
	table.insert(targetList,plr) refreshListLbl()
	setStatus("➕ "..plr.DisplayName.." в списке целей")
end)
Hub.NewButton(effSec,"Clear List",function() targetList={} refreshListLbl() setStatus("🧹 Список целей очищен") end)
effectDropRef=Hub.NewDropdown(effSec,"Effects",{"Преследование (Ragdoll Chase)","Ракеты (Homing Rockets)"},1,function(i)
	setStatus(i==1 and "🎯 Эффект: преследование" or "🚀 Эффект: ракеты")
end)
Hub.NewSlider(effSec,"Rockets Count",1,12,3,function(v) rocketCount=v end)
Hub.NewToggle(effSec,"Loop Apply Method Selected",false,function(on) loopSelected=on end)
Hub.NewToggle(effSec,"Loop Apply Method Server",false,function(on) loopServer=on end)
local function effNameStr() return currentEffect()==1 and "преследование" or "ракеты" end
local function namesStr(targets)
	local ns={}
	for i,plr in ipairs(targets) do if i<=3 then table.insert(ns,"@"..plr.Name) end end
	local s=table.concat(ns,", ")
	if #targets>3 then s=s.." +"..(#targets-3) end
	return s
end
Hub.NewButton(effSec,"Apply Method Selected",function()
	local targets={}
	if #targetList>0 then for _,plr in ipairs(targetList) do table.insert(targets,plr) end
	else local plr=pMap[selectedIdx] if plr then table.insert(targets,plr) end end
	local n=applyEffectTo(targets)
	if n>0 then
		setStatus("✅ Применено: "..effNameStr().." → "..namesStr(targets))
		Notify("Rocer Hub","Применена функция ("..effNameStr()..") для игрока "..namesStr(targets),4)
	else
		setStatus("❌ Нет цели (выбери игрока)")
	end
end)
Hub.NewButton(effSec,"Apply Method Server",function()
	local all={}
	for _,plr in ipairs(Players:GetPlayers()) do if plr~=player then table.insert(all,plr) end end
	local n=applyEffectTo(all)
	setStatus("🌐 Применено ко всему серверу ("..n..")")
	Notify("Rocer Hub","Применена функция ("..effNameStr()..") ко всему серверу ("..n..")",4)
end)
Hub.NewButton(effSec,"Stop / Clear Effects",function()
	clearAllChase() clearAllRockets()
	setStatus("🧹 Эффекты сняты")
	Notify("Rocer Hub","🧹 Эффекты сняты",3)
end)
local function refreshTargets()
	pOpts,pMap=playerOptions()
	targetDrop.Refresh(pOpts)
	selectedIdx=math.clamp(selectedIdx,1,#pOpts)
	for i=#targetList,1,-1 do if not targetList[i].Parent then table.remove(targetList,i) end end
	refreshListLbl()
end
Players.PlayerAdded:Connect(refreshTargets)
Players.PlayerRemoving:Connect(function() task.defer(refreshTargets) end)
refreshListLbl()

-- ═══════════ CLEANER ═══════════
do
	local cleanSec=Hub.NewSection(funTab,"Cleaner","🧹",1)
	local cleanCat=1 cleanScope=1 cleanNotMine=true cleanRepeat=false
	Hub.NewDropdown(cleanSec,"Category",{"All items","Ladders only","Pallets only"},1,function(i) cleanCat=i end)
	local scopeOpts,scopeMap={"All server"},{}
	local scopeDrop=Hub.NewDropdown(cleanSec,"Whose items",scopeOpts,1,function(i) cleanScope=i end)
	Hub.NewToggle(cleanSec,"Don't delete my items",true,function(on) cleanNotMine=on end)
	Hub.NewToggle(cleanSec,"Repeat (auto-delete new)",false,function(on)
		cleanRepeat=on
		setStatus(on and "🔁 Cleaner: повтор ВКЛ" or "🔁 Cleaner: повтор ВЫКЛ")
	end)
	local function refreshScope()
		scopeOpts={"All server"} scopeMap={}
		for _,plr in ipairs(Players:GetPlayers()) do
			if plr~=player then table.insert(scopeOpts,plr.DisplayName) table.insert(scopeMap,plr) end
		end
		scopeDrop.Refresh(scopeOpts)
		cleanScope=math.clamp(cleanScope,1,#scopeOpts)
	end
	Players.PlayerAdded:Connect(refreshScope)
	Players.PlayerRemoving:Connect(function() task.defer(refreshScope) end)
	refreshScope()
	local function foldersForScope()
		local list={}
		if cleanScope==1 then
			for _,plr in ipairs(Players:GetPlayers()) do
				local f=Workspace:FindFirstChild(plr.Name.."SpawnedInToys")
				if f then table.insert(list,{folder=f,own=(plr==player)}) end
			end
		else
			local plr=scopeMap[cleanScope]
			if plr then
				local f=Workspace:FindFirstChild(plr.Name.."SpawnedInToys")
				if f then table.insert(list,{folder=f,own=(plr==player)}) end
			end
		end
		return list
	end
	local function matchCat(name)
		local nl=name:lower()
		if cleanCat==2 then return nl:find("ladder",1,true)~=nil
		elseif cleanCat==3 then return nl:find("pallet",1,true)~=nil
		else return true end
	end
	local function deletePass()
		local n=0
		for _,entry in ipairs(foldersForScope()) do
			if not (cleanNotMine and entry.own) then
				for _,m in ipairs(entry.folder:GetChildren()) do
					if (m:IsA("Model") or m:IsA("BasePart")) and matchCat(m.Name) then
						destroyToyServer(m) n+=1
					end
				end
			end
		end
		return n
	end
	Hub.NewButton(cleanSec,"Delete now",function()
		local n=deletePass()
		setStatus("🧹 Удалено вещей: "..n)
		Notify("Rocer Hub","🧹 Удалено вещей: "..n,3)
	end)
	local repT=0
	RunService.Heartbeat:Connect(function(dt)
		if not cleanRepeat then return end
		repT+=dt
		if repT>0.5 then repT=0 deletePass() end
	end)
end

-- ═══════════ TOYS AURA ═══════════
do
	local auraSec=Hub.NewSection(funTab,"Toys Aura","✨",2)
	local catOn={ladder=false,pallet=false,furn=false,food=false,ball=false,cube=false,other=false}
	Hub.NewToggle(auraSec,"Ladders",false,function(on) catOn.ladder=on end)
	Hub.NewToggle(auraSec,"Pallets",false,function(on) catOn.pallet=on end)
	Hub.NewToggle(auraSec,"Furniture",false,function(on) catOn.furn=on end)
	Hub.NewToggle(auraSec,"Food",false,function(on) catOn.food=on end)
	Hub.NewToggle(auraSec,"Balls",false,function(on) catOn.ball=on end)
	Hub.NewToggle(auraSec,"Cubes",false,function(on) catOn.cube=on end)
	Hub.NewToggle(auraSec,"Other",false,function(on) catOn.other=on end)
	local shapeIdx=1
	Hub.NewDropdown(auraSec,"Shape",{"Circle","Square","Triangle","Cube"},1,function(i) shapeIdx=i end)
	local auraRadius=20 local auraHeight=15 local auraSpeed=2
	Hub.NewSlider(auraSec,"Radius",5,200,20,function(v) auraRadius=v end)
	Hub.NewSlider(auraSec,"Height",0,100,15,function(v) auraHeight=v end)
	Hub.NewSlider(auraSec,"Spin speed",0,10,2,function(v) auraSpeed=v end)
	local auraActive=false
	local auraToys={}
	local theta=0
	local function rootOf(m)
		if m:IsA("BasePart") then return m end
		return m.PrimaryPart or m:FindFirstChild("SoundPart") or m:FindFirstChild("Main") or m:FindFirstChild("Body") or m:FindFirstChildWhichIsA("BasePart",true)
	end
	local function matchAura(name)
		local nl=name:lower()
		local function has(k) return nl:find(k,1,true)~=nil end
		if has("ladder") then return catOn.ladder end
		if has("pallet") then return catOn.pallet end
		if has("ball") then return catOn.ball end
		if has("cube") then return catOn.cube end
		if has("table") or has("chair") or has("couch") or has("bed") or has("desk") or has("shelf") or has("cabinet") or has("toilet") or has("fridge") or has("oven") or has("television") or has("lamp") or has("lantern") or has("torch") or has("sofa") or has("bench") or has("stool") or has("dresser") or has("counter") or has("sink") or has("shower") or has("microwave") or has("laptop") or has("jukebox") or has("cactus") or has("tree") or has("coffin") or has("futon") or has("recliner") or has("nightstand") then return catOn.furn end
		if has("banana") or has("pizza") or has("burger") or has("donut") or has("soda") or has("meat") or has("egg") or has("bread") or has("cake") or has("coconut") or has("fries") or has("mushroom") or has("hotdog") or has("mug") or has("plate") or has("broccoli") or has("poop") or has("sauce") or has("mayo") then return catOn.food end
		return catOn.other
	end
	local function anyCatOn()
		for _,v in pairs(catOn) do if v then return true end end
		return false
	end
	local function releaseAura(drop)
		auraActive=false
		for _,t in ipairs(auraToys) do
			if t.model and t.model.Parent then
				for _,p in ipairs(t.model:GetDescendants()) do if p:IsA("BasePart") then p.CanCollide=true end end
				if t.model:IsA("BasePart") then t.model.CanCollide=true end
			end
		end
		auraToys={}
		if drop then
			setStatus("🪽 Аура: игрушки отпущены (падают)")
			Notify("Rocer Hub","🪽 Игрушки отпущены — падают",3)
		end
	end
	local function grabAura()
		if not anyCatOn() then
			setStatus("❌ Включи хотя бы один тип вещей")
			Notify("Rocer Hub","❌ Выбери типы вещей для ауры",3)
			return
		end
		releaseAura(false)
		local count=0
		for _,plr in ipairs(Players:GetPlayers()) do
			local f=Workspace:FindFirstChild(plr.Name.."SpawnedInToys")
			if f then
				for _,m in ipairs(f:GetChildren()) do
					if count<60 and (m:IsA("Model") or m:IsA("BasePart")) and not m:FindFirstChild("RocerSpiderPart") and matchAura(m.Name) then
						local r=rootOf(m)
						if r then
							serverSetOwner(r)
							for _,p in ipairs(m:GetDescendants()) do if p:IsA("BasePart") then p.CanCollide=false end end
							if m:IsA("BasePart") then m.CanCollide=false end
							table.insert(auraToys,{root=r,model=m,seed=math.random()*math.pi*2})
							count+=1
						end
					end
				end
			end
		end
		if count==0 then
			setStatus("❌ Не найдено вещей выбранных типов")
			Notify("Rocer Hub","❌ Нечего брать (нет таких вещей)",3)
			return
		end
		auraActive=true theta=0
		setStatus("✨ Аура: взято "..count.." игрушек")
		Notify("Rocer Hub","✨ Toys Aura: взято "..count.." игрушек",4)
	end
	Hub.NewButton(auraSec,"Take all items",grabAura)
	Hub.NewButton(auraSec,"Release",function() releaseAura(true) end)
	Hub.NewLabel(auraSec,"Вещи телепортируются, взлетают и крутятся вокруг тебя")
	local function shapeOffset(i,N,R)
		local t=(i-1)/N
		if shapeIdx==1 then
			local a=t*math.pi*2
			return Vector3.new(math.cos(a)*R,0,math.sin(a)*R)
		elseif shapeIdx==2 then
			local e=t*4 local seg=math.floor(e)%4 local f=e-math.floor(e)
			local s=(f*2-1)*R
			if seg==0 then return Vector3.new(s,0,-R)
			elseif seg==1 then return Vector3.new(R,0,s)
			elseif seg==2 then return Vector3.new(s,0,R)
			else return Vector3.new(-R,0,s) end
		elseif shapeIdx==3 then
			local corners={}
			for k=0,2 do local a=math.rad(90+k*120) table.insert(corners,Vector3.new(math.cos(a)*R,0,math.sin(a)*R)) end
			local e=t*3 local seg=math.floor(e)%3 local f=e-math.floor(e)
			local a=corners[seg+1] local b=corners[(seg+1)%3+1]
			return a:Lerp(b,f)
		else
			local side=math.max(2,math.ceil(N^(1/3)))
			local ix=(i-1)%side
			local iy=math.floor((i-1)/side)%side
			local iz=math.floor((i-1)/(side*side))%side
			local step=(2*R)/math.max(1,side-1)
			return Vector3.new(-R+ix*step,-R+iy*step,-R+iz*step)
		end
	end
	RunService.Heartbeat:Connect(function(dt)
		if not auraActive then return end
		theta+=auraSpeed*dt
		local hrp=getPlayerHRP()
		if not hrp then return end
		local center=hrp.Position
		local N=#auraToys
		local rot=CFrame.Angles(0,theta,0)
		for i=#auraToys,1,-1 do
			local t=auraToys[i]
			if not t.model.Parent or not t.root.Parent then
				table.remove(auraToys,i)
			else
				local off=shapeOffset(i,N,auraRadius)
				local world=rot*off
				local pos=center+Vector3.new(world.X,auraHeight+world.Y,world.Z)
				t.root.CFrame=CFrame.new(pos)*CFrame.Angles(0,theta+t.seed,0)
				t.root.AssemblyLinearVelocity=Vector3.new(0,0,0)
				t.root.AssemblyAngularVelocity=Vector3.new(0,0,0)
			end
		end
		if #auraToys==0 then auraActive=false end
	end)
end

-- ═══════════ GIGACHAT PRANK ═══════════
do
	local gigachatSec = Hub.NewSection(funTab, "GigaChat Prank", "🤖", 1)
	local gcPlayerOpts, gcPlayerMap = playerOptions()
	local gcSelectedIdx = 1
	local gcPlayerDrop = Hub.NewDropdown(gigachatSec, "Select Player", gcPlayerOpts, 1, function(i) gcSelectedIdx = i end)
	Players.PlayerAdded:Connect(function()
		gcPlayerOpts, gcPlayerMap = playerOptions()
		gcPlayerDrop.Refresh(gcPlayerOpts)
	end)
	Players.PlayerRemoving:Connect(function()
		task.defer(function()
			gcPlayerOpts, gcPlayerMap = playerOptions()
			gcPlayerDrop.Refresh(gcPlayerOpts)
		end)
	end)
	local function startGigachatPrank()
		local targetPlayer = gcPlayerMap[gcSelectedIdx]
		if not targetPlayer or targetPlayer == player then
			setStatus("❌ Выберите другого игрока для пранка!")
			Notify("Rocer Hub", "❌ Ошибка: выберите игрока!", 3)
			return
		end
		local prankGui = Instance.new("ScreenGui")
		prankGui.Name = "GigachatPrankOverlay"
		prankGui.ResetOnSpawn = false
		prankGui.DisplayOrder = 100
		prankGui.Parent = targetPlayer:WaitForChild("PlayerGui")
		local imageLabel = Instance.new("ImageLabel")
		imageLabel.Name = "GigachatImage"
		imageLabel.Size = UDim2.new(1, 0, 1, 0)
		imageLabel.Position = UDim2.new(0, 0, 0, 0)
		imageLabel.BackgroundTransparency = 1
		imageLabel.Image = "http://www.roblox.com/asset/?id=12456530261"
		imageLabel.ScaleType = Enum.ScaleType.Stretch
		imageLabel.ZIndex = 100
		imageLabel.Parent = prankGui
		local sound = Instance.new("Sound")
		sound.Name = "GigachatMusic"
		sound.SoundId = "http://www.roblox.com/asset/?id=12456530260"
		sound.Volume = 1
		sound.PlaybackSpeed = 1
		sound.Looped = true
		sound.Parent = prankGui
		sound:Play()
		targetPlayer:SetAttribute("GigachatPrankGui", prankGui)
		setStatus("✅ Пранк запущен для @" .. targetPlayer.Name)
		Notify("Rocer Hub", "🤖 GigaChat Prank активирован для @" .. targetPlayer.Name, 4)
	end
	local function stopGigachatPrank()
		local targetPlayer = gcPlayerMap[gcSelectedIdx]
		if not targetPlayer then
			setStatus("❌ Выберите игрока!")
			return
		end
		local prankGui = targetPlayer:GetAttribute("GigachatPrankGui")
		if prankGui and prankGui.Parent then
			prankGui:Destroy()
			targetPlayer:SetAttribute("GigachatPrankGui", nil)
			setStatus("🛑 Пранк остановлен для @" .. targetPlayer.Name)
			Notify("Rocer Hub", "🛑 GigaChat Prank деактивирован", 3)
		else
			setStatus("ℹ️ У этого игрока нет активного пранка.")
		end
	end
	Hub.NewButton(gigachatSec, "Start Prank", startGigachatPrank)
	Hub.NewButton(gigachatSec, "Stop Prank", stopGigachatPrank)
	Hub.NewLabel(gigachatSec, "Выберите игрока, затем нажмите 'Start Prank'.")
	Hub.NewLabel(gigachatSec, "Нажмите 'Stop Prank', чтобы остановить эффект.")
end

-- ═══════════ GUI: VISUAL ═══════════
do
	local visTab=Hub.NewTab("Visual (only you)","👁")
	local camSec=Hub.NewSection(visTab,"Camera","🎥")
	local camOn=false local camDist=18 local camHeight=3
	Hub.NewSlider(camSec,"Distance",5,60,18,function(v) camDist=v end)
	Hub.NewSlider(camSec,"Height",0,20,3,function(v) camHeight=v end)
	Hub.NewToggle(camSec,"Third Person Camera",false,function(on)
		camOn=on
		if on then camera.CameraType=Enum.CameraType.Scriptable
		else camera.CameraType=Enum.CameraType.Custom end
		setStatus(on and "🎥 Камера от 3 лица ВКЛ" or "🎥 Камера обычная")
		Notify("Rocer Hub",on and "🎥 Камера 3 лица ВКЛ" or "🎥 Камера обычная",3)
	end)
	Hub.NewLabel(camSec,"Камера клиентская — видят только вы; скин виден")
	RunService.RenderStepped:Connect(function()
		if not camOn then return end
		local hrp=getPlayerHRP()
		if not hrp then return end
		local char=player.Character
		if char then
			for _,p in ipairs(char:GetDescendants()) do
				if p:IsA("BasePart") and p.LocalTransparencyModifier~=0 then p.LocalTransparencyModifier=0 end
			end
		end
		local pos=(hrp.CFrame*CFrame.new(0,camHeight,camDist)).Position
		camera.CFrame=CFrame.new(pos,hrp.Position+Vector3.new(0,2,0))
	end)
end

-- ═══════════ GUI: INFO (последняя → снизу) ═══════════
local infoTab=Hub.NewTab("Info","i")
local aboutSec=Hub.NewSection(infoTab,"About","-")
Hub.NewLabel(aboutSec,"Rocer Hub v2.7 | Home / Player / Fun / Visual / Info")
Hub.NewLabel(aboutSec,"Anti-Grab v3: мгновенный перехват GrabParts + Struggle")
Hub.NewLabel(aboutSec,"Effects: преследование + гоминг-ракеты")
Hub.NewLabel(aboutSec,"Паук 4×2 + Шахед + ТРИПОД v4 + Cleaner + Aura")
Hub.NewLabel(aboutSec,"♻️ v2.7: при лимите спавн ВЫКЛЮЧАЕТСЯ навсегда, вещи берутся с карты")
Hub.NewLabel(aboutSec,"♻️ Поиск: папки игроков → глубокий скан всего Workspace + ретраи владельца")
Hub.NewLabel(aboutSec,"Шахед/Трипод: Take Me (Ride) → WASD / джойстик")

quickBtn(0,1/3,"Fun",funTab)
quickBtn(1/3,1/3,"Player",playerTab)
quickBtn(2/3,1/3,"Effects",funTab)

-- ═══════════ ГЛАВНЫЙ ЦИКЛ ═══════════
local loopTimer,statTimer,slowTimer,waveTimer=0,0,0,0
RunService.Heartbeat:Connect(function(dt)
	dt=math.min(dt,0.05)
	fpsSmooth=fpsSmooth+(1/math.max(dt,1e-4)-fpsSmooth)*0.05
	antiGrabFast()
	chaseTick(dt)
	rocketsTick(dt)
	slowTimer+=dt
	if slowTimer>0.35 then slowTimer=0 antiGrabSlow() end
	loopTimer+=dt
	if loopTimer>1 then loopTimer=0 if currentEffect()==1 then refreshLoopTargets() end end
	waveTimer+=dt
	if waveTimer>4 then waveTimer=0 if currentEffect()==2 then refreshLoopTargets() end end
	statTimer+=dt
	if statTimer>0.3 then
		statTimer=0
		local t=math.floor(os.clock()-sessionStart)
		local mm,ss=math.floor(t/60),t%60
		statVals.Session.Time.Text=string.format("%02d:%02d",mm,ss)
		statVals.Session.FPS.Text=tostring(math.floor(fpsSmooth))
		statVals.Session.Players.Text=tostring(#Players:GetPlayers())
		statVals.Session.Spider.Text=spider and ((modelKind=="shahed" and "shahed" or modelKind=="tripod" and "tripod" or "spider")..(riding and "/ride" or "")) or "off"
		statVals.Session["Anti-Grab"].Text=antiGrab and "ON" or "off"
		statVals.Session["Rockets live"].Text=tostring(#rockets)
		statVals.Usage.Spawns.Text=tostring(stats.spawns)
		statVals.Usage.Lifts.Text=tostring(stats.lifts)
		statVals.Usage["Effects applied"].Text=tostring(stats.effects)
		statVals.Usage["Grabs blocked"].Text=tostring(stats.blocked)
		statVals.Usage["Rockets fired"].Text=tostring(stats.rockets)
	end
	if not spider or not body then return end
	local pPosHRP=getPlayerHRP()
	local pPos=pPosHRP and pPosHRP.Position or nil
	phaseT=phaseT+dt
	if pPos and liftPhase>0 then
		if liftPhase==1 then
			local toP=Vector3.new(pPos.X-bodyPos.X,0,pPos.Z-bodyPos.Z)
			if toP.Magnitude>0.5 then
				local ty=math.atan2(toP.X,toP.Z)
				local d=(ty-yaw+math.pi)%TWO_PI-math.pi
				yaw=yaw+d*math.min(1,dt*6)
			end
			if phaseT>0.7 then liftPhase,phaseT=2,0 carried=true boardStart=pPos end
		elseif liftPhase==2 then
			if phaseT>0.9 then liftPhase,phaseT=3,0 boardStart=pPos end
		elseif liftPhase==3 then
			if phaseT>0.7 then liftPhase,phaseT=4,0 liftFrom=pPos end
		elseif liftPhase==4 then
			if phaseT>1.0 then liftPhase,phaseT=5,0 liftFrom=pPos end
		elseif liftPhase==5 then
			if phaseT>0.9 then liftPhase,phaseT=6,0 riding,carried=true,false setStatus("✅ Ты на пауке! Джойстик = ходьба") end
		elseif liftPhase==6 then
			if phaseT>0.4 then liftPhase,phaseT,fetchMode=0,0,false end
		end
	end
	if sdPhase>0 then
		if sdPhase==1 then
			if phaseT>0.6 then
				sdPhase,phaseT=2,0
				sdFrom=pPos or sdFrom
				local front=body.CFrame*CFrame.new(0,0,BODY_W+6)
				local gy=rayGround(front.Position.X,front.Position.Z,bodyYcur+30) or groundUnder
				sdTo=Vector3.new(front.Position.X,gy+3,front.Position.Z)
				sdMid=(sdFrom+sdTo)*0.5+Vector3.new(0,4,0)
			end
		elseif sdPhase==2 then
			if phaseT>1.0 then sdPhase,phaseT=3,0 sdT=0 end
		elseif sdPhase==3 then
			sdT=sdT+dt
			if sdT>0.3 then
				riding,carried=false,false
				setFrozen(false)
				sdPhase=0
				if pendingDelete then deleteSpider() else setStatus("🚪 Ты на земле, можешь ходить") end
			end
		end
	end
	local gHit=Workspace:Raycast(Vector3.new(bodyPos.X,bodyYcur+2,bodyPos.Z),Vector3.new(0,-120,0),rpSpider)
	if gHit then groundUnder=gHit.Position.Y end
	local mv=Vector3.new(0,0,0)
	local hijack=riding or carried
	if liftPhase>0 or sdPhase>0 then mv=Vector3.new(0,0,0)
	elseif hijack then mv=getMoveWorld()
	elseif pPos and (fetchMode or followMode) then
		local toP=Vector3.new(pPos.X-bodyPos.X,0,pPos.Z-bodyPos.Z)
		local dist=toP.Magnitude
		if fetchMode then
			if dist>13 then mv=toP.Unit
			elseif liftPhase==0 and sdPhase==0 then
				if modelKind=="spider" then liftPhase,phaseT=1,0 else fetchMode=false liftMe() end
			end
		else
			if dist>9 then mv=toP.Unit end
		end
	end
	local wantFreeze=riding or carried
	if wantFreeze~=frozen then setFrozen(wantFreeze) end
	updateFrame(dt,mv)
end)

UserInputService.InputBegan:Connect(function(inp,proc)
	if proc then return end
	local k=inp.KeyCode
	if k==Enum.KeyCode.F5 then
		if spider then requestDelete() spiderTog.Set(false)
		else spiderTog.Set(true) safeSpawn() end
	elseif k==Enum.KeyCode.F6 then spawnItems()
	elseif k==Enum.KeyCode.F7 then
		followMode=not followMode followTog.Set(followMode)
		if followMode then fetchMode=false end
		setStatus(followMode and "🎯 Следование ВКЛ" or "🎯 Следование ВЫКЛ")
	elseif k==Enum.KeyCode.F8 then liftMe()
	elseif k==Enum.KeyCode.F9 then dismount()
	elseif k==Enum.KeyCode.F10 then
		if spider then requestDelete() end
		spiderTog.Set(false)
	elseif k==Enum.KeyCode.F11 then
		antiTog.Set(not antiTog.Get()) setAntiGrab(antiTog.Get())
	end
end)

Notify("Rocer Hub","✅ Скрипт загружен! v2.7: при лимите спавн ВЫКЛ, вещи с карты (глубокий поиск). Паук + Шахед + Трипод v4.",5)
print("🔵 Rocer Hub v2.7 loaded | Limit-lock scavenge + Spider + Shahed + Tripod v4 + Anti-Grab v3 + Cleaner + Aura")

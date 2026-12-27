local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local UserInputService = UIS
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer
local playerGui = LocalPlayer:WaitForChild("PlayerGui")

local BRANCO_SATURACAO_MAX = 0.2
local BRANCO_BRILHO_MIN = 0.65

local Config = {
	flickAtivo = false,
	flickDistanciaMinima = 70,
	tipo = "Normal",
	curva = 5,
	fastShot = false,
	alvoAlphaFastShot = 0.95,
	staminaInfinita = true,
	perfectTackle = false,
	boostSlideTackle = 1.00,
	fov = 70,
	autoDodge = false,
	boostDodge = 1.00,
	autoDiveRush = false,
	positionAssistant = false,
	highlightBola = false,
	corBola = "Azul",
	fullbright = 1.0,
	comfortChoice = "Laranja fresco e suave",
	RandomSide = true,
	Side = "Right",
	MaxStreak = 2,
	Corner = 0.89,
	Depth = 0.05,
	Height = 0.28,
	MinHeight = 1.0,
	MaxHeight = 3.2,
	SnapFraction = 0.60,
	FlipLead = 0.04,
	SpinDuration = 0.60,
	SpinRevolutions = 2,
	SpinRandomDir = true,
	SpinReverseEnabled = false,
	SpinReverseInterval = 0.16,
	SpinnerSnapWindow = 0.015,
	TrollLateralDegrees = 58,
	TrollLateralPitchRad = 0.06,
	TrollSwitchInterval = 0.22,
	TrollSnapWindow = 0.015,
	UnexpectedLateralDegrees = 90,
	UnexpectedPitchRad = 0,
	UnexpectedHoldDuration = 0.68,
	UnexpectedSnapLead = 0.06,
	UnexpectedMinChargeToSnap = 0.94,
}

local State = {
	active = false,
	phase = nil,
	fakeSign = nil,
	shotSign = nil,
	goal = nil,
	goalCFrame = nil,
	goalSize = nil,
	target = nil,
	fakeTarget = nil,
	trollSideSign = nil,
	trollLastSwitchAt = 0,
	trollPitch = nil,
	unexpectedSideSign = nil,
	startedAt = nil,
	lastPayload = nil,
	chargeInput = nil,
	lastSide = nil,
	streak = 0,
	spinDir = 1,
	spinBaseYaw = 0,
	spinPitch = 0,
	spinStartedAt = 0,
	spinLastReverseAt = 0,
	tacklePrevAimPos = nil,
	tackleStartedAt = nil,
}

local Modules = {}
local ultimoTimeRival = nil

local function isFinite(n)
	return type(n) == "number" and n == n and math.abs(n) < math.huge
end

local function flat(v)
	return Vector3.new(v.X, 0, v.Z)
end

local function flatUnit(v)
	local f = flat(v)
	if f.Magnitude < 0.0001 then return nil end
	return f.Unit
end

local function safeRequire(inst)
	if not inst or not inst:IsA("ModuleScript") then return nil end
	local ok, mod = pcall(require, inst)
	return ok and type(mod) == "table" and mod or nil
end

local function findByPath(root, path)
	local cur = root
	for part in string.gmatch(path, "[^%.]+") do
		if not cur then return nil end
		cur = cur:FindFirstChild(part)
	end
	return cur
end

local function removerNametags()
	pcall(function()
		local nt = playerGui:FindFirstChild("Nametags")
		if nt then
			nt:Destroy()
		end
	end)
end

removerNametags()
playerGui.ChildAdded:Connect(function(child)
	if child.Name == "Nametags" then
		task.defer(function()
			pcall(function()
				child:Destroy()
			end)
		end)
	end
end)

local function desativarSombra(inst)
	pcall(function()
		if inst:IsA("BasePart") then
			inst.CastShadow = false
		end
	end)
end

task.spawn(function()
	for _, desc in ipairs(Workspace:GetDescendants()) do
		desativarSombra(desc)
	end
end)

Workspace.DescendantAdded:Connect(desativarSombra)

local COMFORT_PRESETS = {
	["Laranja fresco e suave"] = {
		ambient = Color3.fromRGB(245, 196, 156),
		outdoor = Color3.fromRGB(255, 212, 176),
		top = Color3.fromRGB(255, 224, 196),
	},
	["Branco fresco e suave"] = {
		ambient = Color3.fromRGB(228, 232, 238),
		outdoor = Color3.fromRGB(240, 244, 248),
		top = Color3.fromRGB(248, 250, 252),
	},
	["Amarelo fresco e suave"] = {
		ambient = Color3.fromRGB(245, 235, 172),
		outdoor = Color3.fromRGB(252, 244, 194),
		top = Color3.fromRGB(255, 248, 214),
	},
	["Azul ciano fresco e suave"] = {
		ambient = Color3.fromRGB(168, 226, 238),
		outdoor = Color3.fromRGB(190, 238, 248),
		top = Color3.fromRGB(210, 246, 252),
	},
}

local brightnessBase = Lighting.Brightness

local function aplicarIluminacaoVisual()
	pcall(function()
		local mult = math.clamp(tonumber(Config.fullbright) or 1.0, 1.0, 4.0)
		local preset = COMFORT_PRESETS[Config.comfortChoice] or COMFORT_PRESETS["Laranja fresco e suave"]
		Lighting.GlobalShadows = false
		Lighting.Brightness = math.clamp(brightnessBase * mult, 0, 10)
		local fator = (mult - 1.0) / 3.0
		local extra = math.floor(fator * 35)
		local function elevarCor(c)
			return Color3.fromRGB(
				math.clamp(math.floor(c.R * 255) + extra, 0, 255),
				math.clamp(math.floor(c.G * 255) + extra, 0, 255),
				math.clamp(math.floor(c.B * 255) + extra, 0, 255)
			)
		end
		Lighting.Ambient = elevarCor(preset.ambient)
		Lighting.OutdoorAmbient = elevarCor(preset.outdoor)
		Lighting.ColorShift_Top = elevarCor(preset.top)
	end)
end

local function definirFullbright(valor)
	Config.fullbright = math.clamp(tonumber(valor) or 1.0, 1.0, 4.0)
	aplicarIluminacaoVisual()
end

local function definirComfortChoice(escolha)
	Config.comfortChoice = escolha
	aplicarIluminacaoVisual()
end

aplicarIluminacaoVisual()

local NOME_BOLA = "Ball"
local CORES_BOLA = {
	Azul = Color3.fromRGB(90, 185, 255),
	Vermelha = Color3.fromRGB(255, 60, 70),
	Amarelo = Color3.fromRGB(255, 215, 40),
	VerdeClaro = Color3.fromRGB(120, 255, 150),
}

pcall(function()
	RunService:UnbindFromRenderStep("AtualizarHighlightBola")
end)
for _, obj in ipairs(Workspace:GetChildren()) do
	if obj.Name == "HighlightBola" and obj:IsA("Highlight") then
		obj:Destroy()
	end
end

local function estaEmPastaProibida(obj)
	local p = obj.Parent
	while p and p ~= Workspace do
		if p.Name == "Players" or p.Name == "NPCs" or p.Name == "Characters" then
			return true
		end
		p = p.Parent
	end
	return false
end

local function getContainerBola(parte)
	return (parte.Name == NOME_BOLA) and parte
		or parte:FindFirstAncestor(NOME_BOLA)
		or parte
end

local function limparTexturaBola(parte)
	local container = getContainerBola(parte)
	local lista = container:GetDescendants()
	table.insert(lista, container)
	for _, o in ipairs(lista) do
		pcall(function()
			if o:IsA("Decal") or o:IsA("Texture") or o:IsA("SurfaceAppearance") then
				o:Destroy()
			elseif o:IsA("SpecialMesh") then
				o.TextureId = ""
			elseif o:IsA("BasePart") then
				if o:IsA("MeshPart") then o.TextureID = "" end
				o.Material = Enum.Material.SmoothPlastic
				o.CastShadow = false
			end
		end)
	end
end

local function procurarBola()
	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj.Name == NOME_BOLA then
			local parte = obj:IsA("BasePart") and obj
				or (obj:IsA("Model") and (obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart", true)))
			if parte and not estaEmPastaProibida(parte)
				and math.max(parte.Size.X, parte.Size.Y, parte.Size.Z) >= 1.5 then
				return parte
			end
		end
	end
	return nil
end

local function criarHighlightBola()
	local h = Instance.new("Highlight")
	h.Name = "HighlightBola"
	h.FillTransparency = 0.5
	h.OutlineTransparency = 0
	h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	h.Parent = Workspace
	return h
end

local highlightBola = criarHighlightBola()
local bolaCache = nil
local ultimaBuscaBola = 0

local function obterCorAtualBola()
	return CORES_BOLA[Config.corBola] or CORES_BOLA.Azul
end

local function sincronizarHighlightBola(cor)
	if not highlightBola or not highlightBola.Parent then
		highlightBola = criarHighlightBola()
	end
	highlightBola.FillColor = cor
	highlightBola.OutlineColor = cor
	highlightBola.FillTransparency = 0.5
	highlightBola.OutlineTransparency = 0
	highlightBola.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
end

local function getBola()
	if bolaCache and bolaCache:IsDescendantOf(Workspace) and not estaEmPastaProibida(bolaCache) then
		return bolaCache
	end
	bolaCache = nil
	local agora = os.clock()
	if agora - ultimaBuscaBola < 0.1 then
		return nil
	end
	ultimaBuscaBola = agora
	local encontrada = procurarBola()
	if encontrada then
		bolaCache = encontrada
		limparTexturaBola(bolaCache)
	end
	return bolaCache
end

local function atualizarCorHighlightBola(nomeCor)
	Config.corBola = nomeCor
	sincronizarHighlightBola(obterCorAtualBola())
end

RunService:BindToRenderStep("AtualizarHighlightBola", Enum.RenderPriority.Input.Value + 1, function()
	if not Config.highlightBola then
		if highlightBola then
			highlightBola.Adornee = nil
			highlightBola.Enabled = false
		end
		return
	end
	local cor = obterCorAtualBola()
	sincronizarHighlightBola(cor)
	local bola = getBola()
	local container = bola and getContainerBola(bola) or nil
	if container and container:IsDescendantOf(Workspace) then
		highlightBola.Adornee = container
		highlightBola.Enabled = true
	else
		highlightBola.Adornee = nil
		highlightBola.Enabled = false
	end
end)

local FOV = Config.fov
local camera, conexao

local function aplicar()
	if camera and math.abs(camera.FieldOfView - FOV) > 0.01 then
		camera.FieldOfView = FOV
	end
end

local function conectarCamera()
	if conexao then
		conexao:Disconnect()
	end
	camera = workspace.CurrentCamera
	if camera then
		conexao = camera:GetPropertyChangedSignal("FieldOfView"):Connect(aplicar)
		aplicar()
	end
end

local function definirFOV(valor)
	FOV = math.clamp(valor, 70, 120)
	Config.fov = FOV
	aplicar()
end

pcall(function()
	RunService:UnbindFromRenderStep("ForcarFOV")
end)
workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(conectarCamera)
conectarCamera()
RunService:BindToRenderStep("ForcarFOV", Enum.RenderPriority.Last.Value + 1, aplicar)

local slideTackleModulo = nil
local distanciaSlideOriginal = nil
local startupDashOriginal = nil

local function carregarSlideTackleModulo()
	if slideTackleModulo then
		return slideTackleModulo
	end
	local ok, mod = pcall(function()
		local modFolder = ReplicatedStorage:FindFirstChild("Modules")
		local actionsFolder = modFolder and modFolder:FindFirstChild("Actions")
		local slideScript = actionsFolder and actionsFolder:FindFirstChild("SlideTackle")
		return slideScript and require(slideScript) or nil
	end)
	if ok and type(mod) == "table" and type(mod.Constants) == "table" then
		slideTackleModulo = mod
		if distanciaSlideOriginal == nil and type(mod.Constants.Distance) == "number" then
			distanciaSlideOriginal = mod.Constants.Distance
		end
		if startupDashOriginal == nil and type(mod.Constants.StartupDashDistance) == "number" then
			startupDashOriginal = mod.Constants.StartupDashDistance
		end
	end
	return slideTackleModulo
end

local function definirBoostSlideTackle(valor)
	local m = math.clamp(tonumber(valor) or 1.00, 1, 1.5)
	Config.boostSlideTackle = m
	task.spawn(function()
		pcall(function()
			local mod = carregarSlideTackleModulo()
			if mod and mod.Constants then
				if type(distanciaSlideOriginal) == "number" then
					mod.Constants.Distance = distanciaSlideOriginal * m
				end
				if type(startupDashOriginal) == "number" then
					mod.Constants.StartupDashDistance = startupDashOriginal * m
				end
			end
		end)
	end)
end

definirBoostSlideTackle(Config.boostSlideTackle)

local dodgeModulo = nil
local distanciaOriginal = nil
local velocidadeOriginal = nil

local function carregarDodgeModulo()
	if dodgeModulo then
		return dodgeModulo
	end
	local ok, mod = pcall(function()
		local modFolder = ReplicatedStorage:FindFirstChild("Modules")
		local actionsFolder = modFolder and modFolder:FindFirstChild("Actions")
		local dodgeScript = actionsFolder and actionsFolder:FindFirstChild("Dodge")
		return dodgeScript and require(dodgeScript) or nil
	end)
	if ok and type(mod) == "table" and type(mod.Constants) == "table" then
		dodgeModulo = mod
		if distanciaOriginal == nil then
			distanciaOriginal = mod.Constants.LoopDashDistance
		end
		if velocidadeOriginal == nil then
			velocidadeOriginal = mod.Constants.SuccessfulDodgeSpeedMultiplier
		end
	end
	return dodgeModulo
end

local function definirMultiplicadorDodge(valor)
	local m = math.clamp(tonumber(valor) or 1.00, 1, 2)
	Config.boostDodge = m
	local mod = carregarDodgeModulo()
	if mod and type(mod.Constants) == "table" then
		if type(distanciaOriginal) == "number" then
			mod.Constants.LoopDashDistance = distanciaOriginal * m
		end
		if type(velocidadeOriginal) == "number" then
			mod.Constants.SuccessfulDodgeSpeedMultiplier = velocidadeOriginal * m
		end
	end
end

task.spawn(function()
	carregarDodgeModulo()
	definirMultiplicadorDodge(Config.boostDodge)
end)

local function loadModules()
	local candidates = {
		ShootClient = { "Client.Gameplay.Actions.Shoot", "Client.Actions.Shoot", "Gameplay.Actions.Shoot" },
		Aim = { "Client.Gameplay.Actions.Aim", "Client.Actions.Aim", "Gameplay.Actions.Aim" },
		Reticle = { "Client.Interface.Reticle", "Client.Gameplay.Reticle", "Interface.Reticle" },
		Controls = { "Modules.Gameplay.Controls", "Client.Gameplay.Controls", "Gameplay.Controls" },
		KickCore = { "Modules.Actions.KickCore", "Modules.KickCore", "Actions.KickCore" },
		Practice = { "Client.Gameplay.PracticeSession", "Gameplay.PracticeSession" },
		Tutorial = { "Client.Gameplay.TutorialSession", "Gameplay.TutorialSession" },
		Teams = { "Client.Gameplay.ActorTeams", "Gameplay.ActorTeams" },
		Match = { "Modules.Gameplay.MatchSettings", "Gameplay.MatchSettings" },
		Renderer = { "Client.Gameplay.Ball.Renderer", "Client.Gameplay.Ball.Renderer" },
		SlideTackle = { "Modules.Actions.SlideTackle", "Client.Gameplay.Actions.SlideTackle", "Actions.SlideTackle" },
		CharacterControllers = { "Modules.Gameplay.CharacterControllers", "Client.Gameplay.CharacterControllers", "Gameplay.CharacterControllers" },
		DodgeClient = { "Client.Gameplay.Actions.Dodge", "Client.Gameplay.Actions.Dodge", "Gameplay.Actions.Dodge" },
		Actors = { "Modules.Characters.Actors", "Characters.Actors" },
		Ragdoll = { "Modules.Characters.Ragdoll", "Characters.Ragdoll" },
		Hitboxes = { "Modules.Gameplay.HitboxSettings", "Gameplay.HitboxSettings" },
	}
	for key, paths in pairs(candidates) do
		for _, path in ipairs(paths) do
			local mod = safeRequire(findByPath(ReplicatedStorage, path))
			if mod then
				Modules[key] = mod
				break
			end
		end
	end
end

local DodgeTune = {
	Scan = 0.008,
	FireGap = 0.35,
	QualifyPadding = 5,
	ContactPadding = 1.2,
	CloseNow = 2,
	ScanRange = 44,
	InterceptSteps = 12,
	FireLead = 0.10,
	FireGrace = 0.06,
	RearAim = 0.55,
	RearBehind = 0.20,
	KickRange = 24,
	KickAim = 0.45,
	KickFlight = 0.40,
	KickRecordLife = 1.4,
	CooldownFloor = 0.02,
	CandidateRefresh = 0.03,
}

local DodgeSlide = {
	delay = 0, active = 0, total = 0,
	travel = 0, dashDistance = 0, dashSeconds = 0,
	reachMax = 0, ready = false,
}
local DodgeBoxHalf = 0
local DodgeCandidateCache = { at = 0, list = {} }
local DodgeSlides = setmetatable({}, { __mode = "k" })
local DodgeKicks = setmetatable({}, { __mode = "k" })
local DodgeData = { startedAt = 0, durations = {} }
local DodgeState = { nextScan = 0, lastFire = 0, firedRoot = nil, firedKind = nil }
local DodgeTick = nil

local function initAutoDodgeSlide()
	local tackle = Modules.SlideTackle
	if type(tackle) ~= "table" then return false end
	if type(tackle.GetSlidingUntil) ~= "function" or type(tackle.GetTravel) ~= "function" then return false end
	local constants = tackle.Constants
	if type(constants) ~= "table" then return false end
	local delay = constants.HitboxDelaySeconds
	local active = constants.HitboxSeconds
	local total = constants.TotalMotionSeconds
	local travel = constants.Distance
	local dashDistance = constants.StartupDashDistance
	local dashSeconds = constants.StartupDashSeconds
	if not (isFinite(delay) and isFinite(active) and isFinite(total)
		and isFinite(travel) and isFinite(dashDistance) and isFinite(dashSeconds)) then
		return false
	end
	if dashSeconds <= 0 or total <= dashSeconds or dashDistance <= 0 then return false end
	local box = Modules.Hitboxes and Modules.Hitboxes.SlideTackle
	if type(box) ~= "table" or typeof(box.Size) ~= "Vector3" then return false end
	DodgeSlide.delay = delay
	DodgeSlide.active = active
	DodgeSlide.total = total
	DodgeSlide.travel = travel
	DodgeSlide.dashDistance = dashDistance
	DodgeSlide.dashSeconds = dashSeconds
	local reachMax = constants.TargetReachMaximumStuds
	if isFinite(reachMax) and reachMax > 0 then
		DodgeSlide.reachMax = reachMax
	end
	DodgeBoxHalf = math.max(box.Size.X, box.Size.Z) * 0.5
	DodgeSlide.ready = true
	return true
end

local function isAutoDodgeKeeper(character)
	local match = Modules.Match
	if not (match and type(match.IsGoalkeeperCharacter) == "function") then return false end
	local ok, value = pcall(match.IsGoalkeeperCharacter, character)
	return ok and value == true
end

local function isAutoDodgeRagdolled()
	local ragdoll = Modules.Ragdoll
	if not (ragdoll and type(ragdoll.IsLocallyRagdolled) == "function") then return false end
	local ok, value = pcall(ragdoll.IsLocallyRagdolled, LocalPlayer)
	return ok and value == true
end

local function isAutoDodgeActive()
	local dodge = Modules.DodgeClient
	if not (dodge and type(dodge.IsDribbling) == "function") then return false end
	local ok, value = pcall(dodge.IsDribbling)
	return ok and value == true
end

local function isAutoDodgeSameTeam(actor)
	local teams = Modules.Teams
	if not (teams and type(teams.GetActorTeamName) == "function") then return false end
	local okMine, mine = pcall(teams.GetActorTeamName, LocalPlayer)
	local okTheirs, theirs = pcall(teams.GetActorTeamName, actor)
	return okMine and okTheirs and mine ~= nil and theirs == mine
end

local function resolveAutoDodgeCharacter(userId)
	local actors = Modules.Actors
	if actors and type(actors.GetByUserId) == "function" then
		local ok, actor = pcall(actors.GetByUserId, userId)
		if ok and actor then
			if type(actors.GetCharacter) == "function" then
				local okChar, character = pcall(actors.GetCharacter, actor)
				if okChar and character then return character end
			end
			local okField, character = pcall(function() return actor.Character end)
			if okField and character then return character end
		end
	end
	for _, player in ipairs(Players:GetPlayers()) do
		if player.UserId == userId then return player.Character end
	end
	return nil
end

local function getAutoDodgeCandidates()
	local now = os.clock()
	if now - DodgeCandidateCache.at < DodgeTune.CandidateRefresh then
		return DodgeCandidateCache.list
	end
	DodgeCandidateCache.at = now
	local list, seen = {}, {}
	local mine = LocalPlayer.Character
	local function add(character, actor)
		if not character or seen[character] or character == mine then return end
		if not character:IsA("Model") then return end
		local root = character:FindFirstChild("HumanoidRootPart")
		if not root then return end
		local hum = character:FindFirstChildOfClass("Humanoid")
		if hum and hum.Health > 0 then
			seen[character] = true
			list[#list + 1] = { root = root, character = character, actor = actor or character }
		end
	end
	for _, player in ipairs(Players:GetPlayers()) do
		if player ~= LocalPlayer then add(player.Character, player) end
	end
	local folder = Workspace:FindFirstChild("Characters")
	if folder then
		for _, child in ipairs(folder:GetChildren()) do add(child, child) end
		local npcs = folder:FindFirstChild("NPCs")
		if npcs then
			for _, child in ipairs(npcs:GetChildren()) do add(child, child) end
		end
	end
	DodgeCandidateCache.list = list
	return list
end

local function getAutoDodgeSlideAge(character, now)
	local ok, untilTime = pcall(Modules.SlideTackle.GetSlidingUntil, character)
	if not (ok and isFinite(untilTime)) then return nil end
	return now - (untilTime - DodgeSlide.total)
end

local function getAutoDodgeTravelAt(age)
	if age <= 0 then return 0 end
	local ok, value = pcall(Modules.SlideTackle.GetTravel, age)
	if ok and isFinite(value) then return value end
	local dashSpeed = DodgeSlide.dashDistance / DodgeSlide.dashSeconds
	if age <= DodgeSlide.dashSeconds then return dashSpeed * age end
	local rest = math.max(0, DodgeSlide.travel - DodgeSlide.dashDistance)
	local restTime = DodgeSlide.total - DodgeSlide.dashSeconds
	return DodgeSlide.dashDistance + rest * math.clamp((age - DodgeSlide.dashSeconds) / restTime, 0, 1)
end

local function getAutoDodgeSpan()
	local list = DodgeData.durations
	if #list == 0 then return 0 end
	local shortest = math.huge
	for _, value in ipairs(list) do
		if value < shortest then shortest = value end
	end
	return shortest
end

local function connectAutoDodgeWatch()
	local remotes = ReplicatedStorage:FindFirstChild("Remotes")
	local ball = remotes and remotes:FindFirstChild("Ball")
	if not ball then return end
	for _, child in ipairs(ball:GetChildren()) do
		if child.Name ~= "State" and (child:IsA("RemoteEvent") or child:IsA("UnreliableRemoteEvent")) then
			pcall(function()
				child.OnClientEvent:Connect(function(kind, userId, ...)
					if type(kind) ~= "string" then return end
					if not isFinite(userId) or userId == LocalPlayer.UserId then return end
					if kind ~= "TackleStarted" and kind ~= "KickChargeStarted"
						and kind ~= "KickChargeUpdated" and kind ~= "KickReleased"
						and kind ~= "KickChargeCanceled" then
						return
					end
					local character = resolveAutoDodgeCharacter(userId)
					if not character then return end
					local now = Workspace:GetServerTimeNow()
					if kind == "TackleStarted" then
						local started, direction
						for i = 1, select("#", ...) do
							local v = select(i, ...)
							if not started and type(v) == "number" and math.abs(v - now) < 3 then
								started = v
							elseif not direction and typeof(v) == "Vector3" and math.abs(v.Magnitude - 1) < 0.05 then
								local f = flat(v)
								if f.Magnitude > 0.01 then direction = f.Unit end
							end
						end
						DodgeSlides[character] = { started = started or now, seen = now, direction = direction }          
					elseif kind == "KickChargeCanceled" then
						DodgeKicks[character] = nil
					elseif kind == "KickReleased" then
						local record = DodgeKicks[character] or {}
						record.releasedAt = now
						record.seen = now
						DodgeKicks[character] = record
					else
						local shot, other = false, false
						for i = 1, select("#", ...) do
							local v = select(i, ...)
							if type(v) == "string" then
								if v == "Shot" then
									shot = true
								elseif string.find(v, "Pass") or string.find(v, "Lob") or v == "Clear" then
									other = true
								end
							end
						end
						if other and not shot then
							DodgeKicks[character] = nil
							return
						end
						local record = DodgeKicks[character] or {}
						record.seen = now
						record.releasedAt = nil
						DodgeKicks[character] = record
					end
					if DodgeTick then pcall(DodgeTick, true) end
				end)
			end)
		end
	end
end

local function connectAutoDodgeSignal()
	if not (Modules.DodgeClient and Modules.DodgeClient.DribblingChanged and Modules.DodgeClient.DribblingChanged.Event) then return end
	pcall(function()
		Modules.DodgeClient.DribblingChanged.Event:Connect(function(active)
			if active == true then
				DodgeData.startedAt = os.clock()
			elseif DodgeData.startedAt > 0 then
				local span = os.clock() - DodgeData.startedAt
				if span > 0.05 and span < 2 then
					table.insert(DodgeData.durations, span)
					if #DodgeData.durations > 8 then table.remove(DodgeData.durations, 1) end
				end
				DodgeData.startedAt = 0
			end
		end)
	end)
end

local function getAutoDodgeKickThreat(hrp, entry, now)
	if not Modules.KickCore then return nil end
	local record = DodgeKicks[entry.character]
	if not record or now - record.seen > DodgeTune.KickRecordLife then return nil end
	local root = entry.root
	local offset = flat(hrp.Position - root.Position)
	local distance = offset.Magnitude
	if distance > DodgeTune.KickRange or distance < 0.05 then return nil end
	local direction = record.direction
	if not direction then
		local look = flat(root.CFrame.LookVector)
		if look.Magnitude > 0.01 then direction = look.Unit end
	end
	if not direction then return nil end
	if direction:Dot(offset.Unit) < DodgeTune.KickAim then return nil end
	if record.releasedAt then
		if now - record.releasedAt > DodgeTune.KickFlight then return nil end
		return { root = root, kind = "KICK", fireAt = 0, score = 0 }
	end
	return { root = root, kind = "KICK", fireAt = 0, score = 0.02 }
end

local function getAutoDodgeSlideThreat(hrp, entry, now, lead)
	local root, character = entry.root, entry.character
	local qualify = DodgeBoxHalf + DodgeTune.QualifyPadding
	local contact = DodgeBoxHalf + DodgeTune.ContactPadding
	local windowStart = DodgeSlide.delay
	local windowEnd = DodgeSlide.delay + DodgeSlide.active
	local offset = flat(hrp.Position - root.Position)
	local distance = offset.Magnitude
	if distance > DodgeTune.ScanRange or distance < 0.05 then return nil end
	local age = getAutoDodgeSlideAge(character, now)
	local direction
	local record = DodgeSlides[character]
	if record and now - record.seen < 2.5 then
		local packetAge = now - record.started
		if not age or packetAge < age then age = packetAge end
		direction = record.direction
	end
	if not age or age < -0.06 or age > windowEnd + DodgeTune.FireGrace then return nil end
	if not direction then
		local look = flat(root.CFrame.LookVector)
		if look.Magnitude > 0.01 then direction = look.Unit end
	end
	if not direction then return nil end
	local myVelocity = flat(hrp.AssemblyLinearVelocity)
	local travelNow = getAutoDodgeTravelAt(age)
	local from = math.max(age, windowStart)
	local contactAt, closestAt, closest = nil, nil, distance
	for index = 0, DodgeTune.InterceptSteps do
		local moment = from + (windowEnd - from) * (index / DodgeTune.InterceptSteps)
		if moment >= age then
			local advance = math.max(0, getAutoDodgeTravelAt(moment) - travelNow)
			local theirPoint = flat(root.Position + direction * advance)
			local myPoint = flat(hrp.Position + myVelocity * (moment - age))
			local gap = (myPoint - theirPoint).Magnitude
			if gap < closest then
				closest, closestAt = gap, moment
			end
			if contactAt == nil and gap <= contact then
				contactAt = moment
			end
		end
	end
	local alreadyOnTop = distance <= contact + DodgeTune.CloseNow
	if distance <= contact then
		contactAt = math.max(age, windowStart)
		if closestAt == nil then closestAt = contactAt end
	end
	local target = contactAt
	if target == nil and closestAt ~= nil and closest <= qualify then
		target = closestAt
	end
	local rear = false
	if target == nil and DodgeSlide.reachMax > 0 and distance <= DodgeSlide.reachMax then
		local heading = myVelocity
		if heading.Magnitude < 2 then heading = flat(hrp.CFrame.LookVector) end
		if heading.Magnitude > 0.01 then
			local trailing = offset.Unit:Dot(heading.Unit)
			local aim = direction:Dot(offset.Unit)
			if trailing >= DodgeTune.RearBehind and aim >= DodgeTune.RearAim then
				target = math.max(age, windowStart)
				rear = true
			end
		end
	end
	if target == nil then return nil end
	if age > target + DodgeTune.FireGrace and not alreadyOnTop and not rear then return nil end
	local fireAt = math.max(0, target - lead)
	if alreadyOnTop or rear then fireAt = 0 end
	return { root = root, kind = "SLIDE", fireAt = fireAt, score = target }
end

local function findAutoDodgeThreat(hrp, now)
	local span = getAutoDodgeSpan()
	local lead = DodgeTune.FireLead
	if span > 0 then lead = math.min(lead, span * 0.25) end
	local best = nil
	for _, entry in ipairs(getAutoDodgeCandidates()) do
		if not isAutoDodgeSameTeam(entry.actor) then
			local kick = getAutoDodgeKickThreat(hrp, entry, now)
			if kick and (not best or kick.score < best.score) then best = kick end
			local slide = getAutoDodgeSlideThreat(hrp, entry, now, lead)
			if slide and (not best or slide.score < best.score) then best = slide end
		end
	end
	return best
end

local function camisaDe(boneco)
	return boneco and boneco:FindFirstChild("TeamJersey", true)
end

local function corDe(camisa)
	if not camisa then return nil end
	if camisa:IsA("Color3Value") then return camisa.Value end
	if camisa:IsA("Shirt") then return camisa.Color3 end
	if camisa:IsA("BasePart") then return camisa.Color end
	local parte = camisa:FindFirstChildWhichIsA("BasePart", true)
	return parte and parte.Color
end

local function ehBranca(cor)
	local _, s, v = cor:ToHSV()
	return s <= BRANCO_SATURACAO_MAX and v >= BRANCO_BRILHO_MIN
end

local function meuBoneco()
	local chars = Workspace:FindFirstChild("Characters")
	local pasta = chars and chars:FindFirstChild("Players")
	return pasta and pasta:FindFirstChild(LocalPlayer.Name) or LocalPlayer.Character
end

local function dadosGolDe(time)
	local mapa = Workspace:FindFirstChild("Map")
	local data = mapa and mapa:FindFirstChild("Data")
	local pasta = data and data:FindFirstChild(time)
	local gol = pasta and pasta:FindFirstChild("Goal")
	if gol and gol:IsA("BasePart") then return gol, gol.CFrame, gol.Size end
	if gol and gol:IsA("Model") then
		local cf, sz = gol:GetBoundingBox()
		return gol.PrimaryPart or gol:FindFirstChildWhichIsA("BasePart", true), cf, sz
	end
	return nil, nil, nil
end

local function detectarMeuTime()
	local teams = Modules.Teams
	if teams and type(teams.GetActorTeamName) == "function" then
		local ok, nome = pcall(teams.GetActorTeamName, LocalPlayer)
		if ok and (nome == "Team1" or nome == "Team2") then
			ultimoTimeRival = nome
			return nome
		end
	end
	local boneco = meuBoneco()
	local cor = corDe(camisaDe(boneco))
	if cor and not ehBranca(cor) then
		local h, s = cor:ToHSV()
		if s >= 0.35 then
			if h > 0.52 and h < 0.72 then ultimoTimeRival = "Team1" end
			if h < 0.05 or h > 0.93 then ultimoTimeRival = "Team2" end
		end
	end
	if not ultimoTimeRival and boneco then
		local pos = boneco:GetPivot().Position
		local _, c1 = dadosGolDe("Team1")
		local _, c2 = dadosGolDe("Team2")
		if c1 and c2 then
			ultimoTimeRival = (pos - c1.Position).Magnitude < (pos - c2.Position).Magnitude and "Team1" or "Team2"
		end
	end
	return ultimoTimeRival
end

local function detectarGolRival()
	local meu = detectarMeuTime()
	local rival = meu == "Team1" and "Team2" or meu == "Team2" and "Team1" or nil
	if not rival then
		return nil, nil, nil
	end
	return dadosGolDe(rival)
end

local function eMeuAlvo(alvo)
	local char = LocalPlayer.Character
	if not alvo then
		return false
	end
	if alvo == LocalPlayer or alvo == char then
		return true
	end
	if char and alvo == char:GetAttribute("Actor") then
		return true
	end
	return false
end

local function installStaminaSuave()
	task.spawn(function()
		local ok, Sprint = pcall(function()
			local modulesFolder = ReplicatedStorage:FindFirstChild("Modules")
			local actionsFolder = modulesFolder and modulesFolder:FindFirstChild("Actions")
			local sprintMod = actionsFolder and actionsFolder:FindFirstChild("Sprint")
			return sprintMod and require(sprintMod)
		end)
		if ok and type(Sprint) == "table" then
			if type(Sprint.HasUnlimitedStamina) == "function" then
				local origHasUnlimited = Sprint.HasUnlimitedStamina
				Sprint.HasUnlimitedStamina = function(actorOrPlayer, ...)
					if Config.staminaInfinita and eMeuAlvo(actorOrPlayer) then
						return true
					end
					return origHasUnlimited(actorOrPlayer, ...)
				end
			end
			if type(Sprint.GetDrainAmount) == "function" then
				local origDrain = Sprint.GetDrainAmount
				Sprint.GetDrainAmount = function(...)
					if Config.staminaInfinita then
						return 0.05
					end
					return origDrain(...)
				end
			end
			if type(Sprint.GetSpendAmount) == "function" then
				local origSpend = Sprint.GetSpendAmount
				Sprint.GetSpendAmount = function(...)
					if Config.staminaInfinita then
						return 0.05
					end
					return origSpend(...)
				end
			end
		end
	end)
	task.spawn(function()
		while true do
			task.wait(1.2)
			if Config.staminaInfinita then
				pcall(function()
					local char = LocalPlayer.Character
					if not char then
						return
					end
					for _, attr in ipairs({ "Stamina", "Energy", "Fatigue", "RunPower" }) do
						local valor = char:GetAttribute(attr)
						if type(valor) == "number" and valor < 70 then
							char:SetAttribute(attr, 100)
						end
					end
					local staminaPlayer = LocalPlayer:GetAttribute("Stamina")
					if type(staminaPlayer) == "number" and staminaPlayer < 70 then
						LocalPlayer:SetAttribute("Stamina", 100)
					end
				end)
			end
		end
	end)
end

local function ComputeTackleVector(rootPart, aimPos, rivalPositions, fallbackDir, opts)
	opts = opts or {}
	local defaultFallback = fallbackDir or Vector3.new(0, 0, -1)
	local flatFallback = Vector3.new(defaultFallback.X, 0, defaultFallback.Z)
	if flatFallback.Magnitude <= 1e-4 then
		flatFallback = Vector3.new(0, 0, -1)
	else
		flatFallback = flatFallback.Unit
	end
	if not rootPart then
		return flatFallback, Vector3.zero
	end
	local origin = rootPart.Position
	local baseDir = flatFallback
	local effectiveAimPos = aimPos
	if typeof(aimPos) == "Vector3" and typeof(opts.TargetVelocity) == "Vector3" then
		local flatVel = Vector3.new(opts.TargetVelocity.X, 0, opts.TargetVelocity.Z)
		local dist = Vector3.new(aimPos.X - origin.X, 0, aimPos.Z - origin.Z).Magnitude
		local speed = tonumber(opts.Speed) or 55
		local eta = math.clamp(dist / math.max(speed, 1), 0, 0.35)
		local suddenJump = 0
		if typeof(opts.PrevAimPos) == "Vector3" then
			local jumpDist = Vector3.new(aimPos.X - opts.PrevAimPos.X, 0, aimPos.Z - opts.PrevAimPos.Z).Magnitude
			if jumpDist > 1.5 then
				suddenJump = math.clamp(jumpDist * 0.03, 0, 0.08)
			end
		end
		effectiveAimPos = aimPos + flatVel * (eta + suddenJump)
	end
	if typeof(effectiveAimPos) == "Vector3" and opts.SlideTackle and type(opts.SlideTackle.GetAssistApproachDirection) == "function" then
		local elapsed = tonumber(opts.Elapsed) or 0
		local ok, assistedDir = pcall(
			opts.SlideTackle.GetAssistApproachDirection,
			rootPart.CFrame,
			effectiveAimPos,
			elapsed,
			flatFallback
		)
		if ok and typeof(assistedDir) == "Vector3" then
			local flatAssisted = Vector3.new(assistedDir.X, 0, assistedDir.Z)
			if flatAssisted.Magnitude > 1e-4 then
				flatAssisted = flatAssisted.Unit
				local assistWeight = math.clamp(tonumber(opts.AssistWeight) or 0.8, 0, 1)
				if typeof(opts.PrevAimPos) == "Vector3" and typeof(aimPos) == "Vector3" then
					local jumpDist = Vector3.new(aimPos.X - opts.PrevAimPos.X, 0, aimPos.Z - opts.PrevAimPos.Z).Magnitude
					if jumpDist > 1.5 then
						assistWeight = math.clamp(assistWeight + 0.15, 0, 1)
					end
				end
				local blended = flatFallback:Lerp(flatAssisted, assistWeight)
				if blended.Magnitude > 1e-4 then
					baseDir = blended.Unit
				else
					baseDir = flatAssisted
				end
			end
		end
	elseif typeof(effectiveAimPos) == "Vector3" then
		local flatDelta = Vector3.new(effectiveAimPos.X - origin.X, 0, effectiveAimPos.Z - origin.Z)
		if flatDelta.Magnitude > 1e-4 then
			baseDir = flatDelta.Unit
		end
	end
	local dir = baseDir
	if type(rivalPositions) == "table" then
		local right = Vector3.new(-dir.Z, 0, dir.X)
		for _, rPos in ipairs(rivalPositions) do
			if typeof(rPos) == "Vector3" then
				local toRival = Vector3.new(rPos.X - origin.X, 0, rPos.Z - origin.Z)
				local along = toRival:Dot(dir)
				if along > 0.5 and along < 6 then
					local lateral = toRival:Dot(right)
					if math.abs(lateral) < 2.2 then
						local pushSign = lateral >= 0 and -1 or 1
						local adjusted = dir + right * (pushSign * 0.25)
						if adjusted.Magnitude > 1e-4 then
							dir = adjusted.Unit
						end
					end
				end
			end
		end
	end
	local speed = tonumber(opts.Speed) or 55
	local velocityVec = dir * speed
	if opts.ApplyMove and opts.CharacterControllers and type(opts.CharacterControllers.SetMoveCommand) == "function" and rootPart.Parent then
		local moveScale = math.clamp(tonumber(opts.MoveScale) or 1, 0, 1)
		pcall(opts.CharacterControllers.SetMoveCommand, rootPart.Parent, dir * moveScale)
	end
	return dir, velocityVec
end

local function getTackleTarget(rootPart)
	local bestPos, bestVel = nil, nil
	local bestDist = math.huge
	local rivals = {}
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Character then
			local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
			if hrp then
				table.insert(rivals, hrp.Position)
				local hasBall = plr.Character:GetAttribute("HasBall") == true or plr:GetAttribute("HasBall") == true
				local dist = (hrp.Position - rootPart.Position).Magnitude
				if hasBall and dist < bestDist then
					bestDist = dist
					bestPos = hrp.Position
					bestVel = hrp.AssemblyLinearVelocity
				end
			end
		end
	end
	if not bestPos and Modules.Renderer and type(Modules.Renderer.GetBall) == "function" then
		local ok, ball = pcall(Modules.Renderer.GetBall)
		if ok and typeof(ball) == "BasePart" then
			bestPos = ball.Position
			bestVel = ball.AssemblyLinearVelocity
		end
	end
	return bestPos, bestVel, rivals
end

local function runPerfectTackleStep()
	if not Config.perfectTackle then
		State.tacklePrevAimPos = nil
		State.tackleStartedAt = nil
		return
	end
	local char = LocalPlayer.Character
	local rootPart = char and char:FindFirstChild("HumanoidRootPart")
	if not rootPart then
		return
	end
	local isTackling = char:GetAttribute("Sliding") == true
		or char:GetAttribute("Tackling") == true
		or char:GetAttribute("SlideTackling") == true
		or (Modules.SlideTackle and type(Modules.SlideTackle.IsActive) == "function" and select(2, pcall(Modules.SlideTackle.IsActive)) == true)
	if not isTackling then
		State.tackleStartedAt = nil
		return
	end
	local now = os.clock()
	if not State.tackleStartedAt then
		State.tackleStartedAt = now
	end
	local aimPos, targetVel, rivals = getTackleTarget(rootPart)
	local cam = Workspace.CurrentCamera
	local fallbackDir = cam and cam.CFrame.LookVector or rootPart.CFrame.LookVector
	local dir = ComputeTackleVector(rootPart, aimPos, rivals, fallbackDir, {
		TargetVelocity = targetVel,
		PrevAimPos = State.tacklePrevAimPos,
		Elapsed = now - State.tackleStartedAt,
		SlideTackle = Modules.SlideTackle,
		CharacterControllers = Modules.CharacterControllers,
		ApplyMove = true,
	})
	State.tacklePrevAimPos = aimPos
	if typeof(dir) == "Vector3" and dir.Magnitude > 1e-4 then
		rootPart.CFrame = CFrame.lookAt(rootPart.Position, rootPart.Position + dir)
	end
end

local function getPracticeGoal()
	local practice = Modules.Practice
	if practice and type(practice.IsActive) == "function" then
		local okActive, active = pcall(practice.IsActive)
		if okActive and active == true and type(practice.GetGoalParts) == "function" then
			local okGoals, goals = pcall(practice.GetGoalParts)
			if okGoals and type(goals) == "table" and #goals > 0 then
				local defended = nil
				if type(practice.GetDefendedGoalPart) == "function" then
					local okDef, defPart = pcall(practice.GetDefendedGoalPart)
					if okDef and typeof(defPart) == "Instance" then defended = defPart end
				end
				local char = LocalPlayer.Character
				local root = char and char:FindFirstChild("HumanoidRootPart")
				local cam = Workspace.CurrentCamera
				local origin = root and root.Position or (cam and cam.CFrame.Position)
				local look = cam and flatUnit(cam.CFrame.LookVector) or nil
				local best, bestScore = nil, -math.huge
				for _, goal in ipairs(goals) do
					if typeof(goal) == "Instance" and goal:IsA("BasePart") and goal ~= defended then
						local delta = flat(goal.Position - (origin or goal.Position))
						local dist = delta.Magnitude
						local facing = (look and dist > 0.001) and delta.Unit:Dot(look) or 0
						local score = facing - dist / 32
						if score > bestScore then
							best, bestScore = goal, score
						end
					end
				end
				if best then return best end
			end
		end
	end
	return nil
end

local function getAttackGoal()
	local rivalGoal, cf, sz = detectarGolRival()
	if cf then
		State.goalCFrame = cf
		State.goalSize = sz
		if rivalGoal then
			State.goal = rivalGoal
			return rivalGoal
		end
	end
	if Modules.Tutorial and type(Modules.Tutorial.GetGoalPart) == "function" then
		local ok, part = pcall(Modules.Tutorial.GetGoalPart)
		if ok and typeof(part) == "Instance" and part:IsA("BasePart") then return part end
	end
	return getPracticeGoal()
end

local function getGoalPosition()
	if State.goal and State.goal.Parent and State.goal:IsA("BasePart") then
		return State.goal.Position
	end
	if typeof(State.goalCFrame) == "CFrame" then
		return State.goalCFrame.Position
	end
	local goal = getAttackGoal()
	if goal and goal:IsA("BasePart") then
		return goal.Position
	end
	if typeof(State.goalCFrame) == "CFrame" then
		return State.goalCFrame.Position
	end
	return nil
end

local function getBallOrigin()
	if Modules.Renderer and type(Modules.Renderer.GetBall) == "function" then
		local ok, ball = pcall(Modules.Renderer.GetBall)
		if ok and typeof(ball) == "BasePart" then return ball.Position end
	end
	local char = LocalPlayer.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	return root and root.Position or nil
end

local function getBestOrigin(payload)
	if type(payload) == "table" and typeof(payload.Origin) == "Vector3" then
		return payload.Origin
	end
	local char = LocalPlayer.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	if root then return root.Position end
	local ballPos = getBallOrigin()
	if ballPos then return ballPos end
	local cam = Workspace.CurrentCamera
	return cam and cam.CFrame.Position or nil
end

local function estaNaDistanciaDoFlick(payload)
	local goalPos = getGoalPosition()
	if not (typeof(goalPos) == "Vector3") then
		return false
	end
	local char = LocalPlayer.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	local origin = (root and root.Position) or getBestOrigin(payload)
	if not (typeof(origin) == "Vector3") then
		return false
	end
	local distHorizontal = flat(goalPos - origin).Magnitude
	return distHorizontal >= (Config.flickDistanciaMinima or 70)
end

local function isCharging()
	local client = Modules.ShootClient
	if not (client and type(client.IsCharging) == "function") then return false end
	local ok, charging = pcall(client.IsCharging)
	if not (ok and charging == true) then return false end
	if type(client.IsForcedClearCharging) == "function" then
		local okClear, clearing = pcall(client.IsForcedClearCharging)
		if okClear and clearing == true then return false end
	end
	return true
end

local function isFlickContextActive()
	if not Config.flickAtivo then return false end
	local char = LocalPlayer.Character
	if char and (char:GetAttribute("ActiveGoalkeeper") == true or char:GetAttribute("Ragdolled") == true) then
		return false
	end
	if not isCharging() then
		return false
	end
	return estaNaDistanciaDoFlick(State.lastPayload)
end

local function getCurveFactor()
	return math.clamp((Config.curva or 5) / 5, 0.2, 2.0)
end

local function goalCornerPoint(goal, sideSign)
	local center, gCFrame, gSize
	if goal and goal:IsA("BasePart") then
		center = goal.Position
		gCFrame = goal.CFrame
		gSize = goal.Size
	elseif typeof(State.goalCFrame) == "CFrame" and typeof(State.goalSize) == "Vector3" then
		center = State.goalCFrame.Position
		gCFrame = State.goalCFrame
		gSize = State.goalSize
	else
		return nil
	end
	local origin = getBallOrigin() or center
	local toGoal = flatUnit(center - origin) or flatUnit(gCFrame.LookVector) or Vector3.new(0, 0, 1)
	local rightAxis = toGoal:Cross(Vector3.new(0, 1, 0))
	rightAxis = rightAxis.Magnitude < 0.001 and Vector3.new(1, 0, 0) or rightAxis.Unit
	local widthAxis = flatUnit(gCFrame.RightVector) or Vector3.new(1, 0, 0)
	local lateralSign = widthAxis:Dot(rightAxis) >= 0 and 1 or -1
	local halfWidth = math.max(gSize.X, 1) * 0.5
	local cornerRatio = math.clamp(Config.Corner * math.clamp(getCurveFactor(), 0.5, 1.15), 0.15, 0.98)
	local lateral = widthAxis * (sideSign * lateralSign * halfWidth * cornerRatio)
	local depthDir = flatUnit(gCFrame.LookVector) or toGoal
	if depthDir:Dot(toGoal) < 0 then depthDir = -depthDir end
	local depth = depthDir * (math.max(gSize.Z, 1) * Config.Depth)
	local height = math.clamp(gSize.Y * Config.Height, Config.MinHeight, Config.MaxHeight)
	return center + lateral + depth + Vector3.new(0, height, 0)
end

local function pickSide()
	if not Config.RandomSide then
		return Config.Side == "Left" and "Left" or "Right"
	end
	local side = math.random(0, 1) == 1 and "Right" or "Left"
	if side == State.lastSide and State.streak >= Config.MaxStreak then
		side = side == "Right" and "Left" or "Right"
	end
	State.streak = (side == State.lastSide) and (State.streak + 1) or 1
	State.lastSide = side
	return side
end

local function getChargeProgress()
	local client = Modules.ShootClient
	if client and type(client.GetFullChargeProgress) == "function" then
		local ok, p = pcall(client.GetFullChargeProgress)
		if ok and isFinite(p) then return p end
	end
	return nil
end

local function getSharedTimingWindow()
	local constants = Modules.KickCore and Modules.KickCore.Constants
	if type(constants) ~= "table" then return nil end
	local minC = tonumber(constants.MinimumChargeSeconds)
	local maxC = tonumber(constants.MaximumChargeSeconds)
	local aimLock = tonumber(constants.AimLockSeconds)
	local grace = tonumber(constants.FullChargeGraceSeconds) or 0
	if not (isFinite(minC) and isFinite(maxC) and isFinite(aimLock)) then return nil end
	local fullAt = math.max(maxC - grace, minC)
	if fullAt <= 0 then return nil end
	local lockAt = math.max(maxC - aimLock, minC)
	local latest = math.max(lockAt - Config.FlipLead, minC)
	local flipAt = math.clamp(fullAt * Config.SnapFraction, minC, latest)
	return flipAt, flipAt / fullAt, fullAt, lockAt
end

local function shouldFlipNormal()
	local flipAt, flipProgress = getSharedTimingWindow()
	if not flipAt then return false end
	local progress = getChargeProgress()
	if progress then return progress >= flipProgress end
	if not State.startedAt then return false end
	return (os.clock() - State.startedAt) >= flipAt
end

local function shouldSnapAtWindow(snapWindow)
	local _, _, fullAt, lockAt = getSharedTimingWindow()
	local now = os.clock()
	local elapsed = State.startedAt and (now - State.startedAt) or 0
	local progress = getChargeProgress()
	if progress and progress >= 0.985 then
		return true
	end
	local deadline = lockAt or fullAt
	if deadline and elapsed >= math.max(0.02, deadline - snapWindow) then
		return true
	end
	return false
end

local function directionToPoint(origin, point)
	if not (typeof(origin) == "Vector3" and typeof(point) == "Vector3") then return nil end
	local delta = point - origin
	if delta.Magnitude < 0.01 then return nil end
	return delta.Unit
end

local function spinnerVector(origin)
	if State.phase == "real" then
		return directionToPoint(origin, State.target)
	end
	if shouldSnapAtWindow(Config.SpinnerSnapWindow) then
		State.phase = "real"
		return directionToPoint(origin, State.target)
	end
	local now = os.clock()
	local duration = math.max(Config.SpinDuration, 0.05)
	local elapsed = math.max(0, now - State.spinStartedAt)
	local alpha = math.clamp(elapsed / duration, 0, 1)
	if alpha >= 1 then
		State.phase = "real"
		return directionToPoint(origin, State.target)
	end
	if Config.SpinReverseEnabled then
		local revInterval = math.max(0.05, Config.SpinReverseInterval or 0.16)
		if (now - (State.spinLastReverseAt or now)) >= revInterval then
			State.spinLastReverseAt = now
			State.spinDir = -(State.spinDir or 1)
		end
	end
	local revs = Config.SpinRevolutions * math.clamp(getCurveFactor(), 0.5, 1.8)
	local angle = State.spinBaseYaw + (State.spinDir * alpha * math.pi * 2 * revs)
	local horizontal = math.cos(State.spinPitch)
	local dir = Vector3.new(
		math.sin(angle) * horizontal,
		math.sin(State.spinPitch),
		-math.cos(angle) * horizontal
	)
	if dir.Magnitude < 0.001 then
		dir = Vector3.new(math.sin(angle), 0, -math.cos(angle))
	end
	return dir.Unit
end

local function trollVector(origin)
	if State.phase == "real" then
		return directionToPoint(origin, State.target)
	end
	if shouldSnapAtWindow(Config.TrollSnapWindow) then
		State.phase = "real"
		return directionToPoint(origin, State.target)
	end
	local now = os.clock()
	local switchEvery = math.max(0.05, Config.TrollSwitchInterval)
	if (now - (State.trollLastSwitchAt or 0)) >= switchEvery then
		State.trollLastSwitchAt = now
		State.trollSideSign = -(State.trollSideSign or 1)
	end
	local goalPos = getGoalPosition()
	local forwardDir = (goalPos and flatUnit(goalPos - origin))
		or (Workspace.CurrentCamera and flatUnit(Workspace.CurrentCamera.CFrame.LookVector))
		or Vector3.new(0, 0, -1)
	local baseYaw = math.atan2(forwardDir.X, -forwardDir.Z)
	local sideSign = State.trollSideSign or 1
	local latDeg = math.clamp(Config.TrollLateralDegrees * getCurveFactor(), 15, 85)
	local yaw = baseYaw + (sideSign * math.rad(latDeg))
	local pitch = State.trollPitch or Config.TrollLateralPitchRad
	local horizontal = math.cos(pitch)
	local dir = Vector3.new(math.sin(yaw) * horizontal, math.sin(pitch), -math.cos(yaw) * horizontal)
	if dir.Magnitude < 0.001 then
		dir = Vector3.new(math.sin(yaw), 0, -math.cos(yaw))
	end
	return dir.Unit
end

local function unexpectedVector(origin)
	if State.phase == "real" then
		return directionToPoint(origin, State.target)
	end
	local _, _, fullAt, lockAt = getSharedTimingWindow()
	local maxHold = math.max(0.10, Config.UnexpectedHoldDuration)
	local deadline = lockAt or fullAt
	if deadline and deadline > 0.10 then
		maxHold = math.min(maxHold, deadline)
	end
	local snapLead = math.max(0.02, Config.UnexpectedSnapLead)
	local now = os.clock()
	local elapsed = math.max(0, now - (State.startedAt or now))
	local remaining = maxHold - elapsed
	local progress = getChargeProgress()
	if remaining <= snapLead
		or (progress and progress >= (Config.UnexpectedMinChargeToSnap or 0.94)) then
		State.phase = "real"
		return directionToPoint(origin, State.target)
	end
	local goalPos = getGoalPosition()
	local forwardDir = (goalPos and flatUnit(goalPos - origin))
		or (Workspace.CurrentCamera and flatUnit(Workspace.CurrentCamera.CFrame.LookVector))
		or Vector3.new(0, 0, -1)
	local baseYaw = math.atan2(forwardDir.X, -forwardDir.Z)
	local sideSign = State.unexpectedSideSign or 1
	local latDeg = math.clamp(Config.UnexpectedLateralDegrees * getCurveFactor(), 15, 110)
	local yaw = baseYaw + (sideSign * math.rad(latDeg))
	local pitch = Config.UnexpectedPitchRad or 0
	local horizontal = math.cos(pitch)
	local dir = Vector3.new(math.sin(yaw) * horizontal, math.sin(pitch), -math.cos(yaw) * horizontal)
	if dir.Magnitude < 0.001 then
		dir = Vector3.new(math.sin(yaw), 0, -math.cos(yaw))
	end
	return dir.Unit
end

local function ensureTargets()
	local goal = getAttackGoal()
	if goal or State.goalCFrame then
		if goal then State.goal = goal end
		if not State.fakeSign then State.fakeSign = 1 end
		if not State.shotSign then State.shotSign = -State.fakeSign end
		if not State.fakeTarget or (State.goal and not State.goal.Parent) then
			State.fakeTarget = goalCornerPoint(State.goal, State.fakeSign)
		end
		if not State.target or (State.goal and not State.goal.Parent) then
			State.target = goalCornerPoint(State.goal, State.shotSign)
		end
	end
end

local function aimVector(origin)
	if not (State.active and typeof(origin) == "Vector3") then return nil end
	ensureTargets()
	if Config.tipo == "Spinner" then
		return spinnerVector(origin)
	elseif Config.tipo == "Troll" then
		return trollVector(origin)
	elseif Config.tipo == "Unexpected" then
		return unexpectedVector(origin)
	end
	local point = (State.phase == "real") and State.target or (State.fakeTarget or State.target)
	return directionToPoint(origin, point)
end

local function pushPayload()
	if not State.active then return end
	local payload = State.lastPayload
	local origin = getBestOrigin(payload)
	if not origin then return end
	local dir = aimVector(origin)
	if not dir then return end
	if type(payload) == "table" then
		payload.Origin = origin
		payload.Direction = dir
		payload.CameraCFrame = CFrame.lookAt(origin, origin + dir)
	end
end

local function resetSession()
	State.active = false
	State.phase = nil
	State.fakeSign = nil
	State.shotSign = nil
	State.goal = nil
	State.goalCFrame = nil
	State.goalSize = nil
	State.target = nil
	State.fakeTarget = nil
	State.trollSideSign = nil
	State.trollLastSwitchAt = 0
	State.trollPitch = nil
	State.unexpectedSideSign = nil
	State.startedAt = nil
	State.lastPayload = nil
	State.chargeInput = nil
	State.spinStartedAt = 0
	State.spinLastReverseAt = 0
end

local function initSpinnerSession(origin)
	local chosenSign
	if Config.SpinRandomDir then
		chosenSign = math.random(0, 1) == 1 and 1 or -1
	else
		chosenSign = Config.Side == "Left" and -1 or 1
	end
	local goalPos = getGoalPosition()
	local finalDir = (goalPos and origin) and flatUnit(goalPos - origin) or nil
	local cam = Workspace.CurrentCamera
	local refDir = finalDir or (cam and flatUnit(cam.CFrame.LookVector)) or Vector3.new(0, 0, -1)
	local now = os.clock()
	State.spinDir = chosenSign
	State.spinBaseYaw = math.atan2(refDir.X, -refDir.Z)
	State.spinPitch = 0.08
	State.spinStartedAt = now
	State.spinLastReverseAt = now
end

local function initTrollSession()
	State.trollSideSign = math.random(0, 1) == 1 and 1 or -1
	State.trollLastSwitchAt = os.clock()
	State.trollPitch = Config.TrollLateralPitchRad
end

local function initUnexpectedSession()
	State.unexpectedSideSign = math.random(0, 1) == 1 and 1 or -1
end

local function startSession()
	local side = pickSide()
	local fakeSign = side == "Right" and 1 or -1
	local goal = getAttackGoal()
	local origin = getBestOrigin(State.lastPayload)
	local now = os.clock()
	State.active = true
	if Config.tipo == "Spinner" then
		State.phase = "spin"
	elseif Config.tipo == "Troll" then
		State.phase = "troll"
	elseif Config.tipo == "Unexpected" then
		State.phase = "hold"
	else
		State.phase = "fake"
	end
	State.fakeSign = fakeSign
	State.shotSign = -fakeSign
	State.goal = goal
	State.fakeTarget = goalCornerPoint(goal, fakeSign)
	State.target = goalCornerPoint(goal, State.shotSign)
	State.startedAt = now
	if Config.tipo == "Spinner" then
		initSpinnerSession(origin)
	elseif Config.tipo == "Troll" then
		initTrollSession()
	elseif Config.tipo == "Unexpected" then
		initUnexpectedSession()
	end
end

local function ensureSession()
	if not isFlickContextActive() then
		if State.active then resetSession() end
		return nil
	end
	if not State.active then
		startSession()
	else
		ensureTargets()
	end
	return State
end

local function installHooks()
	if Modules.Aim and type(Modules.Aim.SetDirection) == "function" then
		local orig = Modules.Aim.SetDirection
		Modules.Aim.SetDirection = function(dir, ...)
			local session = ensureSession()
			local origin = getBestOrigin(State.lastPayload)
			if session and session.active and origin then
				local vec = aimVector(origin)
				if vec then return orig(vec, ...) end
			end
			return orig(dir, ...)
		end
	end
	if Modules.Reticle and type(Modules.Reticle.GetCameraAimRayWithoutHit) == "function" then
		local orig = Modules.Reticle.GetCameraAimRayWithoutHit
		Modules.Reticle.GetCameraAimRayWithoutHit = function(...)
			local payload = orig(...)
			if type(payload) == "table" then
				State.lastPayload = payload
			end
			local session = ensureSession()
			if type(payload) == "table" and session and session.active then
				local origin = getBestOrigin(payload)
				local vec = origin and aimVector(origin)
				if vec then
					payload.Direction = vec
					payload.ClientHit = nil
					payload.TargetPosition = nil
					payload.CameraCFrame = CFrame.lookAt(origin, origin + vec)
				end
			end
			return payload
		end
	end
	local client = Modules.ShootClient
	if client and type(client.HandleInputBegan) == "function" and type(client.HandleInputEnded) == "function" then
		local origBegan, origEnded = client.HandleInputBegan, client.HandleInputEnded
		client.HandleInputBegan = function(input, ...)
			local wasCharging = isCharging()
			local res = origBegan(input, ...)
			local controls = Modules.Controls
			local isKick = controls and type(controls.IsInput) == "function"
				and select(2, pcall(controls.IsInput, "Kick", input)) == true
			local nowCharging = isCharging()
			if (not wasCharging and nowCharging) or isKick then
				if Config.flickAtivo and estaNaDistanciaDoFlick(State.lastPayload) then
					resetSession()
					startSession()
					if isKick then State.chargeInput = input end
					pushPayload()
				elseif State.active then
					resetSession()
				end
			end
			if not nowCharging then State.chargeInput = nil end
			return res
		end
		client.HandleInputEnded = function(input, ...)
			local controls = Modules.Controls
			local isKick = not controls or type(controls.IsInput) ~= "function"
				or select(2, pcall(controls.IsInput, "Kick", input)) == true
			if State.chargeInput ~= nil then isKick = isKick and input == State.chargeInput end
			if isKick and State.active then
				if not estaNaDistanciaDoFlick(State.lastPayload) then
					resetSession()
					if State.chargeInput == input then State.chargeInput = nil end
					return origEnded(input, ...)
				end
				State.phase = "real"
				ensureTargets()
				pushPayload()
				local origin = getBestOrigin(State.lastPayload)
				local finalDir = origin and directionToPoint(origin, State.target)
				if finalDir and Modules.Aim and type(Modules.Aim.SetDirection) == "function" then
					pcall(Modules.Aim.SetDirection, finalDir)
				end
				if type(client.UpdateAim) == "function" then pcall(client.UpdateAim) end
				if State.chargeInput == input then State.chargeInput = nil end
			end
			return origEnded(input, ...)
		end
	end
end

local GK = { Enabled = false, Detail = "", Loaded = false }
local GKM = {}
local GKS = {
	nextActionAt = 0, nextPlanAt = 0, nextJumpAt = 0,
	controller = nil, lockName = nil, lockHeld = false, leaseId = 0,
	lastFrame = nil, jump = nil, queueEstimate = 0.05,
	moveOwned = nil, moveChar = nil, manualUntil = 0, manualMoveUntil = 0,
	pending = nil, wasKeeper = false,
	rushKey = nil, rushSince = 0, rushScan = 0, rushSeen = 0,
	posTarget = nil, posKey = nil, posActive = false,
	coverFrame = nil, coverNext = 0, allowPositioning = false,
	lastPosFrame = nil, ballSignature = nil,
	lastBallHeight = 0, lastLateralGap = 0, coverPressing = false,
	pushUntil = 0, pushSide = nil, stuckAt = 0, stuckPos = nil,
	detourSide = nil, detourUntil = 0,
}

local GK_DirectionToken = {
	forward = "F", left = "L", right = "R",
	leftForward = "LF", rightForward = "RF",
	back = "B", leftBack = "LB", rightBack = "RB",
}

local GKCfg = {
	highJumps = true, jumpDive = true, diveFilter = "auto", backRecovery = true,
	diveWindow = 1.10, sampleStep = 0.01, goalBuffer = 0.045,
	planRate = 12, urgentRate = 30, urgentWindow = 0.55,
	positionAssist = false, preShotCover = true, manualFirst = true, homeDepth = 8,
	closeRush = true, rushRange = 14, rushCloseRange = 9, rushBoxRange = 22,
	rushAlignMin = 0.85, rushAlignWeight = 2.5, rushContactWeight = 0.15,
	rushDepthGuard = 3.0, rushDepthAlign = 0.35,
	rushContactWindow = 0.5, rushBoxContactWindow = 0.7,
	rushPathHorizon = 0.3, rushProbeDistance = 7,
	rushLeadTime = 0.25, rushMaxLateral = 2.5,
	safeDepthPushCap = 4,
	boxDepth = 28, boxDepthMargin = 2, coverRange = 65, lateralStep = 14,
	delayedCap = 18, coverLead = 0.10, coverLeadCap = 2,
	homeStart = 1.2, homeStop = 0.5, airCarrier = true, frameAge = 0.12,
	closeDepthFloor = 3, closeDepthScale = 0.28,
	overheadHeight = 1.5, overheadRange = 9,
	sideFirst = true, sideFirstThreshold = 1.5,
	lateralCommit = 0.5, farLateralFloor = 0.25,
	wideThreshold = 0.55, wideRamp = 0.45, wideLean = 0.8, wideDepthCap = 4,
	idleDrift = 3, closeDrift = 14, closeDepth = 20,
	pressRange = 14, pressGap = 2.5, idlePressGap = 1.5, pressDepthCap = 16,
	comeOutMin = 4, comeOutMax = 12,
	coverMinGap = 2, coverWideMargin = 22,
	coverStop = 0.25, coverStart = 0.7,
	threatStop = 0.35, threatStart = 0.8,
	depthFirstThreshold = 1.4, depthFirstSideScale = 0.2,
	approachDivisor = 1.5, moveResponse = 0.10, targetResponse = 0.10,
	coverTargetResponse = 0.05, targetDeadzone = 0.20, manualGrace = 0.18,
	minMoveFactor = 0.5,
	moveDeadzone = 0.12, threatDeadzone = 0.10, coverDeadzone = 0.10,
	moveRamp = 1.4, recoverRamp = 1.0, escapeRamp = 1.2,
	recoverSideScale = 0.45, lateDepthScale = 0.35,
	turnResetDot = -0.6, avoidKeep = 0.55, avoidBlend = 0.85,
	gaitRate = 2.1, gaitAmount = 0.06, softStopDistance = 0.6,
	manualInputGrace = 0.12, diveContactFloor = 0.03,
	carrierBallGap = 9, pathShoulderScale = 0.4,
	stateGapGrace = 0.40, stateGapRetry = 0.04,
	planBudgetFraction = 0.30, planBudgetFloor = 0.006,
	urgentDelayedCap = 3, urgentSkipAssist = true, refineWinnerAssist = true,
	assistRescue = true, assistRescueCount = 3,
	reapplyMove = true,
	airborneDiveBlock = 0.03, jumpMinHeight = 2.0, jumpMaxLateral = 4.0,
	holdMinClearance = 0.15,
	coverRefresh = 0.05, rushScan = 0.05, rushSeenTimeout = 0.2, rushConfirm = 0.02,
	manualActionGrace = 0.30, jumpCooldown = 0.65, jumpTakeoffRise = 0.035,
	jumpTakeoffDelayMin = 0.015, jumpTakeoffDelayMax = 0.20, jumpRequestTimeout = 0.45,
	plannerSampleMaxAge = 0.09, rejectCooldownFloor = 0.25, stateFutureTolerance = 0.10,
	tiny = 0.0001, tinyTime = 0.000001, half = 0.5,
	boundsMargin = 0.01, boundsCoordScale = 0.000001,
	contactPaddingFloor = 1.25, airHighFraction = 0.25,
	rushAlignFloor = 0.30, rushScoreAlignPenalty = 0.08,
	costHold = -10, costJumpDive = 2, costJump = 0.9, costDive = 1, costRearPenalty = 0.18,
	costDelayWeight = 0.8, costClearanceWeight = 0.7, costTimeWeight = 0.05,
	urgentSampleStep = 0.005, dtClamp = 0.1, defaultDt = 1 / 60,
	coverProbeDistance = 3, shoulderMin = 0.5, moveDotThreshold = 0.99,
	cameraDotThreshold = 0.999, assistImproveMargin = 0.001,
	recoverDepth = 6, recoverDivisor = 1,
	moveMinMagnitude = 0.001, desiredMinMagnitude = 0.005, vectorMinMagnitude = 0.05,
	settleFraction = 0.5, startBuffer = 0.05, coverageDepthSideScale = 0.25,
	lateRemaining = 1.3, midRemaining = 0.65,
	highBallDepthDrop = 2.5, highBallDepthMin = 3.5, highBallHeight = 5,
	halfWidthInset = 2, pressSideInset = 1, coverSideInset = 1.5,
	centralityWidthPad = 6, jumpQueueBlend = 0.7, jumpQueueNew = 0.3,
	pathTravelMin = 0.001, reapplyMinMagnitude = 0.001, stopDotThreshold = 0.99, unstickMinMove = 0.6,
	boxDepthLow = -1, boxDepthHighPad = 6,
	pathDepthLow = -8, pathDepthHighPad = 10, pathSidePad = 7,
	carrierVerticalSpeed = 6, carrierCloseMin = 0.15,
	carrierFacing = 0.4, carrierClosing = 1, carrierRunAway = 4,
	sortDelayWeight = 0.2, sortJumpDivePenalty = 0.10,
	delayCandidates = { 0.05, 0.10, 0.20, 0.30 },
	jumpDiveAges = { 0.10, 0.18, 0.26, 0.34, 0.42 },
	rushDirections = { "forward", "leftForward", "left", "leftBack", "rightForward", "right", "rightBack", "back" },
	filterForwardMin = 0.9, filterSideMax = -0.35, filterSideMin = 0.35, filterSidesMin = 0.35,
	jumpVelocityMin = 1, passedDepth = -1, landingEpsilon = 1e-6,
	delayCandidateEpsilon = 0.005, rushSampleStep = 0.01, pathSampleStep = 0.05,
	divePathMin = 0.05, idleSpeed = 2,
	urgentAlphaRemaining = 0.35, midDepthScale = 0.6, settleCap = 0.15,
	idleRetry = 0.1, rushRestoreMin = 0.01,
	emergencyRange = 7, emergencyEta = 0.22, sidestepScale = 0.85,
	emergencyHeightMargin = 2, approachSpeed = 2, approachMargin = 4, approachMaxDepth = 18,
	detourStep = 3.2, detourMinFree = 1.5, detourHold = 0.45,
	ownCrossingHorizon = 1.6, ownCrossingStep = 0.03, ownCrossingLead = 0.10,
	ownCrossingPreferDepth = 14, ownCrossingHeight = 6, volleyAllowDepth = 24,
	diveBypassEta = 0.3, diveBypassRange = 6,
}

local GK_RP = RaycastParams.new()
GK_RP.FilterType = Enum.RaycastFilterType.Exclude
GK_RP.RespectCanCollide = true

local GK_BarrierRP = RaycastParams.new()
GK_BarrierRP.FilterType = Enum.RaycastFilterType.Include
GK_BarrierRP.RespectCanCollide = false

local GK_SafeDepth = { at = 0, goal = nil, value = 0 }
local GK_Excl = { at = 0, char = nil, list = {} }

local function GKFlat(v)
	return Vector3.new(v.X, 0, v.Z)
end

local function GKNum(n)
	return type(n) == "number" and n == n and math.abs(n) < math.huge
end

local function GKVec(v)
	return typeof(v) == "Vector3" and GKNum(v.X) and GKNum(v.Y) and GKNum(v.Z)
end

local function GKUnit(v, fallback)
	v = GKFlat(v)
	if v.Magnitude > GKCfg.tiny then return v.Unit end
	return fallback or Vector3.new(0, 0, -1)
end

local function GKLoad()
	if GK.Loaded then return true end
	local paths = {
		Dive = "Modules.Actions.GoalkeeperDive",
		Assist = "Modules.Actions.GoalkeeperDiveAssist",
		Actions = "Modules.Actions.ActionCommands",
		Protocol = "Modules.Actions.ActionRemoteProtocol",
		Locks = "Modules.Actions.ActionLocks",
		Contacts = "Modules.Actions.GoalkeeperActions",
		Physics = "Modules.Ball.Physics",
		Hitboxes = "Modules.Gameplay.HitboxSettings",
		Prediction = "Modules.Gameplay.GoalkeeperPrediction",
		Match = "Modules.Gameplay.MatchSettings",
		Controllers = "Modules.Characters.CharacterControllers",
		Grounding = "Modules.Characters.Grounding",
		Ragdoll = "Modules.Characters.Ragdoll",
		Renderer = "Client.Gameplay.Ball.Renderer",
		Teams = "Client.Gameplay.ActorTeams",
		Practice = "Client.Gameplay.PracticeSession",
		Movement = "Client.Gameplay.Player.Movement",
		Presentation = "Client.Gameplay.Actions.GoalkeeperDivePresentation",
		Slide = "Client.Gameplay.Actions.SlideTackleInput",
		Dodge = "Client.Gameplay.Actions.Dodge",
		Freeze = "Client.Gameplay.KickoffFreeze",
		Replay = "Client.Gameplay.Replay.GoalReplay",
		Clock = "Client.Player.CharacterMotionSmoothing",
		Role = "Client.Gameplay.Player.GoalkeeperRole",
		Actors = "Modules.Characters.Actors",
		Motion = "Modules.Characters.CharacterMotion",
	}
	for name, path in pairs(paths) do
		local m = LoadModule(path)
		if not m then
			GK.Detail = "Missing module: " .. path
			return false
		end
		GKM[name] = m
	end
	GK.Loaded = true
	return true
end

local function GKGoalHalfWidth(context)
	local goal = context.goal
	local frame, size, axis = goal.CFrame, goal.Size, context.right
	return math.max(GKCfg.half, (
		math.abs(frame.RightVector:Dot(axis)) * size.X
		+ math.abs(frame.UpVector:Dot(axis)) * size.Y
		+ math.abs(frame.LookVector:Dot(axis)) * size.Z
	) * GKCfg.half)
end

local function GKBarricadeDepth(context)
	local now = os.clock()
	if GK_SafeDepth.goal == context.goal and now - GK_SafeDepth.at < Tune.SafeDepthRefresh then
		return GK_SafeDepth.value
	end
	GK_SafeDepth.at = now
	GK_SafeDepth.goal = context.goal
	GK_SafeDepth.value = 0
	local parts = GetBarricadeParts()
	if #parts == 0 then return 0 end
	GK_BarrierRP.FilterDescendantsInstances = parts
	local width = GKGoalHalfWidth(context)
	local forward = context.forward
	local best = 0
	for _, offset in ipairs({ 0, width * 0.5, -width * 0.5, width * 0.9, -width * 0.9 }) do
		local origin = context.goal.Position + context.right * offset + Vector3.new(0, 1.5, 0)
		local hit = Workspace:Raycast(origin, forward * GKCfg.boxDepth, GK_BarrierRP)
		if hit then
			local thickness = 0
			local part = hit.Instance
			if part and part:IsA("BasePart") then
				local cf, size = part.CFrame, part.Size
				thickness = math.abs(cf.RightVector:Dot(forward)) * size.X
					+ math.abs(cf.UpVector:Dot(forward)) * size.Y
					+ math.abs(cf.LookVector:Dot(forward)) * size.Z
			end
			local clear = hit.Distance + thickness + Tune.SafeDepthMargin
			if clear > best then best = clear end
		end
	end
	GK_SafeDepth.value = best
	return best
end

local function GKFireDive(char, targetPos, context, opts)
	opts = opts or {}
	local diveMod = GKM.Dive
	if not (diveMod and type(diveMod.TryDive) == "function") then return false end
	if not GKAcquireLock(char) then return false end
	local ok, fired = pcall(diveMod.TryDive, char, targetPos, opts.direction, opts.kind)
	if ok and fired then
		GKS.nextActionAt = os.clock() + (opts.cooldown or GKCfg.jumpCooldown)
		return true
	end
	return false
end

local function GKTryJump(char, context, opts)
	opts = opts or {}
	local now = os.clock()
	if now < GKS.nextJumpAt then return false end
	local hum = Humanoid(char)
	local root = Root(char)
	if not (hum and root) then return false end
	local state = hum:GetState()
	if state == Enum.HumanoidStateType.Freefall or state == Enum.HumanoidStateType.Jumping then
		return false
	end
	if not GKAcquireLock(char) then return false end
	hum.Jump = true
	if GKM.Actions and type(GKM.Actions.Jump) == "function" then
		pcall(GKM.Actions.Jump, char)
	end
	GKS.nextJumpAt = now + (opts.cooldown or GKCfg.jumpCooldown)
	GKS.jump = {
		startedAt = now,
		targetPos = opts.targetPos,
		diveKind = opts.diveKind,
		direction = opts.direction,
	}
	return true
end

local function GKComputeRushTarget(char, ball, carrier, context)
	if not GKCfg.closeRush or not context then return nil end
	local root = Root(char)
	if not root then return nil end
	local sourcePos = carrier and carrier.position or (ball and ball.position)
	local sourceVel = carrier and carrier.velocity or (ball and ball.velocity or Vector3.zero)
	if not GKVec(sourcePos) then return nil end
	local flatToSource = GKFlat(sourcePos - context.center)
	local depthFromGoal = flatToSource:Dot(context.forward)
	local maxBoxDepth = GKCfg.boxDepth + GKBarricadeDepth(context)
	if depthFromGoal < GKCfg.boxDepthLow or depthFromGoal > maxBoxDepth + GKCfg.boxDepthHighPad then
		return nil
	end
	local distToSource = GKFlat(sourcePos - root.Position).Magnitude
	local rangeLimit = carrier and GKCfg.rushBoxRange or GKCfg.rushRange
	if distToSource > rangeLimit then
		return nil
	end
	local lead = math.min(GKCfg.rushLeadTime, distToSource / math.max(sourceVel.Magnitude + GKCfg.idleSpeed, 1))
	local predicted = sourcePos + GKFlat(sourceVel) * lead
	local rel = predicted - context.center
	local clampedDepth = math.clamp(rel:Dot(context.forward), GKCfg.closeDepthFloor, maxBoxDepth)
	local halfW = GKGoalHalfWidth(context) + GKCfg.centralityWidthPad
	local clampedLat = math.clamp(rel:Dot(context.right), -halfW, halfW)
	return context.center + context.forward * clampedDepth + context.right * clampedLat
end

local function GKPlanShotDefense(char, ball, context)
	if not (ball and context and ball.speed > GKCfg.idleSpeed) then return nil end
	local root = Root(char)
	if not root then return nil end
	local vel = ball.velocity
	local flatVel = GKFlat(vel)
	local speed = flatVel.Magnitude
	if speed < GKCfg.idleSpeed then return nil end
	local relPos = ball.position - context.center
	local depth = relPos:Dot(context.forward)
	local vDepth = flatVel:Dot(context.forward)
	-- Bola se afastando do gol ou já passou
	if vDepth >= -GKCfg.tiny or depth < GKCfg.passedDepth then
		return nil
	end
	local tGoal = depth / (-vDepth)
	if tGoal < 0 or tGoal > GKCfg.diveWindow then
		return nil
	end
	local hitPos = ball.position + vel * tGoal
	local lateralHit = (hitPos - context.center):Dot(context.right)
	local halfW = GKGoalHalfWidth(context) + GKCfg.contactPaddingFloor
	if math.abs(lateralHit) > halfW then
		return nil
	end
	local interceptPos = context.center + context.forward * math.max(0, relPos:Dot(context.forward) * GKCfg.half) + context.right * lateralHit
	local heightDelta = hitPos.Y - root.Position.Y
	local lateralDist = math.abs(GKFlat(interceptPos - root.Position):Dot(context.right))
	local action = "dive"
	if GKCfg.highJumps and heightDelta >= GKCfg.jumpMinHeight and lateralDist <= GKCfg.jumpMaxLateral then
		action = GKCfg.jumpDive and "jumpDive" or "jump"
	end
	return {
		kind = "shot",
		action = action,
		tGoal = tGoal,
		targetPos = interceptPos,
		hitPos = hitPos,
		heightDelta = heightDelta,
		lateralDist = lateralDist,
	}
end

local function GKStepPositioning(char, ball, carrier, context)
	if not (char and context) then return end
	local root = Root(char)
	if not root then return end
	local now = os.clock()
	if GKHasManualInput(char) then
		return
	end
	local rushTarget = GKComputeRushTarget(char, ball, carrier, context)
	if rushTarget then
		GKS.posTarget = rushTarget
		GKS.posActive = true
		GKStepMotion(char, rushTarget, context, {
			stopDist = GKCfg.softStopDistance,
			rampDist = GKCfg.approachMargin,
			faceTarget = true,
		})
		return
	end
	local focusPos = carrier and carrier.position or (ball and ball.position)
	local desiredPos
	if GKVec(focusPos) then
		local rel = focusPos - context.center
		local halfW = math.max(1, GKGoalHalfWidth(context) - GKCfg.halfWidthInset)
		local lat = math.clamp(rel:Dot(context.right), -halfW, halfW)
		local depth = math.clamp(rel:Dot(context.forward) * GKCfg.closeDepthScale, GKCfg.closeDepthFloor, GKCfg.closeDepth)
		desiredPos = context.center + context.forward * depth + context.right * lat
	else
		desiredPos = context.center + context.forward * GKCfg.homeDepth
	end
	local distToDesired = GKFlat(desiredPos - root.Position).Magnitude
	if distToDesired <= GKCfg.homeStop then
		if GKS.posActive then
			GKS.posActive = false
			GKResetMotion(char)
		end
		return
	end
	if distToDesired >= GKCfg.homeStart or GKS.posActive then
		GKS.posActive = true
		GKS.posTarget = desiredPos
		GKStepMotion(char, desiredPos, context, {
			stopDist = GKCfg.homeStop,
			rampDist = GKCfg.homeStart,
			stopOnArrive = true,
			faceTarget = GKVec(focusPos),
		})
	end
end

local function GKStep()
	if not GK.Enabled then return end
	local now = os.clock()
	if now < GKS.nextActionAt then return end
	local char = LocalPlayer.Character
	if not GKCanAct(char) then
		GKResetMotion(char)
		return
	end
	local isKeeper = GKIsKeeper(char)
	if not isKeeper and not GKS.allowPositioning then
		GKResetMotion(char)
		return
	end
	local context = GKGetGoalContext(char)
	if not context then return end
	local ball = GKGetBallState()
	local carrier = GKGetCarrier(char)
	if GKS.jump and (now - GKS.jump.startedAt) >= GKCfg.jumpTakeoffRise then
		local j = GKS.jump
		GKS.jump = nil
		if j.diveKind == "jumpDive" or j.diveKind == "dive" then
			GKFireDive(char, j.targetPos or (ball and ball.position) or context.center, context, {
				direction = j.direction,
				kind = j.diveKind,
			})
		end
		GKS.nextActionAt = now + GKCfg.idleRetry
		return
	end
	local plan = GKPlanShotDefense(char, ball, context)
	if plan then
		if plan.action == "jumpDive" or plan.action == "jump" then
			if GKTryJump(char, context, {
				targetPos = plan.targetPos,
				diveKind = plan.action,
			}) then
				return
			end
		end
		local dir = GKUnit(plan.targetPos - Root(char).Position, context.right)
		if GKFireDive(char, plan.targetPos, context, { direction = dir, kind = "dive" }) then
			return
		end
	end
	if isKeeper then
		GKStepPositioning(char, ball, carrier, context)
	end
end

local function setConfig(key, value)
	Config[key] = value
	if key == "flickAtivo" and not value and State.active then
		resetSession()
	elseif key == "tipo" and State.active then
		local origin = getBestOrigin(State.lastPayload)
		local now = os.clock()
		State.startedAt = now
		if value == "Spinner" then
			State.phase = "spin"
			initSpinnerSession(origin)
		elseif value == "Troll" then
			State.phase = "troll"
			initTrollSession()
		elseif value == "Unexpected" then
			State.phase = "hold"
			initUnexpectedSession()
		else
			State.phase = "fake"
		end
		pushPayload()
	elseif key == "Side" and not Config.RandomSide and State.active then
		local fakeSign = value == "Right" and 1 or -1
		State.fakeSign = fakeSign
		State.shotSign = -fakeSign
		State.fakeTarget = goalCornerPoint(State.goal, fakeSign)
		State.target = goalCornerPoint(State.goal, State.shotSign)
		if Config.tipo == "Spinner" and not Config.SpinRandomDir then
			State.spinDir = value == "Left" and -1 or 1
		end
		pushPayload()
	end
end

local function createGUI()
	local parentGui = (gethui and gethui()) or CoreGui or LocalPlayer:FindFirstChildOfClass("PlayerGui")
	if not parentGui then
		parentGui = LocalPlayer:WaitForChild("PlayerGui", 10)
	end
	if not parentGui then return end
	local old = parentGui:FindFirstChild("HubFutebolGUI")
	if old then old:Destroy() end
	local screenGui = Instance.new("ScreenGui")
	screenGui.Name = "HubFutebolGUI"
	screenGui.ResetOnSpawn = false
	screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	screenGui.Parent = parentGui
	local mainFrame = Instance.new("Frame")
	mainFrame.Name = "MainFrame"
	mainFrame.Size = UDim2.new(0, 260, 0, 320)
	mainFrame.Position = UDim2.new(0.5, -130, 0.5, -160)
	mainFrame.BackgroundColor3 = Color3.fromRGB(20, 22, 28)
	mainFrame.BorderSizePixel = 0
	mainFrame.Active = true
	mainFrame.Draggable = true
	mainFrame.Parent = screenGui
	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 10)
	corner.Parent = mainFrame
	local title = Instance.new("TextLabel")
	title.Size = UDim2.new(1, -20, 0, 36)
	title.Position = UDim2.new(0, 10, 0, 6)
	title.BackgroundTransparency = 1
	title.Text = "Painel Controle"
	title.TextColor3 = Color3.fromRGB(240, 244, 248)
	title.TextSize = 16
	title.Font = Enum.Font.GothamBold
	title.TextXAlignment = Enum.TextXAlignment.Left
	title.Parent = mainFrame
	local scroll = Instance.new("ScrollingFrame")
	scroll.Size = UDim2.new(1, -16, 1, -50)
	scroll.Position = UDim2.new(0, 8, 0, 44)
	scroll.BackgroundTransparency = 1
	scroll.ScrollBarThickness = 4
	scroll.CanvasSize = UDim2.new(0, 0, 0, 420)
	scroll.Parent = mainFrame
	local layout = Instance.new("UIListLayout")
	layout.Padding = UDim.new(0, 6)
	layout.SortOrder = Enum.SortOrder.LayoutOrder
	layout.Parent = scroll
	local function makeToggle(labelText, getVal, setVal, order)
		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(1, -6, 0, 34)
		btn.BackgroundColor3 = Color3.fromRGB(32, 36, 46)
		btn.TextColor3 = Color3.fromRGB(235, 238, 242)
		btn.TextSize = 13
		btn.Font = Enum.Font.GothamMedium
		btn.LayoutOrder = order or 1
		btn.Parent = scroll
		local bCorner = Instance.new("UICorner")
		bCorner.CornerRadius = UDim.new(0, 6)
		bCorner.Parent = btn
		local function refresh()
			local on = getVal()
			btn.Text = labelText .. ": " .. (on and "ON" or "OFF")
			btn.BackgroundColor3 = on and Color3.fromRGB(36, 110, 72) or Color3.fromRGB(32, 36, 46)
		end
		btn.MouseButton1Click:Connect(function()
			setVal(not getVal())
			refresh()
		end)
		refresh()
		return btn
	end
	makeToggle("Auto Dodge", function() return Config.autoDodge end, function(v) setConfig("autoDodge", v) end, 1)
	makeToggle("Stamina Suave", function() return Config.staminaInfinita end, function(v) setConfig("staminaInfinita", v) end, 2)
	makeToggle("Tackle Perfeito", function() return Config.perfectTackle end, function(v) setConfig("perfectTackle", v) end, 3)
	makeToggle("Flick Mira", function() return Config.flickAtivo end, function(v) setConfig("flickAtivo", v) end, 4)
	makeToggle("Auto Goleiro", function()
		return GK.Enabled
	end, function(v)
		if v then
			if GKLoad() then
				GK.Enabled = true
			end
		else
			GKDisable(LocalPlayer.Character)
		end
	end, 5)
end

local function startHub()
	loadModules()
	installHooks()
	installStaminaSuave()
	if initAutoDodgeSlide() then
		connectAutoDodgeWatch()
		connectAutoDodgeSignal()
	end
	task.spawn(function()
		while Running do
			task.wait(0.3)
			if Config.flickAtivo then
				local rivalGoal, cf, sz = detectarGolRival()
				if cf then
					State.goalCFrame = cf
					State.goalSize = sz
					if rivalGoal then
						State.goal = rivalGoal
					end
				end
			end
		end
	end)
	Track(LocalPlayer.CharacterAdded:Connect(function()
		resetSession()
		ultimoTimeRival = nil
		State.tacklePrevAimPos = nil
		State.tackleStartedAt = nil
		DodgeState.firedRoot = nil
		DodgeState.firedKind = nil
		GKReleaseAll()
		if type(conectarCamera) == "function" then pcall(conectarCamera) end
		if type(definirMultiplicadorDodge) == "function" then pcall(definirMultiplicadorDodge, Config.boostDodge) end
		if type(definirBoostSlideTackle) == "function" then pcall(definirBoostSlideTackle, Config.boostSlideTackle) end
		if type(removerNametags) == "function" then pcall(removerNametags) end
		if type(aplicarIluminacaoVisual) == "function" then pcall(aplicarIluminacaoVisual) end
	end))
	Track(RunService.Heartbeat:Connect(function(dt)
		if not Running then return end
		runPerfectTackleStep()
		pcall(DodgeTick, false)
		pcall(GKStep, dt)
		local session = ensureSession()
		if not session then return end
		if Config.tipo == "Normal" and State.phase ~= "real" and shouldFlipNormal() then
			State.phase = "real"
			pushPayload()
		elseif Config.tipo == "Spinner" or Config.tipo == "Troll" or Config.tipo == "Unexpected" then
			pushPayload()
		end
	end))
	createGUI()
end

startHub()

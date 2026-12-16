--[[ ====================================================================
     THANHBILL HUB  ·  FINAL EDITION  (v6.0 · Blox Fruits Lv 1 -> 2800)
     ====================================================================
     - Giao dien Sidebar hien dai (Fluent Dark + Neon Emerald Accent),
       Dropdown chon nhanh, Slider keo muot, Toast Notification rieng
     - Fix toan bo chuc nang:
       + Auto Farm Level 1->2800 tu dong bay toi dao & NPC nhan Quest
         (ho tro day du StreamingEnabled cua Blox Fruits)
       + Dual-Engine Fast Attack (Net RegisterAttack/Hit + Tool Activate)
       + Smart Tween (325 studs/s) + Anti-Gravity Stabilizer chong giat/kick
       + Bring Mob chuan SimulationRadius + Hover ne don
       + Chest Farm / ESP quet dung ChestModels & Map (khong gioi han 31 Highlight)
       + Auto Skill ho tro ca PC lan Mobile/Emulator (VirtualInputManager)
       + Full Auto Raid, Sea Hunt (lai thuyen dung huong bien), Blue Gear,
         Soul Guitar, 33 Boss, 34 Dao TP toa do chuan, 1-Click 22 Codes
     ==================================================================== ]]

if getgenv and getgenv().__THANHBILL_UNLOAD then
    pcall(getgenv().__THANHBILL_UNLOAD)
end

local Players             = game:GetService("Players")
local RunService          = game:GetService("RunService")
local UIS                 = game:GetService("UserInputService")
local VirtualUser         = game:GetService("VirtualUser")
local VirtualInputManager = pcall(function() return game:GetService("VirtualInputManager") end) and game:GetService("VirtualInputManager") or nil
local HttpService         = game:GetService("HttpService")
local ReplicatedStorage   = game:GetService("ReplicatedStorage")
local TeleportService     = game:GetService("TeleportService")
local TweenService        = game:GetService("TweenService")
local Lighting            = game:GetService("Lighting")

local LP = Players.LocalPlayer
local waited = 0
while not LP and waited < 30 do
    task.wait(0.25)
    waited += 0.25
    LP = Players.LocalPlayer
end
if not LP then return end

local CONN        = {}
local UNLOADED    = false
local ActiveTween = nil

local function addConn(c)
    if c then CONN[#CONN + 1] = c end
    return c
end

local function cancelActiveTween()
    if ActiveTween then
        pcall(function() ActiveTween:Cancel() end)
        ActiveTween = nil
    end
end

-- ================= CAU HINH & LUU CONFIG (DEBOUNCED) =================
local CFG_FILE = "ThanhBill_Final_Config.json"

local Cfg = {
    Range         = 250,
    AttackCd      = 0.065,
    SkillCd       = 0.45,
    LevelGap      = 35,
    BringDist     = 3.0,
    BringRadius   = 260,
    FlySpeed      = 210,
    TweenSpeed    = 325,
    FarmHeight    = 7.2,
    ChestRange    = 1200,
    ChestDelay    = 0.18,
    RandomFruitCd = 15,
    RandomBoneCd  = 3.5,
    BoatSpeed     = 290,
    WeaponType    = "Melee",
    RaidChip      = "Flame",
    BoatType      = "Guardian",
    SelectedBoss  = "rip_indra True Form",
    Webhook       = "",
}

local S = {
    -- Farm
    FarmLevel       = false,
    FarmNearest     = false,
    BoneFarm        = false,
    CakeFarm        = false,
    EliteFarm       = false,
    BossFarm        = false,
    MasteryMode     = false,
    FastAttack      = true,
    AutoSkill       = false,
    SilentAimSkill  = true,
    AutoEquip       = true,
    AutoHaki        = true,
    AutoKen         = false,
    BringMob        = true,
    HoverAbove      = true,
    SmoothTween     = true,
    AutoQuest       = true,
    NoClip          = false,

    -- Stats
    StatMelee       = false,
    StatDefense     = false,
    StatSword       = false,
    StatGun         = false,
    StatFruit       = false,

    -- Sea & Raid
    FullAutoRaid    = false,
    RaidKillAura    = false,
    AutoNextIsland  = false,
    AutoAwaken      = false,
    UseFruitForChip = false,
    AutoSeaHunt     = false,
    SeaBeastFarm    = false,
    WalkOnWater     = true,

    -- Endgame Puzzles
    AutoBlueGear    = false,
    AutoSoulGuitar  = false,

    -- Fruit & Bone
    AutoRandomFruit = false,
    AutoStoreFruit  = false,
    AutoRandomBone  = false,
    ChestFarm       = false,
    FruitSniper     = false,
    FruitAutoTp     = false,

    -- ESP
    MobEsp          = false,
    PlayerEsp       = false,
    ChestEsp        = false,
    FruitEsp        = false,
    GearEsp         = false,

    -- Misc & Security
    Fly             = false,
    InfEnergy       = false,
    AutoRaceV3      = false,
    AutoRaceV4      = false,
    AntiAfk         = true,
    AutoRejoin      = false,
    SafeMode        = true,
    FpsBoost        = false,
    AutoSaveConfig  = true,
}

local SaveQueued = false
local function saveConfig()
    if not (writefile and S.AutoSaveConfig) or SaveQueued then return end
    SaveQueued = true
    task.delay(0.6, function()
        SaveQueued = false
        if UNLOADED or not (writefile and S.AutoSaveConfig) then return end
        pcall(function()
            writefile(CFG_FILE, HttpService:JSONEncode({ Cfg = Cfg, S = S }))
        end)
    end)
end

local function loadConfig()
    if not (isfile and readfile) then return end
    pcall(function()
        if isfile(CFG_FILE) then
            local decoded = HttpService:JSONDecode(readfile(CFG_FILE))
            if type(decoded) == "table" then
                if type(decoded.Cfg) == "table" then
                    for k, v in pairs(decoded.Cfg) do
                        if Cfg[k] ~= nil and type(v) == type(Cfg[k]) then
                            Cfg[k] = v
                        end
                    end
                end
                if type(decoded.S) == "table" then
                    local safeRestore = {
                        FastAttack = true, SilentAimSkill = true, AutoEquip = true,
                        AutoHaki = true, BringMob = true, HoverAbove = true,
                        SmoothTween = true, AutoQuest = true, WalkOnWater = true,
                        AntiAfk = true, SafeMode = true, FpsBoost = true,
                        AutoStoreFruit = true, FruitSniper = true, AutoSaveConfig = true
                    }
                    for k, v in pairs(decoded.S) do
                        if safeRestore[k] and type(v) == "boolean" then
                            S[k] = v
                        end
                    end
                end
            end
        end
    end)
end
loadConfig()

local Whitelist = {}
local IGNORE_NAMES = { ["Dummy"] = true }

local BONE_MOBS = {
    ["reborn skeleton"] = true,
    ["living zombie"]   = true,
    ["demonic soul"]    = true,
    ["posessed mummy"]  = true,
}

local CAKE_MOBS = {
    ["cookie crafter"] = true,
    ["cake guard"]     = true,
    ["baking staff"]   = true,
    ["head baker"]     = true,
    ["cake prince"]    = true,
    ["dough king"]     = true,
}

local SEA_MOBS = {
    ["seabeast"]             = true,
    ["sea beast"]            = true,
    ["terrorshark"]          = true,
    ["piranha"]              = true,
    ["shark"]                = true,
    ["fish crew member"]     = true,
    ["fish captain"]         = true,
    ["leviathan"]            = true,
    ["leviathan segment"]    = true,
    ["ghost ship"]           = true,
    ["pirate brigade"]       = true,
    ["pirate grand brigade"] = true,
}

-- ================= TOA DO DAO CHUAN (SEA 1 -> SEA 3) =================
-- Giai quyet triet de loi StreamingEnabled khi bay toi dao xa
local ISLAND_COORDS = {
    -- SEA 1
    ["Starter Island"]      = Vector3.new(1071, 16, 1426),
    ["Jungle"]              = Vector3.new(-1612, 36, 149),
    ["Pirate Village"]      = Vector3.new(-1181, 4, 3803),
    ["Desert"]              = Vector3.new(944, 20, 4373),
    ["Frozen Village"]      = Vector3.new(1347, 104, -1319),
    ["Marine Fortress"]     = Vector3.new(-4914, 50, 4281),
    ["Skylands"]            = Vector3.new(-4842, 717, -2623),
    ["Prison"]              = Vector3.new(4875, 5, 734),
    ["Colosseum"]           = Vector3.new(-1428, 7, -2792),
    ["Magma Village"]       = Vector3.new(-5247, 12, 8504),
    ["Underwater City"]     = Vector3.new(61163, 11, 1819),
    ["Upper Sky 1"]         = Vector3.new(-4721, 845, -1953),
    ["Upper Sky 2"]         = Vector3.new(-7894, 5547, -380),
    ["Fountain City"]       = Vector3.new(5127, 59, 4105),

    -- SEA 2
    ["Kingdom of Rose"]     = Vector3.new(-427, 72, 1835),
    ["Cafe"]                = Vector3.new(-380, 77, 298),
    ["Green Zone"]          = Vector3.new(-2448, 73, -3210),
    ["Graveyard"]           = Vector3.new(-5411, 48, -721),
    ["Snow Mountain"]       = Vector3.new(609, 401, -5372),
    ["Hot and Cold"]        = Vector3.new(-5924, 15, -5096),
    ["Cursed Ship"]         = Vector3.new(923, 125, 32885),
    ["Ice Castle"]          = Vector3.new(5505, 40, -6178),
    ["Forgotten Island"]    = Vector3.new(-3032, 317, -10075),

    -- SEA 3
    ["Port Town"]           = Vector3.new(-290, 43, 5368),
    ["Hydra Island"]        = Vector3.new(5228, 604, 345),
    ["Great Tree"]          = Vector3.new(2681, 1682, -7190),
    ["Floating Turtle"]     = Vector3.new(-13274, 332, -7769),
    ["Castle on the Sea"]   = Vector3.new(-5075, 314, -3150),
    ["Haunted Castle"]      = Vector3.new(-9515, 142, 5618),
    ["Peanut Island"]       = Vector3.new(-2062, 50, -10232),
    ["Ice Cream Island"]    = Vector3.new(-902, 79, -10988),
    ["Cake Land"]           = Vector3.new(-1884, 19, -11666),
    ["Chocolate Island"]    = Vector3.new(87, 25, -12257),
    ["Candy Cane Island"]   = Vector3.new(-1151, 16, -14445),
    ["Tiki Outpost"]        = Vector3.new(-16224, 9, 439),
    ["Submerged Island"]    = Vector3.new(-16850, 12, 1420),
}

-- ================= BANG DU LIEU QUEST & LEVEL (LV 1 -> 2800) =================
local QUEST_DATA = {
    -- SEA 1
    { min = 1,    max = 9,    mob = "Bandit",                qName = "BanditQuest1",        qId = 1, island = "Starter Island" },
    { min = 10,   max = 14,   mob = "Monkey",                qName = "JungleQuest",         qId = 1, island = "Jungle" },
    { min = 15,   max = 29,   mob = "Gorilla",               qName = "JungleQuest",         qId = 2, island = "Jungle" },
    { min = 30,   max = 39,   mob = "Pirate",                qName = "BuggyQuest1",         qId = 1, island = "Pirate Village" },
    { min = 40,   max = 59,   mob = "Brute",                 qName = "BuggyQuest1",         qId = 2, island = "Pirate Village" },
    { min = 60,   max = 74,   mob = "Desert Bandit",         qName = "DesertQuest",         qId = 1, island = "Desert" },
    { min = 75,   max = 89,   mob = "Desert Officer",        qName = "DesertQuest",         qId = 2, island = "Desert" },
    { min = 90,   max = 99,   mob = "Snow Bandit",           qName = "SnowQuest",           qId = 1, island = "Frozen Village" },
    { min = 100,  max = 119,  mob = "Snowman",               qName = "SnowQuest",           qId = 2, island = "Frozen Village" },
    { min = 120,  max = 149,  mob = "Chief Petty Officer",   qName = "MarineQuest2",        qId = 1, island = "Marine Fortress" },
    { min = 150,  max = 174,  mob = "Sky Bandit",            qName = "SkyQuest",            qId = 1, island = "Skylands" },
    { min = 175,  max = 189,  mob = "Dark Master",           qName = "SkyQuest",            qId = 2, island = "Skylands" },
    { min = 190,  max = 209,  mob = "Prisoner",              qName = "PrisonerQuest",       qId = 1, island = "Prison" },
    { min = 210,  max = 249,  mob = "Dangerous Prisoner",    qName = "PrisonerQuest",       qId = 2, island = "Prison" },
    { min = 250,  max = 274,  mob = "Toga Warrior",          qName = "ColosseumQuest",      qId = 1, island = "Colosseum" },
    { min = 275,  max = 299,  mob = "Gladiator",             qName = "ColosseumQuest",      qId = 2, island = "Colosseum" },
    { min = 300,  max = 324,  mob = "Military Soldier",      qName = "MagmaQuest",          qId = 1, island = "Magma Village" },
    { min = 325,  max = 374,  mob = "Military Spy",          qName = "MagmaQuest",          qId = 2, island = "Magma Village" },
    { min = 375,  max = 399,  mob = "Fishman Warrior",       qName = "FishmanQuest",        qId = 1, island = "Underwater City" },
    { min = 400,  max = 449,  mob = "Fishman Commando",      qName = "FishmanQuest",        qId = 2, island = "Underwater City" },
    { min = 450,  max = 474,  mob = "God's Guard",           qName = "SkyExp1Quest",        qId = 1, island = "Upper Sky 1" },
    { min = 475,  max = 524,  mob = "Shanda",                qName = "SkyExp1Quest",        qId = 2, island = "Upper Sky 1" },
    { min = 525,  max = 549,  mob = "Royal Squad",           qName = "SkyExp2Quest",        qId = 1, island = "Upper Sky 2" },
    { min = 550,  max = 624,  mob = "Royal Soldier",         qName = "SkyExp2Quest",        qId = 2, island = "Upper Sky 2" },
    { min = 625,  max = 649,  mob = "Galley Pirate",         qName = "FountainQuest",       qId = 1, island = "Fountain City" },
    { min = 650,  max = 699,  mob = "Galley Captain",        qName = "FountainQuest",       qId = 2, island = "Fountain City" },

    -- SEA 2
    { min = 700,  max = 724,  mob = "Raider",                qName = "Area1Quest",          qId = 1, island = "Kingdom of Rose" },
    { min = 725,  max = 774,  mob = "Mercenary",             qName = "Area1Quest",          qId = 2, island = "Kingdom of Rose" },
    { min = 775,  max = 799,  mob = "Swan Pirate",           qName = "Area2Quest",          qId = 1, island = "Kingdom of Rose" },
    { min = 800,  max = 874,  mob = "Factory Staff",         qName = "Area2Quest",          qId = 2, island = "Kingdom of Rose" },
    { min = 875,  max = 899,  mob = "Marine Lieutenant",     qName = "MarineQuest3",        qId = 1, island = "Green Zone" },
    { min = 900,  max = 949,  mob = "Marine Captain",        qName = "MarineQuest3",        qId = 2, island = "Green Zone" },
    { min = 950,  max = 974,  mob = "Zombie",                qName = "ZombieQuest",         qId = 1, island = "Graveyard" },
    { min = 975,  max = 999,  mob = "Vampire",               qName = "ZombieQuest",         qId = 2, island = "Graveyard" },
    { min = 1000, max = 1049, mob = "Snow Trooper",          qName = "SnowMountainQuest",   qId = 1, island = "Snow Mountain" },
    { min = 1050, max = 1099, mob = "Winter Warrior",        qName = "SnowMountainQuest",   qId = 2, island = "Snow Mountain" },
    { min = 1100, max = 1124, mob = "Lab Subordinate",       qName = "IceSideQuest",        qId = 1, island = "Hot and Cold" },
    { min = 1125, max = 1174, mob = "Horned Warrior",        qName = "IceSideQuest",        qId = 2, island = "Hot and Cold" },
    { min = 1175, max = 1199, mob = "Magma Ninja",           qName = "FireSideQuest",       qId = 1, island = "Hot and Cold" },
    { min = 1200, max = 1249, mob = "Lava Pirate",           qName = "FireSideQuest",       qId = 2, island = "Hot and Cold" },
    { min = 1250, max = 1274, mob = "Ship Deckhand",         qName = "ShipQuest1",          qId = 1, island = "Cursed Ship" },
    { min = 1275, max = 1299, mob = "Ship Engineer",         qName = "ShipQuest1",          qId = 2, island = "Cursed Ship" },
    { min = 1300, max = 1324, mob = "Ship Steward",          qName = "ShipQuest2",          qId = 1, island = "Cursed Ship" },
    { min = 1325, max = 1349, mob = "Ship Officer",          qName = "ShipQuest2",          qId = 2, island = "Cursed Ship" },
    { min = 1350, max = 1374, mob = "Arctic Warrior",        qName = "FrostQuest",          qId = 1, island = "Ice Castle" },
    { min = 1375, max = 1424, mob = "Snow Lurker",           qName = "FrostQuest",          qId = 2, island = "Ice Castle" },
    { min = 1425, max = 1449, mob = "Sea Soldier",           qName = "ForgottenQuest",      qId = 1, island = "Forgotten Island" },
    { min = 1450, max = 1499, mob = "Water Fighter",         qName = "ForgottenQuest",      qId = 2, island = "Forgotten Island" },

    -- SEA 3
    { min = 1500, max = 1524, mob = "Pirate Millionaire",    qName = "PiratePortQuest",     qId = 1, island = "Port Town" },
    { min = 1525, max = 1574, mob = "Pistol Billionaire",    qName = "PiratePortQuest",     qId = 2, island = "Port Town" },
    { min = 1575, max = 1599, mob = "Dragon Crew Warrior",   qName = "DragonCrewQuest",     qId = 1, island = "Hydra Island" },
    { min = 1600, max = 1624, mob = "Dragon Crew Archer",    qName = "DragonCrewQuest",     qId = 2, island = "Hydra Island" },
    { min = 1625, max = 1649, mob = "Female Islander",       qName = "VenomQuest",          qId = 1, island = "Hydra Island" },
    { min = 1650, max = 1699, mob = "Giant Islander",        qName = "VenomQuest",          qId = 2, island = "Hydra Island" },
    { min = 1700, max = 1724, mob = "Marine Commodore",      qName = "MarineTreeIsland",    qId = 1, island = "Great Tree" },
    { min = 1725, max = 1774, mob = "Marine Rear Admiral",   qName = "MarineTreeIsland",    qId = 2, island = "Great Tree" },
    { min = 1775, max = 1799, mob = "Fishman Raider",        qName = "DeepForestIsland3",   qId = 1, island = "Floating Turtle" },
    { min = 1800, max = 1824, mob = "Fishman Captain",       qName = "DeepForestIsland3",   qId = 2, island = "Floating Turtle" },
    { min = 1825, max = 1849, mob = "Forest Pirate",         qName = "DeepForestIsland",    qId = 1, island = "Floating Turtle" },
    { min = 1850, max = 1899, mob = "Mythological Pirate",   qName = "DeepForestIsland",    qId = 2, island = "Floating Turtle" },
    { min = 1900, max = 1924, mob = "Jungle Pirate",         qName = "DeepForestIsland2",   qId = 1, island = "Floating Turtle" },
    { min = 1925, max = 1974, mob = "Musketeer Pirate",      qName = "DeepForestIsland2",   qId = 2, island = "Floating Turtle" },
    { min = 1975, max = 1999, mob = "Reborn Skeleton",       qName = "HauntedQuest1",       qId = 1, island = "Haunted Castle" },
    { min = 2000, max = 2024, mob = "Living Zombie",         qName = "HauntedQuest1",       qId = 2, island = "Haunted Castle" },
    { min = 2025, max = 2049, mob = "Demonic Soul",          qName = "HauntedQuest2",       qId = 1, island = "Haunted Castle" },
    { min = 2050, max = 2074, mob = "Posessed Mummy",        qName = "HauntedQuest2",       qId = 2, island = "Haunted Castle" },
    { min = 2075, max = 2099, mob = "Peanut Scout",          qName = "NutsIslandQuest",     qId = 1, island = "Peanut Island" },
    { min = 2100, max = 2124, mob = "Peanut President",      qName = "NutsIslandQuest",     qId = 2, island = "Peanut Island" },
    { min = 2125, max = 2149, mob = "Ice Cream Chef",        qName = "IceCreamIslandQuest", qId = 1, island = "Ice Cream Island" },
    { min = 2150, max = 2199, mob = "Ice Cream Commander",   qName = "IceCreamIslandQuest", qId = 2, island = "Ice Cream Island" },
    { min = 2200, max = 2224, mob = "Cookie Crafter",        qName = "CakeQuest1",          qId = 1, island = "Cake Land" },
    { min = 2225, max = 2249, mob = "Cake Guard",            qName = "CakeQuest1",          qId = 2, island = "Cake Land" },
    { min = 2250, max = 2274, mob = "Baking Staff",          qName = "CakeQuest2",          qId = 1, island = "Cake Land" },
    { min = 2275, max = 2299, mob = "Head Baker",            qName = "CakeQuest2",          qId = 2, island = "Cake Land" },
    { min = 2300, max = 2324, mob = "Cocoa Warrior",         qName = "ChocQuest1",          qId = 1, island = "Chocolate Island" },
    { min = 2325, max = 2349, mob = "Chocolate Bar Battler", qName = "ChocQuest1",          qId = 2, island = "Chocolate Island" },
    { min = 2350, max = 2374, mob = "Sweet Thief",           qName = "ChocQuest2",          qId = 1, island = "Chocolate Island" },
    { min = 2375, max = 2399, mob = "Candy Rebel",           qName = "ChocQuest2",          qId = 2, island = "Chocolate Island" },
    { min = 2400, max = 2424, mob = "Candy Pirate",          qName = "CandyQuest1",         qId = 1, island = "Candy Cane Island" },
    { min = 2425, max = 2449, mob = "Snow Demon",            qName = "CandyQuest1",         qId = 2, island = "Candy Cane Island" },
    { min = 2450, max = 2474, mob = "Isle Outlaw",           qName = "TikiQuest1",          qId = 1, island = "Tiki Outpost" },
    { min = 2475, max = 2499, mob = "Island Boy",            qName = "TikiQuest1",          qId = 2, island = "Tiki Outpost" },
    { min = 2500, max = 2524, mob = "Sun-kissed Warrior",    qName = "TikiQuest2",          qId = 1, island = "Tiki Outpost" },
    { min = 2525, max = 2549, mob = "Isle Champion",         qName = "TikiQuest2",          qId = 2, island = "Tiki Outpost" },
    { min = 2550, max = 2574, mob = "Serpent Hunter",        qName = "TikiQuest3",          qId = 1, island = "Tiki Outpost" },
    { min = 2575, max = 2599, mob = "Skull Slayer",          qName = "TikiQuest3",          qId = 2, island = "Tiki Outpost" },
    { min = 2600, max = 2624, mob = "Reef Bandit",           qName = "SubmergedQuest1",     qId = 1, island = "Submerged Island" },
    { min = 2625, max = 2649, mob = "Coral Pirate",          qName = "SubmergedQuest1",     qId = 2, island = "Submerged Island" },
    { min = 2650, max = 2674, mob = "Sea Chanter",           qName = "SubmergedQuest2",     qId = 1, island = "Submerged Island" },
    { min = 2675, max = 2699, mob = "Ocean Prophet",         qName = "SubmergedQuest2",     qId = 2, island = "Submerged Island" },
    { min = 2700, max = 2724, mob = "High Disciple",         qName = "SubmergedQuest3",     qId = 1, island = "Submerged Island" },
    { min = 2725, max = 2749, mob = "Grand Devotee",         qName = "SubmergedQuest3",     qId = 2, island = "Submerged Island" },
    { min = 2750, max = 2774, mob = "Abyssal Warden",        qName = "SubmergedQuest4",     qId = 1, island = "Submerged Island" },
    { min = 2775, max = 2800, mob = "Tide Sovereign",        qName = "SubmergedQuest4",     qId = 2, island = "Submerged Island" },
}

local BOSS_LIST = {
    "rip_indra True Form", "Dough King", "Cake Prince", "Soul Reaper", "Tyrant of the Skies",
    "Darkbeard", "Cursed Captain", "Order", "Don Swan", "Awakened Ice Admiral", "Tide Keeper",
    "Cake Queen", "Beautiful Pirate", "Captain Elephant", "Kilo Admiral", "Island Empress", "Stone",
    "Smoke Admiral", "Fajita", "Jeremy", "Diamond",
    "Cyborg", "Thunder God", "Wysper", "Fishman Lord", "Magma Admiral",
    "Swan", "Chief Warden", "Warden", "Vice Admiral", "Yeti", "Bobby", "The Gorilla King"
}

local ACTIVE_CODES = {
    "KITT_RESET", "Sub2CaptainMaui", "SUB2GAMERROBOT_RESET1", "kittgaming",
    "Sub2Fer999", "Enyu_is_Pro", "Magicbus", "JCWK", "Starcodeheo",
    "Bluxxy", "fudd10_v2", "SUB2GAMERROBOT_EXP1", "Sub2NoobMaster123",
    "Sub2UncleKizaru", "Sub2Daigrock", "Axiore", "TantaiGaming",
    "StrawHatMaine", "Sub2OfficialNoobie", "Fudd10", "Bignews", "TheGreatAce"
}

local LEVEL = {}
for _, q in ipairs(QUEST_DATA) do LEVEL[q.mob] = q.min end
LEVEL["The Gorilla King"] = 25; LEVEL["Bobby"] = 55; LEVEL["Yeti"] = 105
LEVEL["Vice Admiral"] = 130; LEVEL["Warden"] = 220; LEVEL["Chief Warden"] = 230
LEVEL["Swan"] = 240; LEVEL["Magma Admiral"] = 350; LEVEL["Fishman Lord"] = 425
LEVEL["Wysper"] = 500; LEVEL["Thunder God"] = 575; LEVEL["Cyborg"] = 675
LEVEL["Diamond"] = 750; LEVEL["Jeremy"] = 850; LEVEL["Fajita"] = 925
LEVEL["Smoke Admiral"] = 1150; LEVEL["Awakened Ice Admiral"] = 1400; LEVEL["Tide Keeper"] = 1475
LEVEL["Stone"] = 1550; LEVEL["Island Empress"] = 1675; LEVEL["Kilo Admiral"] = 1700
LEVEL["Captain Elephant"] = 1775; LEVEL["Beautiful Pirate"] = 1950; LEVEL["Cake Queen"] = 2175

local ISLAND_DROPDOWN_LIST = {
    "[S1] Starter Island (Lv 1+)",
    "[S1] Jungle (Lv 10+)",
    "[S1] Pirate Village (Lv 30+)",
    "[S1] Desert (Lv 60+)",
    "[S1] Frozen Village (Lv 90+)",
    "[S1] Marine Fortress (Lv 120+)",
    "[S1] Skylands (Lv 150+)",
    "[S1] Prison (Lv 190+)",
    "[S1] Colosseum (Lv 250+)",
    "[S1] Magma Village (Lv 300+)",
    "[S1] Underwater City (Lv 375+)",
    "[S1] Upper Sky 1 (Lv 450+)",
    "[S1] Upper Sky 2 (Lv 525+)",
    "[S1] Fountain City (Lv 625+)",
    "[S2] Kingdom of Rose (Lv 700+)",
    "[S2] Cafe (Safe Zone S2)",
    "[S2] Green Zone (Lv 875+)",
    "[S2] Graveyard (Lv 950+)",
    "[S2] Snow Mountain (Lv 1000+)",
    "[S2] Hot and Cold (Lv 1100+)",
    "[S2] Cursed Ship (Lv 1250+)",
    "[S2] Ice Castle (Lv 1350+)",
    "[S2] Forgotten Island (Lv 1425+)",
    "[S3] Port Town (Lv 1500+)",
    "[S3] Hydra Island (Lv 1575+)",
    "[S3] Great Tree (Lv 1700+)",
    "[S3] Floating Turtle (Lv 1775+)",
    "[S3] Castle on the Sea (Safe Zone S3)",
    "[S3] Haunted Castle (Lv 1975+)",
    "[S3] Peanut Island (Lv 2075+)",
    "[S3] Ice Cream Island (Lv 2125+)",
    "[S3] Cake Land (Lv 2200+)",
    "[S3] Chocolate Island (Lv 2300+)",
    "[S3] Candy Cane Island (Lv 2400+)",
    "[S3] Tiki Outpost (Lv 2450+)",
    "[S3] Submerged Island (Lv 2600-2800)",
}

local SKILL_KEYS = { Enum.KeyCode.Z, Enum.KeyCode.X, Enum.KeyCode.C, Enum.KeyCode.V, Enum.KeyCode.F }
local CurrentTargetPos = nil

-- ================= TOAST NOTIFICATION HIEN DAI =================
local ToastHolder = nil
local function notify(title, text)
    if UNLOADED then return end
    if not ToastHolder then return end
    task.spawn(function()
        local card = Instance.new("Frame")
        card.Size = UDim2.new(1, 0, 0, 54)
        card.BackgroundColor3 = Color3.fromRGB(20, 23, 30)
        card.BackgroundTransparency = 0.06
        card.BorderSizePixel = 0
        card.Parent = ToastHolder

        local c = Instance.new("UICorner", card)
        c.CornerRadius = UDim.new(0, 8)
        local st = Instance.new("UIStroke", card)
        st.Color = Color3.fromRGB(0, 225, 165)
        st.Thickness = 1
        st.Transparency = 0.35

        local bar = Instance.new("Frame", card)
        bar.Size = UDim2.new(0, 3, 1, -12)
        bar.Position = UDim2.new(0, 6, 0, 6)
        bar.BackgroundColor3 = Color3.fromRGB(0, 225, 165)
        bar.BorderSizePixel = 0
        Instance.new("UICorner", bar).CornerRadius = UDim.new(0, 2)

        local tLbl = Instance.new("TextLabel", card)
        tLbl.Size = UDim2.new(1, -22, 0, 18)
        tLbl.Position = UDim2.new(0, 16, 0, 6)
        tLbl.BackgroundTransparency = 1
        tLbl.Text = tostring(title)
        tLbl.Font = Enum.Font.GothamBold
        tLbl.TextSize = 12
        tLbl.TextColor3 = Color3.fromRGB(0, 235, 175)
        tLbl.TextXAlignment = Enum.TextXAlignment.Left
        tLbl.TextTruncate = Enum.TextTruncate.AtEnd

        local bLbl = Instance.new("TextLabel", card)
        bLbl.Size = UDim2.new(1, -22, 0, 24)
        bLbl.Position = UDim2.new(0, 16, 0, 24)
        bLbl.BackgroundTransparency = 1
        bLbl.Text = tostring(text)
        bLbl.Font = Enum.Font.Gotham
        bLbl.TextSize = 11
        bLbl.TextColor3 = Color3.fromRGB(228, 232, 242)
        bLbl.TextXAlignment = Enum.TextXAlignment.Left
        bLbl.TextWrapped = true

        task.wait(3.2)
        if card and card.Parent then
            TweenService:Create(card, TweenInfo.new(0.25), { BackgroundTransparency = 1 }):Play()
            TweenService:Create(tLbl, TweenInfo.new(0.25), { TextTransparency = 1 }):Play()
            TweenService:Create(bLbl, TweenInfo.new(0.25), { TextTransparency = 1 }):Play()
            TweenService:Create(bar, TweenInfo.new(0.25), { BackgroundTransparency = 1 }):Play()
            TweenService:Create(st, TweenInfo.new(0.25), { Transparency = 1 }):Play()
            task.wait(0.28)
            pcall(function() card:Destroy() end)
        end
    end)
end

-- ================= HAM TIEN ICH CO BAN =================
local function getChar()
    local char = LP.Character
    if not char then return nil end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not (hrp and hum) then return nil end
    return char, hrp, hum
end

local function isAlive()
    local _, hrp, hum = getChar()
    return hrp ~= nil and hum ~= nil and hum.Health > 0
end

local function getDataValue(name)
    local d = LP:FindFirstChild("Data")
    local v = d and d:FindFirstChild(name)
    return (v and type(v.Value) == "number") and v.Value or 0
end

local function randomDelay(base)
    if not S.SafeMode then return base end
    return base * (0.92 + math.random() * 0.2)
end

local MobNameCache = setmetatable({}, { __mode = "k" })
local function getCleanLowerMobName(mob)
    local raw = mob.Name
    local entry = MobNameCache[mob]
    if entry and entry.raw == raw then
        return entry.cleanLower
    end
    local clean = raw:gsub("%s*%[.-%]%s*", ""):gsub("%s*%(.-%)%s*", ""):gsub("%s*%d+$", "")
    clean = (clean:gsub("^%s+", "")):gsub("%s+$", "")
    local cleanLower = string.lower(clean)
    MobNameCache[mob] = { raw = raw, cleanLower = cleanLower }
    return cleanLower
end

local function getBestQuestForLevel(lv)
    local chosen = QUEST_DATA[1]
    for _, q in ipairs(QUEST_DATA) do
        if lv >= q.min then chosen = q else break end
    end
    return chosen
end

local function getMoonStatus()
    local phase = Lighting:GetAttribute("MoonPhase")
    if type(phase) == "number" then
        if phase == 5 then return "FULL MOON (5/5)" end
        return "Trang pha " .. tostring(phase) .. "/5"
    end
    local sky = Lighting:FindFirstChildOfClass("Sky")
    if sky and string.find(string.lower(tostring(sky.MoonTextureId)), "9709149431", 1, true) then
        return "FULL MOON!"
    end
    return "Trang thuong"
end

-- ================= DI CHUYEN THONG MINH (SMART TWEEN + STABILIZER) =================
local function ensureStabilizer(hrp, active)
    if not hrp then return end
    local bv = hrp:FindFirstChild("TB_Stabilizer")
    if active then
        if not bv then
            bv = Instance.new("BodyVelocity")
            bv.Name = "TB_Stabilizer"
            bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
            bv.Velocity = Vector3.zero
            bv.Parent = hrp
        end
    else
        if bv then pcall(function() bv:Destroy() end) end
    end
end

local LastTweenTargetPos = nil
local function smartMoveTo(targetCF)
    local _, hrp = getChar()
    if not hrp then return false end
    local dist = (targetCF.Position - hrp.Position).Magnitude

    if not S.SmoothTween or dist <= 45 then
        cancelActiveTween()
        LastTweenTargetPos = nil
        pcall(function()
            hrp.CFrame = targetCF
            hrp.AssemblyLinearVelocity = Vector3.zero
            hrp.AssemblyAngularVelocity = Vector3.zero
        end)
        return true
    end

    ensureStabilizer(hrp, true)

    -- Neu dang bay toi cung 1 muc tieu gan do thi khong huy Tween lien tuc
    if ActiveTween and LastTweenTargetPos and (LastTweenTargetPos - targetCF.Position).Magnitude < 25 then
        return true
    end

    LastTweenTargetPos = targetCF.Position
    local speed = math.clamp(Cfg.TweenSpeed, 150, 380)
    local duration = math.clamp(dist / speed, 0.12, 35)
    cancelActiveTween()
    local ok, tw = pcall(function()
        return TweenService:Create(hrp, TweenInfo.new(duration, Enum.EasingStyle.Linear), { CFrame = targetCF })
    end)
    if ok and tw then
        ActiveTween = tw
        tw:Play()
    end
    return true
end

local function tpTo(pos)
    return smartMoveTo(CFrame.new(pos))
end

local function tpToModel(model)
    if not model then return false end
    local part = model:IsA("BasePart") and model
        or model:FindFirstChild("HumanoidRootPart")
        or model.PrimaryPart
        or model:FindFirstChildWhichIsA("BasePart")
    if not part then return false end
    return tpTo(part.Position + Vector3.new(0, 4, 0))
end

local function tpToIslandByName(islandName)
    -- 1. Uu tien toa do chuan da luu (luon hoat dong du StreamingEnabled)
    local cleanName = islandName:gsub("^%[S%d%]%s*", ""):gsub("%s*%(.-%)%s*$", "")
    if ISLAND_COORDS[cleanName] then
        return tpTo(ISLAND_COORDS[cleanName])
    end
    -- 2. Tim trong _WorldOrigin.Locations
    local target = string.lower(cleanName)
    local wo = workspace:FindFirstChild("_WorldOrigin")
    local locs = wo and wo:FindFirstChild("Locations")
    if locs then
        for _, loc in ipairs(locs:GetChildren()) do
            if string.find(string.lower(loc.Name), target, 1, true) then
                return tpToModel(loc)
            end
        end
    end
    return false
end

-- ================= REMOTES & QUEST / SHOP / RAID =================
local function getComm(name)
    local remotes = ReplicatedStorage:FindFirstChild("Remotes")
    return remotes and remotes:FindFirstChild(name) or nil
end

local function invokeCommF(...)
    local commF = getComm("CommF_")
    if not commF then return false, nil end
    local args = { ... }
    return pcall(function()
        return commF:InvokeServer(unpack(args))
    end)
end

local function hasActiveQuest()
    local pg = LP:FindFirstChild("PlayerGui")
    local mainGui = pg and pg:FindFirstChild("Main")
    local qFrame = mainGui and mainGui:FindFirstChild("Quest")
    return qFrame ~= nil and qFrame.Visible == true
end

local function startQuestSmart(qInfo)
    if not qInfo then return false end
    -- Bay toi dao cua Quest neu dang o qua xa de server cho phep nhan Quest
    local _, hrp = getChar()
    if hrp and qInfo.island and ISLAND_COORDS[qInfo.island] then
        local islandPos = ISLAND_COORDS[qInfo.island]
        if (hrp.Position - islandPos).Magnitude > 1800 then
            tpTo(islandPos)
            return false
        end
    end
    return invokeCommF("StartQuest", qInfo.qName, qInfo.qId or 1)
end

local function addPoint(stat)
    return invokeCommF("AddPoint", stat, 1)
end

local function buyRandomFruit()
    return invokeCommF("Cousin", "Buy")
end

local function storeAllFruits()
    local stored = 0
    local function tryStoreContainer(container)
        if not container then return end
        for _, item in ipairs(container:GetChildren()) do
            if item:IsA("Tool") and string.find(string.lower(item.Name), "fruit", 1, true) then
                local fruitId = item:GetAttribute("OriginalName") or item.Name
                local ok, res = invokeCommF("StoreFruit", fruitId, item)
                if ok and res ~= false then stored += 1 end
            end
        end
    end
    tryStoreContainer(LP:FindFirstChild("Backpack"))
    tryStoreContainer(LP.Character)
    return stored
end

local function tradeFruitForRaidChip()
    local bp = LP:FindFirstChild("Backpack")
    if not bp then return false end
    for _, item in ipairs(bp:GetChildren()) do
        if item:IsA("Tool") and string.find(string.lower(item.Name), "fruit", 1, true) then
            local fruitId = item:GetAttribute("OriginalName") or item.Name
            local ok, res = invokeCommF("RaidsNpc", "Trade", fruitId)
            if ok and res then return true end
        end
    end
    return false
end

local function buyRandomBone()
    return invokeCommF("Bones", "Buy", 1, 1)
end

local function checkBoneCount()
    local ok, count = invokeCommF("Bones", "Check")
    if ok and type(count) == "number" then return count end
    return nil
end

local function checkCakeCount()
    local ok, res = invokeCommF("CakePrinceSpawner")
    return ok and tostring(res) or "?"
end

local function redeemAllCodes()
    local redeemRemote = getComm("Redeem")
    if not redeemRemote then
        notify("ThanhBill Codes", "Khong tim thay Remote nhap Code")
        return
    end
    task.spawn(function()
        notify("ThanhBill Codes", "Dang tu dong nhap " .. #ACTIVE_CODES .. " ma Code...")
        for _, code in ipairs(ACTIVE_CODES) do
            if UNLOADED then break end
            pcall(function() redeemRemote:InvokeServer(code) end)
            task.wait(0.35)
        end
        notify("ThanhBill Codes", "Da nhap xong toan bo danh sach Code!")
    end)
end

-- ================= SERVER HOP THONG MINH =================
local function serverHop(preferLowPlayer)
    local req = (syn and syn.request) or (http and http.request) or http_request or request
    if not req then
        notify("ThanhBill Hop", "Executor khong ho tro http -> Rejoin")
        TeleportService:Teleport(game.PlaceId, LP)
        return
    end
    task.spawn(function()
        notify("ThanhBill Hop", "Dang quet server phu hop...")
        local order = preferLowPlayer and "Asc" or "Desc"
        local url = string.format("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=%s&limit=100", game.PlaceId, order)
        local ok, resp = pcall(req, { Url = url, Method = "GET" })
        if ok and resp and resp.Body then
            local parseOk, data = pcall(function() return HttpService:JSONDecode(resp.Body) end)
            if parseOk and data and type(data.data) == "table" then
                local candidates = {}
                for _, srv in ipairs(data.data) do
                    if srv.id ~= game.JobId and type(srv.playing) == "number" and type(srv.maxPlayers) == "number" then
                        if srv.playing < srv.maxPlayers - 1 and srv.playing >= 2 then
                            candidates[#candidates + 1] = srv.id
                        end
                    end
                end
                if #candidates > 0 then
                    local chosen = candidates[math.random(1, #candidates)]
                    notify("ThanhBill Hop", "Dang chuyen sang server moi...")
                    TeleportService:TeleportToPlaceInstance(game.PlaceId, chosen, LP)
                    return
                end
            end
        end
        TeleportService:Teleport(game.PlaceId, LP)
    end)
end

-- ================= QUET QUAI & CHON MUC TIEU =================
local MobCache = {}
local LastMobScan = 0

local function mobLevelOf(mob)
    local attrLv = mob:GetAttribute("Level")
    if type(attrLv) == "number" then return attrLv end
    local hum = mob:FindFirstChildOfClass("Humanoid")
    if hum then
        local hLv = hum:GetAttribute("Level")
        if type(hLv) == "number" then return hLv end
    end
    local parsedLv = string.match(mob.Name, "[Ll][Vv]%.?%s*(%d+)")
    if parsedLv then return tonumber(parsedLv) end
    local clean = mob.Name:gsub("%s*%[.-%]%s*", ""):gsub("%s*%(.-%)%s*", ""):gsub("%s*%d+$", "")
    clean = (clean:gsub("^%s+", "")):gsub("%s+$", "")
    return LEVEL[clean]
end

local function validMob(mob)
    if not mob or not mob:IsA("Model") or mob == LP.Character then return false end
    if Players:GetPlayerFromCharacter(mob) then return false end
    if IGNORE_NAMES[mob.Name] then return false end
    local low = string.lower(mob.Name)
    if string.find(low, "npc", 1, true) or string.find(low, "chest", 1, true) then return false end
    local hum = mob:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return false end
    return mob:FindFirstChild("HumanoidRootPart") ~= nil
end

local function scanMobs(force)
    local now = os.clock()
    if not force and (now - LastMobScan) < 0.25 then return MobCache end
    LastMobScan = now

    local list = {}
    local enemiesFolder = workspace:FindFirstChild("Enemies")
    if enemiesFolder then
        for _, obj in ipairs(enemiesFolder:GetChildren()) do
            if validMob(obj) then list[#list + 1] = obj end
        end
    end
    local seaBeasts = workspace:FindFirstChild("SeaBeasts")
    if seaBeasts then
        for _, obj in ipairs(seaBeasts:GetChildren()) do
            if validMob(obj) then list[#list + 1] = obj end
        end
    end
    if #list == 0 then
        for _, obj in ipairs(workspace:GetChildren()) do
            if validMob(obj) then list[#list + 1] = obj end
        end
    end
    MobCache = list
    return list
end

local function getTargetMob(range)
    local _, hrp = getChar()
    if not hrp then return nil end
    local myPos = hrp.Position
    local plv = getDataValue("Level")
    local mobs = scanMobs(false)

    local targetQuestMob = nil
    if S.FarmLevel and plv > 0 then
        local qInfo = getBestQuestForLevel(plv)
        if qInfo then targetQuestMob = string.lower(qInfo.mob) end
    end

    local bossLower = (S.BossFarm and Cfg.SelectedBoss ~= "") and string.lower(Cfg.SelectedBoss) or nil
    local best, bestD = nil, range
    local hasWhite = next(Whitelist) ~= nil

    for _, mob in ipairs(mobs) do
        if mob.Parent then
            local mr = mob:FindFirstChild("HumanoidRootPart")
            local hum = mob:FindFirstChildOfClass("Humanoid")
            if mr and hum and hum.Health > 0 then
                local d = (mr.Position - myPos).Magnitude
                if d <= range then
                    local cleanLower = getCleanLowerMobName(mob)
                    local matchMode = false

                    if S.RaidKillAura or S.FullAutoRaid then
                        matchMode = true
                    elseif S.BoneFarm then
                        matchMode = (BONE_MOBS[cleanLower] == true)
                    elseif S.CakeFarm then
                        matchMode = (CAKE_MOBS[cleanLower] == true)
                    elseif S.EliteFarm then
                        matchMode = string.find(cleanLower, "diablo", 1, true) ~= nil
                            or string.find(cleanLower, "deandre", 1, true) ~= nil
                            or string.find(cleanLower, "urban", 1, true) ~= nil
                    elseif bossLower then
                        matchMode = string.find(cleanLower, bossLower, 1, true) ~= nil
                    elseif S.SeaBeastFarm or S.AutoSeaHunt then
                        matchMode = (SEA_MOBS[cleanLower] == true)
                    elseif S.FarmLevel and targetQuestMob then
                        matchMode = (cleanLower == targetQuestMob)
                    elseif hasWhite then
                        local low = string.lower(mob.Name)
                        matchMode = (Whitelist[low] == true) or (Whitelist[cleanLower] == true)
                    elseif S.FarmNearest then
                        local lv = mobLevelOf(mob)
                        matchMode = not (plv > 0 and lv) or (lv <= plv + Cfg.LevelGap)
                    end

                    if matchMode and d < bestD then
                        best, bestD = mob, d
                    end
                end
            end
        end
    end

    return best
end

-- ================= DUAL-ENGINE FAST ATTACK & COMBAT =================
local LastAttack = 0
local LastSkill  = 0
local LastHaki   = 0
local LastEquip  = 0

local NetFolder = nil
local RegAttackRemote = nil
local RegHitRemote = nil
local CombatController = nil
local CombatResolved = false

local function resolveCombatRemotes()
    if not (RegAttackRemote and RegAttackRemote.Parent and RegHitRemote and RegHitRemote.Parent) then
        pcall(function()
            local mods = ReplicatedStorage:FindFirstChild("Modules")
            local net = mods and mods:FindFirstChild("Net")
            if net then
                NetFolder = net
                RegAttackRemote = net:FindFirstChild("RE/RegisterAttack")
                RegHitRemote = net:FindFirstChild("RE/RegisterHit")
            end
        end)
    end
    if not CombatResolved then
        CombatResolved = true
        pcall(function()
            local ps = LP:FindFirstChild("PlayerScripts")
            local cfMod = ps and ps:FindFirstChild("CombatFramework")
            if cfMod and debug and debug.getupvalues then
                local cf = require(cfMod)
                local up = debug.getupvalues(cf)[2]
                if type(up) == "table" then
                    CombatController = up
                end
            end
        end)
    end
end

local function fastClickAttack()
    if os.clock() - LastAttack < randomDelay(Cfg.AttackCd) then return end
    LastAttack = os.clock()
    local char, hrp = getChar()
    if not (char and hrp) then return end

    -- Dam bao dang cam vu khi tren tay truoc khi danh
    local tool = char:FindFirstChildOfClass("Tool")
    if not tool and S.AutoEquip then
        equipWeaponByTip(Cfg.WeaponType, nil)
        tool = char:FindFirstChildOfClass("Tool")
    end

    resolveCombatRemotes()

    -- Engine 1: Net Packet Hit truc tiep (khong dung chuot -> khong click loan UI)
    if RegAttackRemote and RegHitRemote then
        local targets = {}
        local primaryPart = nil
        for _, mob in ipairs(scanMobs(false)) do
            if mob.Parent then
                local mr = mob:FindFirstChild("HumanoidRootPart")
                local hum = mob:FindFirstChildOfClass("Humanoid")
                if mr and hum and hum.Health > 0 and (mr.Position - hrp.Position).Magnitude <= 65 then
                    if not primaryPart then primaryPart = mr end
                    targets[#targets + 1] = { mob, mr }
                end
            end
        end
        if primaryPart and #targets > 0 then
            pcall(function()
                RegAttackRemote:FireServer(0)
                RegHitRemote:FireServer(primaryPart, targets)
            end)
        end
    end

    -- Engine 2: CombatFramework activeController (kich hoat chuan nhip danh Sword/Melee)
    if CombatController and CombatController.activeController then
        pcall(function()
            local ac = CombatController.activeController
            ac.timeToNextAttack = 0
            ac.hitboxMagnitude = 65
            if ac.attack then ac:attack() end
        end)
    end

    -- Engine 3: Tool Activate truc tiep (an toan tuyet doi cho UI)
    if tool then
        pcall(function() tool:Activate() end)
    end
end

local function sendKeyUniversal(keyCode)
    if VirtualInputManager then
        local ok = pcall(function()
            VirtualInputManager:SendKeyEvent(true, keyCode, false, game)
            task.wait(0.025)
            VirtualInputManager:SendKeyEvent(false, keyCode, false, game)
        end)
        if ok then return true end
    end
    if keypress and keyrelease then
        return pcall(function()
            keypress(keyCode.Value)
            task.wait(0.025)
            keyrelease(keyCode.Value)
        end)
    end
    return false
end

local function castSkills()
    if os.clock() - LastSkill < randomDelay(Cfg.SkillCd) then return end
    LastSkill = os.clock()
    local char, hrp = getChar()
    if not (char and hrp) then return end

    if S.SilentAimSkill and CurrentTargetPos then
        pcall(function()
            hrp.CFrame = CFrame.new(hrp.Position, CurrentTargetPos)
        end)
    end

    local key = SKILL_KEYS[math.random(1, #SKILL_KEYS)]
    if not sendKeyUniversal(key) then
        local tool = char:FindFirstChildOfClass("Tool")
        if tool then pcall(function() tool:Activate() end) end
    end
end

local function ensureBusoHaki()
    if os.clock() - LastHaki < 4.5 then return end
    LastHaki = os.clock()
    local char = LP.Character
    if not char then return end
    if not char:FindFirstChild("HasBuso") then
        invokeCommF("Buso")
    end
    if S.AutoKen then
        local commE = getComm("CommE_")
        if commE then pcall(function() commE:FireServer("Ken", true) end) end
    end
end

-- ================= AUTO SEA HUNT =================
local function findMyBoat()
    local boats = workspace:FindFirstChild("Boats")
    if not boats then return nil end
    for _, b in ipairs(boats:GetChildren()) do
        local owner = b:FindFirstChild("Owner")
        if owner and tostring(owner.Value) == LP.Name then
            return b
        end
    end
    return nil
end

local function autoSeaHuntStep()
    local char, hrp, hum = getChar()
    if not (char and hrp and hum) then return end

    local seaMob = getTargetMob(4500)
    if seaMob then
        if hum.Sit then hum.Sit = false end
        positionNearMob(seaMob, hrp)
        if S.AutoEquip then equipWeaponByTip(Cfg.WeaponType, seaMob) end
        if S.FastAttack then fastClickAttack() end
        if S.AutoSkill then castSkills() end
        return
    end

    local boat = findMyBoat()
    if not boat then
        invokeCommF("BuyBoat", Cfg.BoatType)
        return
    end

    local seat = boat:FindFirstChildWhichIsA("VehicleSeat", true)
    if seat then
        if not hum.Sit or hum.SeatPart ~= seat then
            tpTo(seat.Position + Vector3.new(0, 3, 0))
        else
            pcall(function()
                local look = seat.CFrame.LookVector
                local flatDir = Vector3.new(look.X, 0, look.Z)
                if flatDir.Magnitude < 0.1 then flatDir = Vector3.new(0, 0, -1) end
                seat.AssemblyLinearVelocity = flatDir.Unit * Cfg.BoatSpeed
            end)
        end
    end
end

-- ================= ENDGAME PUZZLE SOLVERS =================
local LastPuzzleTick = 0
local function puzzleStep()
    if os.clock() - LastPuzzleTick < 1.0 then return end
    LastPuzzleTick = os.clock()
    local _, hrp = getChar()
    if not hrp then return end

    if S.AutoBlueGear then
        for _, obj in ipairs(workspace:GetDescendants()) do
            local low = string.lower(obj.Name)
            if (low == "gear" or low == "bluegear") and obj:IsA("BasePart") and obj.Transparency < 1 then
                tpTo(obj.Position + Vector3.new(0, 2, 0))
                if firetouchinterest then
                    pcall(function()
                        firetouchinterest(hrp, obj, 0)
                        task.wait(0.05)
                        firetouchinterest(hrp, obj, 1)
                    end)
                end
                notify("ThanhBill Puzzle", "Da phat hien va TP toi Blue Gear!")
                return
            end
        end
        local cam = workspace.CurrentCamera
        local moonDir = Lighting:GetMoonDirection()
        if cam and moonDir then
            pcall(function()
                cam.CFrame = CFrame.new(cam.CFrame.Position, cam.CFrame.Position + moonDir * 100)
            end)
        end
        local commE = getComm("CommE_")
        if commE then pcall(function() commE:FireServer("ActivateAbility") end) end
    end

    if S.AutoSoulGuitar then
        invokeCommF("gravestoneEvent", 2)
        invokeCommF("gravestoneEvent", 2, true)
        local ok, res = invokeCommF("soulGuitarBuy", true)
        if ok and res == true then
            invokeCommF("soulGuitarBuy")
            notify("ThanhBill Puzzle", "Da hoan thanh va mua Soul Guitar!")
            S.AutoSoulGuitar = false
        end
    end
end

-- ================= FULL AUTO RAID LOOP =================
local LastRaidTick = 0
local function fullAutoRaidStep()
    if not S.FullAutoRaid or not isAlive() then return end
    local _, hrp = getChar()
    if not hrp then return end

    local wo = workspace:FindFirstChild("_WorldOrigin")
    local locs = wo and wo:FindFirstChild("Locations")
    local inRaid = false
    if locs then
        for i = 5, 1, -1 do
            local isl = locs:FindFirstChild("Island " .. i)
            if isl then
                inRaid = true
                local mob = getTargetMob(1500)
                if not mob and (os.clock() - LastRaidTick) > 1.2 then
                    LastRaidTick = os.clock()
                    tpToModel(isl)
                end
                break
            end
        end
    end

    if inRaid then
        invokeCommF("Awakener", "Awaken")
    else
        if (os.clock() - LastRaidTick) > 2.5 then
            LastRaidTick = os.clock()
            local ok, res = invokeCommF("RaidsNpc", "Select", Cfg.RaidChip)
            if (not ok or not res) and S.UseFruitForChip then
                tradeFruitForRaidChip()
                invokeCommF("RaidsNpc", "Select", Cfg.RaidChip)
            end
        end
    end
end

-- ================= FLY =================
local flyConn, flyBV, flyBG
local function stopFly()
    if flyConn then pcall(function() flyConn:Disconnect() end) flyConn = nil end
    if flyBV then pcall(function() flyBV:Destroy() end) flyBV = nil end
    if flyBG then pcall(function() flyBG:Destroy() end) flyBG = nil end
    local _, _, hum = getChar()
    if hum then pcall(function() hum.PlatformStand = false end) end
end

local function startFly()
    stopFly()
    local _, hrp, hum = getChar()
    if not (hrp and hum) then return end
    pcall(function() hum.PlatformStand = true end)

    flyBV = Instance.new("BodyVelocity")
    flyBV.Name = "TB_Fly"
    flyBV.MaxForce = Vector3.new(1e5, 1e5, 1e5)
    flyBV.Velocity = Vector3.zero
    flyBV.Parent = hrp

    flyBG = Instance.new("BodyGyro")
    flyBG.Name = "TB_Gyro"
    flyBG.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
    flyBG.P = 1200
    flyBG.D = 60
    flyBG.Parent = hrp

    flyConn = RunService.Heartbeat:Connect(function()
        if UNLOADED or not S.Fly then stopFly() return end
        local _, root = getChar()
        local cam = workspace.CurrentCamera
        if not (root and cam) then return end
        local move = Vector3.zero
        if UIS:IsKeyDown(Enum.KeyCode.W) then move += cam.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.S) then move -= cam.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.D) then move += cam.CFrame.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.A) then move -= cam.CFrame.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.Space) then move += Vector3.yAxis end
        if UIS:IsKeyDown(Enum.KeyCode.LeftShift) then move -= Vector3.yAxis end
        flyBV.Velocity = move.Magnitude > 0 and (move.Unit * Cfg.FlySpeed) or Vector3.zero
        flyBG.CFrame = cam.CFrame
    end)
    addConn(flyConn)
end

-- ================= ESP BILLBOARD (KHONG GIOI HAN 31 HIGHLIGHT) =================
local EspObjs = {}
local function applyESP(obj, labelText, color, kind, useHighlight)
    if not obj or not obj.Parent then return end
    local part = obj:IsA("BasePart") and obj or obj:FindFirstChild("HumanoidRootPart") or obj:FindFirstChildWhichIsA("BasePart")
    if not part then return end

    local entry = EspObjs[obj]
    if entry and entry.bb and entry.bb.Parent then
        local _, hrp = getChar()
        if hrp and entry.txt then
            local dist = math.floor((part.Position - hrp.Position).Magnitude)
            entry.txt.Text = string.format("%s [%dm]", labelText, dist)
        end
        return
    end

    local bb = Instance.new("BillboardGui")
    bb.Name = "TB_ESP_BB"
    bb.Adornee = part
    bb.Size = UDim2.new(0, 140, 0, 26)
    bb.StudsOffset = Vector3.new(0, 2.8, 0)
    bb.AlwaysOnTop = true
    bb.Parent = part

    local txt = Instance.new("TextLabel", bb)
    txt.Size = UDim2.new(1, 0, 1, 0)
    txt.BackgroundTransparency = 1
    txt.Text = labelText
    txt.Font = Enum.Font.GothamBold
    txt.TextSize = 11
    txt.TextColor3 = color
    txt.TextStrokeTransparency = 0.35

    local hl = nil
    if useHighlight then
        hl = Instance.new("Highlight")
        hl.Name = "TB_ESP_HL"
        hl.FillColor = color
        hl.OutlineColor = Color3.fromRGB(255, 255, 255)
        hl.FillTransparency = 0.55
        hl.OutlineTransparency = 0.15
        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        hl.Parent = obj
    end

    EspObjs[obj] = { bb = bb, txt = txt, hl = hl, kind = kind }
end

local function clearESP(kind)
    for obj, entry in pairs(EspObjs) do
        if not kind or (entry and entry.kind == kind) then
            if entry and entry.bb then pcall(function() entry.bb:Destroy() end) end
            if entry and entry.hl then pcall(function() entry.hl:Destroy() end) end
            EspObjs[obj] = nil
        end
    end
end

local function pruneInvalidESP()
    for obj, entry in pairs(EspObjs) do
        if not obj or not obj.Parent or not entry or not entry.bb or not entry.bb.Parent then
            if entry and entry.bb then pcall(function() entry.bb:Destroy() end) end
            if entry and entry.hl then pcall(function() entry.hl:Destroy() end) end
            EspObjs[obj] = nil
        end
    end
end

-- ================= CHEST & FRUIT (QUET CHUAN CHESTMODELS + MAP) =================
local ChestCooldown, ChestCache, LastChestScan = {}, {}, 0
local function findChests(force)
    local now = os.clock()
    if not force and (now - LastChestScan) < 0.9 then return ChestCache end
    LastChestScan = now
    local out = {}
    local function scanContainer(container)
        if not container then return end
        for _, obj in ipairs(container:GetDescendants()) do
            local low = string.lower(obj.Name)
            if string.find(low, "chest", 1, true) and not string.find(low, "esp", 1, true) then
                local part = obj:IsA("BasePart") and obj or obj:FindFirstChildWhichIsA("BasePart")
                if part and part.Transparency < 1 then
                    out[#out + 1] = { obj = obj, part = part }
                end
            end
        end
    end
    scanContainer(workspace:FindFirstChild("ChestModels"))
    if #out == 0 then
        for _, obj in ipairs(workspace:GetChildren()) do
            local low = string.lower(obj.Name)
            if string.find(low, "chest", 1, true) then
                local part = obj:IsA("BasePart") and obj or obj:FindFirstChildWhichIsA("BasePart")
                if part and part.Transparency < 1 then
                    out[#out + 1] = { obj = obj, part = part }
                end
            end
        end
    end
    ChestCache = out
    return out
end

local function chestTick()
    if not isAlive() then return end
    local _, hrp = getChar()
    if not hrp then return end
    local now = os.clock()
    local best, bestD = nil, Cfg.ChestRange
    for _, c in ipairs(findChests(false)) do
        if c.part and c.part.Parent and c.part.Transparency < 1 and (ChestCooldown[c.part] or 0) < now then
            local d = (c.part.Position - hrp.Position).Magnitude
            if d < bestD then best, bestD = c, d end
        end
    end
    if best then
        smartMoveTo(CFrame.new(best.part.Position + Vector3.new(0, 2.5, 0)))
        if (best.part.Position - hrp.Position).Magnitude <= 25 then
            local prompt = best.obj:FindFirstChildWhichIsA("ProximityPrompt", true)
            if prompt and fireproximityprompt then pcall(fireproximityprompt, prompt, 0) end
            if firetouchinterest then
                pcall(function()
                    firetouchinterest(hrp, best.part, 0)
                    task.wait(0.03)
                    firetouchinterest(hrp, best.part, 1)
                end)
            end
            ChestCooldown[best.part] = now + 15
        end
    end
end

local SeenFruit, FruitCache, LastFruitScan = {}, {}, 0
local function isFruitTool(obj)
    if not obj or not obj:IsA("Tool") then return false end
    local low = string.lower(obj.Name)
    return (string.find(low, "fruit", 1, true) ~= nil) and (obj:FindFirstChild("Handle") ~= nil)
end

local function httpPost(url, body)
    local req = (syn and syn.request) or (http and http.request) or http_request or request
    if not req or type(url) ~= "string" or url == "" then return false end
    return pcall(req, {
        Url = url,
        Method = "POST",
        Headers = { ["Content-Type"] = "application/json" },
        Body = body,
    })
end

local function handleDetectedFruit(fruit)
    if SeenFruit[fruit] or not fruit or not fruit.Parent then return end
    SeenFruit[fruit] = true
    local handle = fruit:FindFirstChild("Handle")
    local pos = handle and tostring(handle.Position) or "?"
    notify("FRUIT SNIPER", fruit.Name .. " xuat hien trong server!")
    if Cfg.Webhook ~= "" then
        task.spawn(function()
            httpPost(Cfg.Webhook, HttpService:JSONEncode({
                username = "ThanhBill Fruit Sniper",
                content = "**" .. fruit.Name .. "**\n`" .. pos .. "`",
            }))
        end)
    end
    if S.FruitAutoTp then tpToModel(fruit) end
end

local function findFruits(force)
    local now = os.clock()
    if not force and (now - LastFruitScan) < 1.2 then return FruitCache end
    LastFruitScan = now
    local out = {}
    for _, obj in ipairs(workspace:GetChildren()) do
        if isFruitTool(obj) then out[#out + 1] = obj end
    end
    if #out == 0 then
        for _, obj in ipairs(workspace:GetDescendants()) do
            if #out >= 40 then break end
            if isFruitTool(obj) then out[#out + 1] = obj end
        end
    end
    FruitCache = out
    return out
end

local function fruitTick()
    local fruits = findFruits(false)
    if #fruits == 0 then return end
    local alive = {}
    for _, fruit in ipairs(fruits) do
        alive[fruit] = true
        handleDetectedFruit(fruit)
    end
    for obj in pairs(SeenFruit) do
        if not alive[obj] then SeenFruit[obj] = nil end
    end
end

-- ================= ANTI-AFK / REJOIN / FPS / SECURITY =================
local function setupAntiAfk()
    addConn(LP.Idled:Connect(function()
        if not S.AntiAfk or UNLOADED then return end
        local cam = workspace.CurrentCamera
        pcall(function()
            VirtualUser:CaptureController()
            VirtualUser:Button2Down(Vector2.zero, cam and cam.CFrame or CFrame.new())
            task.wait(0.8)
            VirtualUser:Button2Up(Vector2.zero, cam and cam.CFrame or CFrame.new())
        end)
    end))
end

local function tryRejoin()
    local ok = pcall(function()
        TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LP)
    end)
    if not ok then pcall(function() TeleportService:Teleport(game.PlaceId, LP) end) end
end

local function setFpsBoost(on)
    pcall(function()
        Lighting.GlobalShadows = not on
        Lighting.FogEnd = on and 450 or 100000
        if settings and settings().Rendering then
            settings().Rendering.QualityLevel = on and Enum.QualityLevel.Level01 or Enum.QualityLevel.Level10
        end
    end)
end

local Spots, SpotCount, SPOT_FILE = {}, 0, "ThanhBill_Spots.json"
local function recountSpots() local n = 0; for _ in pairs(Spots) do n += 1 end; SpotCount = n end
local function saveSpots() if writefile then pcall(function() writefile(SPOT_FILE, HttpService:JSONEncode(Spots)) end) end end
local function loadSpots()
    if isfile and readfile then
        pcall(function()
            if isfile(SPOT_FILE) then
                local d = HttpService:JSONDecode(readfile(SPOT_FILE))
                if type(d) == "table" then Spots = d; recountSpots() end
            end
        end)
    end
end
loadSpots()

local SEC_FILE = "ThanhBill_Security.json"
local Sec = { PinHash = "", Salt = "", UserIds = {} }
local function hashStr(s)
    local h = 5381
    for i = 1, #s do h = (h * 33 + string.byte(s, i)) % 2147483647 end
    return tostring(h)
end
local function saveSec() if writefile then pcall(function() writefile(SEC_FILE, HttpService:JSONEncode(Sec)) end) end end
local function loadSec()
    if isfile and readfile then
        pcall(function()
            if isfile(SEC_FILE) then
                local d = HttpService:JSONDecode(readfile(SEC_FILE))
                if type(d) == "table" then
                    Sec.PinHash = type(d.PinHash) == "string" and d.PinHash or ""
                    Sec.Salt = type(d.Salt) == "string" and d.Salt or ""
                    Sec.UserIds = type(d.UserIds) == "table" and d.UserIds or {}
                end
            end
        end)
    end
end
loadSec()
local function checkPin(pin) return Sec.PinHash == "" or hashStr(pin .. Sec.Salt) == Sec.PinHash end
local function setPin(pin)
    Sec.Salt = tostring(math.random(100000, 999999)) .. tostring(os.time and os.time() or 0)
    Sec.PinHash = hashStr(pin .. Sec.Salt)
    saveSec()
end
local function userIdAllowed()
    if #Sec.UserIds == 0 then return true end
    for _, id in ipairs(Sec.UserIds) do if tonumber(id) == LP.UserId then return true end end
    return false
end

-- ================= HE THONG GIAO DIEN SIDEBAR HIEN DAI =================
local COL = {
    bg        = Color3.fromRGB(13, 15, 20),
    sidebar   = Color3.fromRGB(17, 20, 27),
    card      = Color3.fromRGB(23, 27, 36),
    cardHover = Color3.fromRGB(29, 34, 46),
    inputBg   = Color3.fromRGB(15, 18, 24),
    stroke    = Color3.fromRGB(42, 48, 64),
    accent    = Color3.fromRGB(0, 225, 165),
    accentDim = Color3.fromRGB(0, 140, 105),
    red       = Color3.fromRGB(235, 75, 85),
    text      = Color3.fromRGB(242, 245, 252),
    sub       = Color3.fromRGB(145, 154, 174),
}

local OrderN = 0
local function nextOrder() OrderN += 1; return OrderN end

local GUI, Main, Content, Sidebar, HeaderTitle, StatusPill, StatusDot, FloatBtn
local CloseBtn, LockBtn, MinBtn
local TabButtons, TabPages = {}, {}
local Minimized = false
local Gate, LockedMini

local function mk(class, props, parent)
    local inst = Instance.new(class)
    for k, v in pairs(props or {}) do inst[k] = v end
    inst.Parent = parent
    return inst
end

local function guiParent()
    if gethui then local ok, h = pcall(gethui); if ok and h then return h end end
    local ok, cg = pcall(function() return game:GetService("CoreGui") end)
    return (ok and cg) or LP:WaitForChild("PlayerGui")
end

local function corner(inst, r) mk("UICorner", { CornerRadius = UDim.new(0, r or 8) }, inst) end
local function stroke(inst, col, thick, trans)
    return mk("UIStroke", {
        Color = col or COL.stroke,
        Thickness = thick or 1,
        Transparency = trans or 0.35,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
    }, inst)
end

local function addSectionLabel(parent, text)
    local wrap = mk("Frame", {
        Size = UDim2.new(1, 0, 0, 24),
        BackgroundTransparency = 1,
        LayoutOrder = nextOrder(),
    }, parent)
    mk("TextLabel", {
        Size = UDim2.new(1, 0, 1, 0),
        Position = UDim2.new(0, 2, 0, 2),
        BackgroundTransparency = 1,
        Text = string.upper(text),
        Font = Enum.Font.GothamBold,
        TextSize = 11,
        TextColor3 = COL.accent,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, wrap)
end

local function addToggle(parent, text, default, callback)
    local row = mk("TextButton", {
        Size = UDim2.new(1, 0, 0, 34),
        BackgroundColor3 = COL.card,
        AutoButtonColor = false,
        Text = "",
        TextSize = 0,
        LayoutOrder = nextOrder(),
    }, parent)
    corner(row, 8)
    local rowStroke = stroke(row, COL.stroke, 1, 0.45)

    mk("TextLabel", {
        Size = UDim2.new(1, -68, 1, 0),
        Position = UDim2.new(0, 12, 0, 0),
        BackgroundTransparency = 1,
        Text = text,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
        TextColor3 = COL.text,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, row)

    local state = default == true
    local pill = mk("Frame", {
        Size = UDim2.new(0, 44, 0, 22),
        Position = UDim2.new(1, -54, 0.5, -11),
        BackgroundColor3 = state and COL.accentDim or COL.inputBg,
    }, row)
    corner(pill, 11)
    stroke(pill, state and COL.accent or COL.stroke, 1, 0.25)

    local knob = mk("Frame", {
        Size = UDim2.new(0, 16, 0, 16),
        Position = state and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8),
        BackgroundColor3 = state and Color3.fromRGB(255, 255, 255) or COL.sub,
    }, pill)
    corner(knob, 8)

    local function render()
        TweenService:Create(knob, TweenInfo.new(0.14, Enum.EasingStyle.Quad), {
            Position = state and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8),
            BackgroundColor3 = state and Color3.fromRGB(255, 255, 255) or COL.sub,
        }):Play()
        TweenService:Create(pill, TweenInfo.new(0.14), {
            BackgroundColor3 = state and COL.accentDim or COL.inputBg,
        }):Play()
        rowStroke.Color = state and COL.accent or COL.stroke
        rowStroke.Transparency = state and 0.35 or 0.55
    end

    row.MouseEnter:Connect(function() row.BackgroundColor3 = COL.cardHover end)
    row.MouseLeave:Connect(function() row.BackgroundColor3 = COL.card end)

    row.MouseButton1Click:Connect(function()
        state = not state
        render()
        if callback then pcall(callback, state) end
        saveConfig()
    end)

    return {
        Set = function(v) state = v == true; render(); if callback then pcall(callback, state) end end,
        Get = function() return state end,
    }
end

local function addSlider(parent, labelText, minVal, maxVal, defaultVal, decimals, callback)
    local card = mk("Frame", {
        Size = UDim2.new(1, 0, 0, 48),
        BackgroundColor3 = COL.card,
        LayoutOrder = nextOrder(),
    }, parent)
    corner(card, 8)
    stroke(card, COL.stroke, 1, 0.45)

    mk("TextLabel", {
        Size = UDim2.new(1, -86, 0, 22),
        Position = UDim2.new(0, 12, 0, 4),
        BackgroundTransparency = 1,
        Text = labelText,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
        TextColor3 = COL.text,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, card)

    local valBox = mk("TextBox", {
        Size = UDim2.new(0, 64, 0, 20),
        Position = UDim2.new(1, -74, 0, 5),
        BackgroundColor3 = COL.inputBg,
        Text = tostring(defaultVal),
        Font = Enum.Font.GothamBold,
        TextSize = 11,
        TextColor3 = COL.accent,
        ClearTextOnFocus = false,
    }, card)
    corner(valBox, 5)
    stroke(valBox, COL.stroke, 1, 0.3)

    local track = mk("TextButton", {
        Size = UDim2.new(1, -24, 0, 8),
        Position = UDim2.new(0, 12, 0, 32),
        BackgroundColor3 = COL.inputBg,
        Text = "",
        AutoButtonColor = false,
    }, card)
    corner(track, 4)

    local currentVal = math.clamp(tonumber(defaultVal) or minVal, minVal, maxVal)
    local initPct = (currentVal - minVal) / math.max(maxVal - minVal, 0.0001)

    local fill = mk("Frame", {
        Size = UDim2.new(initPct, 0, 1, 0),
        BackgroundColor3 = COL.accent,
        BorderSizePixel = 0,
    }, track)
    corner(fill, 4)

    local thumb = mk("Frame", {
        Size = UDim2.new(0, 14, 0, 14),
        Position = UDim2.new(initPct, -7, 0.5, -7),
        BackgroundColor3 = Color3.fromRGB(255, 255, 255),
    }, track)
    corner(thumb, 7)

    local function setValue(v, fireCb)
        local clamped = math.clamp(tonumber(v) or minVal, minVal, maxVal)
        local mult = 10 ^ (decimals or 0)
        clamped = math.floor(clamped * mult + 0.5) / mult
        currentVal = clamped
        local pct = (clamped - minVal) / math.max(maxVal - minVal, 0.0001)
        fill.Size = UDim2.new(pct, 0, 1, 0)
        thumb.Position = UDim2.new(pct, -7, 0.5, -7)
        valBox.Text = tostring(clamped)
        if fireCb and callback then pcall(callback, clamped) end
    end

    local sliding = false
    local function updateFromInput(input)
        local relX = math.clamp((input.Position.X - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1)
        local raw = minVal + relX * (maxVal - minVal)
        setValue(raw, true)
    end

    track.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            sliding = true
            updateFromInput(input)
        end
    end)
    addConn(UIS.InputChanged:Connect(function(input)
        if sliding and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            updateFromInput(input)
        end
    end))
    addConn(UIS.InputEnded:Connect(function(input)
        if sliding and (input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch) then
            sliding = false
            saveConfig()
        end
    end))

    valBox.FocusLost:Connect(function()
        setValue(valBox.Text, true)
        saveConfig()
    end)

    return { Set = function(v) setValue(v, true) end, Get = function() return currentVal end }
end

local function addInput(parent, labelText, default, callback)
    local row = mk("Frame", {
        Size = UDim2.new(1, 0, 0, 34),
        BackgroundColor3 = COL.card,
        LayoutOrder = nextOrder(),
    }, parent)
    corner(row, 8)
    stroke(row, COL.stroke, 1, 0.45)

    mk("TextLabel", {
        Size = UDim2.new(0, 130, 1, 0),
        Position = UDim2.new(0, 12, 0, 0),
        BackgroundTransparency = 1,
        Text = labelText,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
        TextColor3 = COL.text,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, row)

    local tb = mk("TextBox", {
        Size = UDim2.new(1, -152, 0, 24),
        Position = UDim2.new(0, 142, 0.5, -12),
        BackgroundColor3 = COL.inputBg,
        Text = tostring(default),
        Font = Enum.Font.Gotham,
        TextSize = 11,
        TextColor3 = COL.text,
        ClearTextOnFocus = false,
        PlaceholderText = "Dan link / gia tri vao day...",
    }, row)
    corner(tb, 6)
    stroke(tb, COL.stroke, 1, 0.3)

    tb.FocusLost:Connect(function()
        if callback then pcall(callback, tb.Text) end
        saveConfig()
    end)
    return { Get = function() return tb.Text end, Set = function(v) tb.Text = tostring(v) end }
end

local function addButton(parent, text, callback, accentStyle)
    local btn = mk("TextButton", {
        Size = UDim2.new(1, 0, 0, 34),
        BackgroundColor3 = accentStyle and COL.accentDim or COL.card,
        AutoButtonColor = false,
        Text = text,
        Font = Enum.Font.GothamBold,
        TextSize = 12,
        TextColor3 = accentStyle and Color3.fromRGB(255, 255, 255) or COL.text,
        LayoutOrder = nextOrder(),
    }, parent)
    corner(btn, 8)
    stroke(btn, accentStyle and COL.accent or COL.stroke, 1, 0.35)

    btn.MouseEnter:Connect(function()
        btn.BackgroundColor3 = accentStyle and COL.accent or COL.cardHover
        if accentStyle then btn.TextColor3 = COL.bg end
    end)
    btn.MouseLeave:Connect(function()
        btn.BackgroundColor3 = accentStyle and COL.accentDim or COL.card
        if accentStyle then btn.TextColor3 = Color3.fromRGB(255, 255, 255) end
    end)
    btn.MouseButton1Click:Connect(function()
        if callback then pcall(callback) end
    end)
    return btn
end

-- Dropdown mo rong inline chon nhanh 1 click (khong can bam 30 lan!)
local function addDropdown(parent, labelText, options, defaultIdx, callback)
    local selected = options[defaultIdx or 1] or ""
    local opened = false

    local container = mk("Frame", {
        Size = UDim2.new(1, 0, 0, 34),
        BackgroundColor3 = COL.card,
        ClipsDescendants = true,
        LayoutOrder = nextOrder(),
    }, parent)
    corner(container, 8)
    local cStroke = stroke(container, COL.stroke, 1, 0.4)

    local headerBtn = mk("TextButton", {
        Size = UDim2.new(1, 0, 0, 34),
        BackgroundTransparency = 1,
        Text = "",
    }, container)

    mk("TextLabel", {
        Size = UDim2.new(0.45, 0, 1, 0),
        Position = UDim2.new(0, 12, 0, 0),
        BackgroundTransparency = 1,
        Text = labelText,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
        TextColor3 = COL.sub,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, headerBtn)

    local valLbl = mk("TextLabel", {
        Size = UDim2.new(0.55, -32, 1, 0),
        Position = UDim2.new(0.45, 0, 0, 0),
        BackgroundTransparency = 1,
        Text = tostring(selected),
        Font = Enum.Font.GothamBold,
        TextSize = 12,
        TextColor3 = COL.accent,
        TextXAlignment = Enum.TextXAlignment.Right,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, headerBtn)

    local arrowLbl = mk("TextLabel", {
        Size = UDim2.new(0, 22, 1, 0),
        Position = UDim2.new(1, -26, 0, 0),
        BackgroundTransparency = 1,
        Text = "▼",
        Font = Enum.Font.GothamBold,
        TextSize = 10,
        TextColor3 = COL.sub,
    }, headerBtn)

    local listScroll = mk("ScrollingFrame", {
        Size = UDim2.new(1, -12, 0, 140),
        Position = UDim2.new(0, 6, 0, 38),
        BackgroundColor3 = COL.inputBg,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = COL.accent,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
    }, container)
    corner(listScroll, 6)
    mk("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder }, listScroll)
    mk("UIPadding", { PaddingTop = UDim.new(0, 4), PaddingBottom = UDim.new(0, 4), PaddingLeft = UDim.new(0, 4), PaddingRight = UDim.new(0, 4) }, listScroll)

    local function setOpened(state)
        opened = state
        arrowLbl.Text = opened and "▲" or "▼"
        cStroke.Color = opened and COL.accent or COL.stroke
        local listH = math.min(#options * 29 + 10, 146)
        TweenService:Create(container, TweenInfo.new(0.16, Enum.EasingStyle.Quad), {
            Size = opened and UDim2.new(1, 0, 0, 38 + listH) or UDim2.new(1, 0, 0, 34),
        }):Play()
    end

    for idx, opt in ipairs(options) do
        local optBtn = mk("TextButton", {
            Size = UDim2.new(1, 0, 0, 26),
            BackgroundColor3 = COL.card,
            Text = "  " .. tostring(opt),
            Font = Enum.Font.Gotham,
            TextSize = 11,
            TextColor3 = COL.text,
            TextXAlignment = Enum.TextXAlignment.Left,
            LayoutOrder = idx,
        }, listScroll)
        corner(optBtn, 5)
        optBtn.MouseEnter:Connect(function() optBtn.BackgroundColor3 = COL.cardHover; optBtn.TextColor3 = COL.accent end)
        optBtn.MouseLeave:Connect(function() optBtn.BackgroundColor3 = COL.card; optBtn.TextColor3 = COL.text end)
        optBtn.MouseButton1Click:Connect(function()
            selected = opt
            valLbl.Text = tostring(opt)
            setOpened(false)
            if callback then pcall(callback, opt) end
            saveConfig()
        end)
    end

    headerBtn.MouseButton1Click:Connect(function()
        setOpened(not opened)
    end)

    return {
        Get = function() return selected end,
        Set = function(v) selected = v; valLbl.Text = tostring(v) end,
    }
end

local function page(name)
    local pg = mk("ScrollingFrame", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 4,
        ScrollBarImageColor3 = COL.accent,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        ScrollingDirection = Enum.ScrollingDirection.Y,
        Visible = false,
    }, Content)
    mk("UIListLayout", { Padding = UDim.new(0, 7), SortOrder = Enum.SortOrder.LayoutOrder }, pg)
    mk("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 12), PaddingTop = UDim.new(0, 8), PaddingBottom = UDim.new(0, 14) }, pg)
    TabPages[name] = pg
    return pg
end

local function switchTab(name)
    for n, pg in pairs(TabPages) do pg.Visible = (n == name) end
    for n, item in pairs(TabButtons) do
        local active = (n == name)
        item.btn.BackgroundColor3 = active and COL.card or COL.sidebar
        item.lbl.TextColor3 = active and COL.text or COL.sub
        item.lbl.Font = active and Enum.Font.GothamBold or Enum.Font.GothamMedium
        item.bar.Visible = active
    end
    if HeaderTitle then HeaderTitle.Text = name end
end

local function closeGate() if Gate then pcall(function() Gate:Destroy() end) Gate = nil end end

local function showPinGate(title, onSubmit)
    if not Main then return end
    closeGate()
    Gate = mk("Frame", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundColor3 = Color3.fromRGB(10, 12, 16),
        BackgroundTransparency = 0.03,
        BorderSizePixel = 0,
        ZIndex = 50,
    }, Main)

    mk("TextLabel", {
        Size = UDim2.new(1, 0, 0, 26),
        Position = UDim2.new(0, 0, 0, 18),
        BackgroundTransparency = 1,
        Text = title or "NHAP MA PIN BAO VE",
        Font = Enum.Font.GothamBold,
        TextSize = 14,
        TextColor3 = COL.accent,
        ZIndex = 51,
    }, Gate)

    local dotsLbl = mk("TextLabel", {
        Size = UDim2.new(1, 0, 0, 28),
        Position = UDim2.new(0, 0, 0, 48),
        BackgroundTransparency = 1,
        Text = "-  -  -  -",
        Font = Enum.Font.GothamBold,
        TextSize = 20,
        TextColor3 = COL.text,
        ZIndex = 51,
    }, Gate)

    local entry = ""
    local function renderDots()
        local s = ""
        for i = 1, 4 do s = s .. (i <= #entry and "●" or "-") .. (i < 4 and "  " or "") end
        dotsLbl.Text = s
    end

    local grid = mk("Frame", {
        Size = UDim2.new(0, 180, 0, 164),
        Position = UDim2.new(0.5, -90, 0, 88),
        BackgroundTransparency = 1,
        ZIndex = 51,
    }, Gate)

    local keys = { "1", "2", "3", "4", "5", "6", "7", "8", "9", "<", "0", "OK" }
    for i, k in ipairs(keys) do
        local col = (i - 1) % 3
        local row = math.floor((i - 1) / 3)
        local btn = mk("TextButton", {
            Size = UDim2.new(0, 56, 0, 36),
            Position = UDim2.new(0, col * 62, 0, row * 42),
            BackgroundColor3 = k == "OK" and COL.accentDim or COL.card,
            Text = k,
            Font = Enum.Font.GothamBold,
            TextSize = 14,
            TextColor3 = COL.text,
            ZIndex = 52,
        }, grid)
        corner(btn, 8)
        btn.MouseButton1Click:Connect(function()
            if k == "<" then entry = entry:sub(1, -2); renderDots()
            elseif k == "OK" and #entry == 4 then onSubmit(entry); entry = ""; renderDots()
            elseif k ~= "OK" and #entry < 4 then entry = entry .. k; renderDots() end
        end)
    end
end

local function showPinSetup()
    showPinGate("DAT MA PIN 4 SO", function(pin)
        setPin(pin)
        notify("ThanhBill Security", "Da thiet lap ma PIN bao ve!")
        closeGate()
    end)
end

local function lockPanel()
    if not Main then return end
    if Sec.PinHash == "" then notify("ThanhBill Security", "Hay dat ma PIN truoc khi khoa!") return end
    Main.Visible = false
    closeGate()
    if LockedMini then LockedMini.Visible = true return end

    LockedMini = mk("TextButton", {
        Size = UDim2.fromOffset(46, 46),
        Position = UDim2.new(0, 18, 0, 130),
        BackgroundColor3 = COL.sidebar,
        Text = "PIN",
        Font = Enum.Font.GothamBold,
        TextSize = 13,
        TextColor3 = COL.accent,
        AutoButtonColor = true,
    }, GUI)
    corner(LockedMini, 23)
    stroke(LockedMini, COL.accent, 1.5, 0.2)

    LockedMini.MouseButton1Click:Connect(function()
        LockedMini.Visible = false
        Main.Visible = true
        showPinGate("MO KHOA THANHBILL HUB", function(pin)
            if checkPin(pin) then closeGate(); Main.Visible = true
            else notify("ThanhBill Security", "Sai ma PIN!") end
        end)
    end)
end

local function toggleMainVisibility()
    if not Main then return end
    if Main.Visible then
        if Sec.PinHash ~= "" then lockPanel() else Main.Visible = false end
    else
        if LockedMini and Sec.PinHash ~= "" then LockedMini.Visible = true else Main.Visible = true end
    end
end

local PlayerInfoLbl = nil

local function buildUI()
    GUI = mk("ScreenGui", {
        Name = "ThanhBillHub_Final",
        ResetOnSpawn = false,
        IgnoreGuiInset = true,
        DisplayOrder = 999,
    }, guiParent())

    -- Toast Container (goc duoi ben phai)
    ToastHolder = mk("Frame", {
        Name = "ToastHolder",
        Size = UDim2.new(0, 275, 0, 260),
        Position = UDim2.new(1, -290, 1, -275),
        BackgroundTransparency = 1,
    }, GUI)
    mk("UIListLayout", {
        Padding = UDim.new(0, 6),
        VerticalAlignment = Enum.VerticalAlignment.Bottom,
        SortOrder = Enum.SortOrder.LayoutOrder,
    }, ToastHolder)

    -- Nut bat/tat noi (Floating TB Button)
    FloatBtn = mk("TextButton", {
        Name = "TB_ToggleBtn",
        Size = UDim2.fromOffset(44, 44),
        Position = UDim2.new(0, 14, 0.5, -22),
        BackgroundColor3 = COL.sidebar,
        Text = "TB",
        Font = Enum.Font.GothamBlack,
        TextSize = 15,
        TextColor3 = COL.accent,
        AutoButtonColor = true,
    }, GUI)
    corner(FloatBtn, 22)
    stroke(FloatBtn, COL.accent, 1.5, 0.15)
    FloatBtn.MouseButton1Click:Connect(toggleMainVisibility)

    -- Khung chinh (580 x 405)
    Main = mk("Frame", {
        Name = "Main",
        Size = UDim2.fromOffset(580, 405),
        Position = UDim2.new(0.5, -290, 0.5, -202),
        BackgroundColor3 = COL.bg,
        BorderSizePixel = 0,
        ClipsDescendants = true,
    }, GUI)
    corner(Main, 12)
    stroke(Main, COL.stroke, 1.2, 0.2)

    -- ==================== LEFT SIDEBAR ====================
    Sidebar = mk("Frame", {
        Name = "Sidebar",
        Size = UDim2.new(0, 152, 1, 0),
        BackgroundColor3 = COL.sidebar,
        BorderSizePixel = 0,
    }, Main)

    -- Brand Logo Header
    local brandBox = mk("Frame", {
        Size = UDim2.new(1, 0, 0, 56),
        BackgroundTransparency = 1,
    }, Sidebar)

    local badge = mk("Frame", {
        Size = UDim2.fromOffset(32, 32),
        Position = UDim2.new(0, 12, 0, 12),
        BackgroundColor3 = COL.accent,
    }, brandBox)
    corner(badge, 8)
    mk("TextLabel", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        Text = "TB",
        Font = Enum.Font.GothamBlack,
        TextSize = 14,
        TextColor3 = COL.bg,
    }, badge)

    mk("TextLabel", {
        Size = UDim2.new(1, -52, 0, 18),
        Position = UDim2.new(0, 50, 0, 11),
        BackgroundTransparency = 1,
        Text = "THANHBILL",
        Font = Enum.Font.GothamBlack,
        TextSize = 13,
        TextColor3 = COL.text,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, brandBox)

    mk("TextLabel", {
        Size = UDim2.new(1, -52, 0, 14),
        Position = UDim2.new(0, 50, 0, 29),
        BackgroundTransparency = 1,
        Text = "FINAL · v6.1",
        Font = Enum.Font.GothamBold,
        TextSize = 10,
        TextColor3 = COL.accent,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, brandBox)

    -- Divider line
    mk("Frame", {
        Size = UDim2.new(1, -20, 0, 1),
        Position = UDim2.new(0, 10, 0, 56),
        BackgroundColor3 = COL.stroke,
        BackgroundTransparency = 0.4,
        BorderSizePixel = 0,
    }, Sidebar)

    -- Danh sach Tab doc ben trai
    local navHolder = mk("Frame", {
        Size = UDim2.new(1, -16, 1, -124),
        Position = UDim2.new(0, 8, 0, 64),
        BackgroundTransparency = 1,
    }, Sidebar)
    mk("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, navHolder)

    local tabDefs = {
        { id = "Farm",       label = "Auto Farm",    icon = "⚔" },
        { id = "Stats",      label = "Stats & Race", icon = "⚡" },
        { id = "Sea/Raid",   label = "Sea & Raid",   icon = "🌊" },
        { id = "Quest/Item", label = "Quest & Item", icon = "📜" },
        { id = "Shop/Fruit", label = "Shop & Fruit", icon = "🍎" },
        { id = "TP/ESP",     label = "Island & ESP", icon = "🧭" },
        { id = "Misc",       label = "Settings",     icon = "⚙" },
    }

    for i, t in ipairs(tabDefs) do
        local btn = mk("TextButton", {
            Size = UDim2.new(1, 0, 0, 32),
            BackgroundColor3 = COL.sidebar,
            AutoButtonColor = false,
            Text = "",
            LayoutOrder = i,
        }, navHolder)
        corner(btn, 7)

        local bar = mk("Frame", {
            Size = UDim2.new(0, 3, 0, 16),
            Position = UDim2.new(0, 4, 0.5, -8),
            BackgroundColor3 = COL.accent,
            BorderSizePixel = 0,
            Visible = false,
        }, btn)
        corner(bar, 2)

        local lbl = mk("TextLabel", {
            Size = UDim2.new(1, -18, 1, 0),
            Position = UDim2.new(0, 14, 0, 0),
            BackgroundTransparency = 1,
            Text = t.icon .. "  " .. t.label,
            Font = Enum.Font.GothamMedium,
            TextSize = 12,
            TextColor3 = COL.sub,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, btn)

        TabButtons[t.id] = { btn = btn, lbl = lbl, bar = bar }
        btn.MouseButton1Click:Connect(function() switchTab(t.id) end)
    end

    -- Player Profile Footer o day Sidebar
    local profCard = mk("Frame", {
        Size = UDim2.new(1, -16, 0, 48),
        Position = UDim2.new(0, 8, 1, -56),
        BackgroundColor3 = COL.card,
    }, Sidebar)
    corner(profCard, 8)
    stroke(profCard, COL.stroke, 1, 0.45)

    mk("TextLabel", {
        Size = UDim2.new(1, -14, 0, 18),
        Position = UDim2.new(0, 8, 0, 5),
        BackgroundTransparency = 1,
        Text = LP.DisplayName or LP.Name,
        Font = Enum.Font.GothamBold,
        TextSize = 11,
        TextColor3 = COL.text,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, profCard)

    PlayerInfoLbl = mk("TextLabel", {
        Size = UDim2.new(1, -14, 0, 16),
        Position = UDim2.new(0, 8, 0, 24),
        BackgroundTransparency = 1,
        Text = "Lv 1 · Beli 0",
        Font = Enum.Font.Gotham,
        TextSize = 10,
        TextColor3 = COL.accent,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, profCard)

    -- ==================== RIGHT TOP BAR & CONTENT ====================
    local top = mk("Frame", {
        Name = "TopBar",
        Size = UDim2.new(1, -152, 0, 42),
        Position = UDim2.new(0, 152, 0, 0),
        BackgroundColor3 = COL.bg,
        BorderSizePixel = 0,
    }, Main)

    HeaderTitle = mk("TextLabel", {
        Size = UDim2.new(0, 140, 1, 0),
        Position = UDim2.new(0, 14, 0, 0),
        BackgroundTransparency = 1,
        Text = "Auto Farm",
        Font = Enum.Font.GothamBold,
        TextSize = 14,
        TextColor3 = COL.text,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, top)

    -- Live Status Pill
    local pillFrame = mk("Frame", {
        Size = UDim2.new(0, 150, 0, 22),
        Position = UDim2.new(1, -248, 0.5, -11),
        BackgroundColor3 = COL.card,
    }, top)
    corner(pillFrame, 11)
    stroke(pillFrame, COL.stroke, 1, 0.4)

    StatusDot = mk("Frame", {
        Size = UDim2.fromOffset(7, 7),
        Position = UDim2.new(0, 8, 0.5, -3.5),
        BackgroundColor3 = COL.sub,
    }, pillFrame)
    corner(StatusDot, 4)

    StatusPill = mk("TextLabel", {
        Size = UDim2.new(1, -22, 1, 0),
        Position = UDim2.new(0, 19, 0, 0),
        BackgroundTransparency = 1,
        Text = "IDLE · READY",
        Font = Enum.Font.GothamBold,
        TextSize = 10,
        TextColor3 = COL.sub,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, pillFrame)

    CloseBtn = mk("TextButton", { Size = UDim2.fromOffset(24, 24), Position = UDim2.new(1, -32, 0.5, -12), BackgroundColor3 = COL.red, Text = "✕", Font = Enum.Font.GothamBold, TextSize = 11, TextColor3 = Color3.fromRGB(255,255,255) }, top); corner(CloseBtn, 6)
    LockBtn = mk("TextButton", { Size = UDim2.fromOffset(24, 24), Position = UDim2.new(1, -60, 0.5, -12), BackgroundColor3 = COL.card, Text = "🔒", Font = Enum.Font.GothamBold, TextSize = 11, TextColor3 = COL.text }, top); corner(LockBtn, 6)
    MinBtn = mk("TextButton", { Size = UDim2.fromOffset(24, 24), Position = UDim2.new(1, -88, 0.5, -12), BackgroundColor3 = COL.card, Text = "—", Font = Enum.Font.GothamBold, TextSize = 11, TextColor3 = COL.text }, top); corner(MinBtn, 6)

    mk("Frame", {
        Size = UDim2.new(1, -152, 0, 1),
        Position = UDim2.new(0, 152, 0, 42),
        BackgroundColor3 = COL.stroke,
        BackgroundTransparency = 0.45,
        BorderSizePixel = 0,
    }, Main)

    Content = mk("Frame", {
        Name = "Content",
        Size = UDim2.new(1, -152, 1, -43),
        Position = UDim2.new(0, 152, 0, 43),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
    }, Main)

    -- ==================== 1. TAB FARM ====================
    local pFarm = page("Farm")
    addSectionLabel(pFarm, "Che Do Farm Chinh (Lv 1 -> 2800)")
    addDropdown(pFarm, "Vu khi su dung", { "Melee", "Sword", "Blox Fruit", "Gun" }, 1, function(v) Cfg.WeaponType = v end)
    addToggle(pFarm, "Auto Farm Level (Tu bay toi dao & nhan Quest)", S.FarmLevel, function(v) S.FarmLevel = v end)
    addToggle(pFarm, "Auto Farm Quai Gan Nhat (Nearest)", S.FarmNearest, function(v) S.FarmNearest = v end)
    addToggle(pFarm, "Auto Farm Bone (Haunted Castle S3)", S.BoneFarm, function(v) S.BoneFarm = v end)
    addToggle(pFarm, "Auto Farm Cake Prince / Dough King", S.CakeFarm, function(v) S.CakeFarm = v end)
    addToggle(pFarm, "Auto Farm Elite Hunter (Diablo/Deandre/Urban)", S.EliteFarm, function(v) S.EliteFarm = v end)
    addToggle(pFarm, "Auto Mastery (Danh yeu Melee -> Ket lieu Fruit/Gun)", S.MasteryMode, function(v) S.MasteryMode = v end)

    addSectionLabel(pFarm, "San Boss & Server Hop")
    addDropdown(pFarm, "Chon Boss muc tieu", BOSS_LIST, 1, function(v) Cfg.SelectedBoss = v end)
    addToggle(pFarm, "Auto Farm Boss Da Chon", S.BossFarm, function(v) S.BossFarm = v end)
    addButton(pFarm, "Server Hop (Tim Boss / Mirage / Full Moon)", function() serverHop(false) end, true)

    addSectionLabel(pFarm, "Combat & Di Chuyen Toi Uu")
    addToggle(pFarm, "Fast Attack (Danh sieu nhanh da muc tieu)", S.FastAttack, function(v) S.FastAttack = v end)
    addToggle(pFarm, "Auto Skill Z X C V F (PC & Mobile)", S.AutoSkill, function(v) S.AutoSkill = v end)
    addToggle(pFarm, "Silent Aim Skill (Tu khoa muc tieu khi tung chieu)", S.SilentAimSkill, function(v) S.SilentAimSkill = v end)
    addToggle(pFarm, "Smooth Tween (Bay muot chong giat/kick)", S.SmoothTween, function(v) S.SmoothTween = v end)
    addToggle(pFarm, "Gom Quai (Bring Mob chuan SimulationRadius)", S.BringMob, function(v) S.BringMob = v end)
    addToggle(pFarm, "Bay tren dau quai (Hover Ne Don)", S.HoverAbove, function(v) S.HoverAbove = v end)
    addToggle(pFarm, "Auto Nhan Quest", S.AutoQuest, function(v) S.AutoQuest = v end)
    addToggle(pFarm, "Auto Cam Vu Khi (Auto Equip)", S.AutoEquip, function(v) S.AutoEquip = v end)
    addToggle(pFarm, "Auto Bat Haki Vu Trang (Buso)", S.AutoHaki, function(v) S.AutoHaki = v end)
    addToggle(pFarm, "Auto Bat Haki Quan Sat (Ken)", S.AutoKen, function(v) S.AutoKen = v end)
    addToggle(pFarm, "Xuyen Tuong (NoClip)", S.NoClip, function(v) S.NoClip = v end)

    addSlider(pFarm, "Ban kinh tim quai (studs)", 50, 800, Cfg.Range, 0, function(v) Cfg.Range = v end)
    addSlider(pFarm, "Ban kinh gom quai (studs)", 50, 400, Cfg.BringRadius, 0, function(v) Cfg.BringRadius = v end)
    addSlider(pFarm, "Do cao bay tren dau quai", 3, 20, Cfg.FarmHeight, 1, function(v) Cfg.FarmHeight = v end)
    addSlider(pFarm, "Toc do bay Tween (studs/s)", 150, 380, Cfg.TweenSpeed, 0, function(v) Cfg.TweenSpeed = v end)
    addSlider(pFarm, "Toc do danh (giay)", 0.03, 0.3, Cfg.AttackCd, 3, function(v) Cfg.AttackCd = v end)

    -- ==================== 2. TAB STATS ====================
    local pStats = page("Stats")
    addSectionLabel(pStats, "Tu Dong Cong Diem Chi So")
    addToggle(pStats, "Auto Melee (Nang luong & Dam tay)", S.StatMelee, function(v) S.StatMelee = v end)
    addToggle(pStats, "Auto Defense (Mau & Giap)", S.StatDefense, function(v) S.StatDefense = v end)
    addToggle(pStats, "Auto Sword (Kiem)", S.StatSword, function(v) S.StatSword = v end)
    addToggle(pStats, "Auto Gun (Sung)", S.StatGun, function(v) S.StatGun = v end)
    addToggle(pStats, "Auto Blox Fruit (Trai Ac Quy)", S.StatFruit, function(v) S.StatFruit = v end)

    addSectionLabel(pStats, "Toc & Ky Nang")
    addToggle(pStats, "Auto Bat Toc V3 (Race V3)", S.AutoRaceV3, function(v) S.AutoRaceV3 = v end)
    addToggle(pStats, "Auto Bat Awakening V4 (Bien Hinh)", S.AutoRaceV4, function(v) S.AutoRaceV4 = v end)
    addToggle(pStats, "Nang Luong Vo Han (Inf Energy)", S.InfEnergy, function(v) S.InfEnergy = v end)
    addButton(pStats, "Reset Chi So (2,500 Fragments)", function()
        local ok, res = invokeCommF("BlackbeardReward", "Refund", "2")
        notify("Stat Refund", ok and tostring(res) or "Khong thuc hien duoc")
    end)

    -- ==================== 3. TAB SEA / RAID ====================
    local pSea = page("Sea/Raid")
    addSectionLabel(pSea, "Auto Thuyen & San Quai Bien (Leviathan / Sea Beast)")
    addDropdown(pSea, "Loai Thuyen", { "Guardian", "Beast Hunter", "Miracle", "Sentinel", "Grand Brigade" }, 1, function(v) Cfg.BoatType = v end)
    addToggle(pSea, "Full Auto Sea Hunt (Mua thuyen -> Lai ra bien -> San)", S.AutoSeaHunt, function(v) S.AutoSeaHunt = v end)
    addToggle(pSea, "Auto Danh Sea Beast / Terrorshark / Leviathan", S.SeaBeastFarm, function(v) S.SeaBeastFarm = v end)
    addToggle(pSea, "Di Bo Tren Mat Nuoc (Walk on Water)", S.WalkOnWater, function(v) S.WalkOnWater = v end)
    addButton(pSea, "Bay toi Dao Bi An (Mirage Island)", function()
        local wo = workspace:FindFirstChild("_WorldOrigin")
        local locs = wo and wo:FindFirstChild("Locations")
        local mirage = locs and locs:FindFirstChild("Mirage Island")
        if mirage and tpToModel(mirage) then notify("Sea Event", "Dang bay toi Mirage Island!")
        else notify("Sea Event", "Hien khong co Mirage Island trong server") end
    end)
    addButton(pSea, "Bay toi Dao Kitsune (Kitsune Island)", function()
        local wo = workspace:FindFirstChild("_WorldOrigin")
        local locs = wo and wo:FindFirstChild("Locations")
        local kit = locs and locs:FindFirstChild("Kitsune Island")
        if kit and tpToModel(kit) then notify("Sea Event", "Dang bay toi Kitsune Island!")
        else notify("Sea Event", "Hien khong co Kitsune Island trong server") end
    end)

    addSectionLabel(pSea, "Full Auto Raid & Awakening")
    addDropdown(pSea, "Chon Chip Raid", { "Flame", "Ice", "Quake", "Light", "Dark", "Spider", "Rumble", "Magma", "Buddha", "Sand", "Phoenix", "Dough" }, 1, function(v) Cfg.RaidChip = v end)
    addToggle(pSea, "FULL AUTO RAID (Mua Chip -> Vao -> Quet Dao -> Awaken)", S.FullAutoRaid, function(v) S.FullAutoRaid = v end)
    addToggle(pSea, "Doi Trai Rac Lay Chip (Neu het Beli/Cooldown)", S.UseFruitForChip, function(v) S.UseFruitForChip = v end)
    addToggle(pSea, "Kill Aura Trong Raid", S.RaidKillAura, function(v) S.RaidKillAura = v end)
    addToggle(pSea, "Auto Qua Dao Tiep Theo Trong Raid", S.AutoNextIsland, function(v) S.AutoNextIsland = v end)
    addToggle(pSea, "Auto Thuc Tinh Chieu (Auto Awaken)", S.AutoAwaken, function(v) S.AutoAwaken = v end)
    addButton(pSea, "Mua Chip Raid Ngay", function()
        local ok, res = invokeCommF("RaidsNpc", "Select", Cfg.RaidChip)
        notify("Raid Chip", ok and ("Ket qua: " .. tostring(res)) or "Khong mua duoc")
    end, true)

    -- ==================== 4. TAB QUEST / ITEM ====================
    local pQuest = page("Quest/Item")
    addSectionLabel(pQuest, "Endgame Puzzle Automation (V4 / Soul Guitar)")
    addToggle(pQuest, "Auto Tim & Nhat Blue Gear (Mirage Island)", S.AutoBlueGear, function(v) S.AutoBlueGear = v end)
    addToggle(pQuest, "Auto Soul Guitar Puzzle (Full Moon Gravestone)", S.AutoSoulGuitar, function(v) S.AutoSoulGuitar = v end)
    addButton(pQuest, "Kiem tra Trang Thai Mat Trang (Moon Phase)", function()
        notify("Moon Check", getMoonStatus())
    end)

    addSectionLabel(pQuest, "Bone & Cake Prince (Sea 3)")
    addToggle(pQuest, "Auto Random Bone (Death King)", S.AutoRandomBone, function(v) S.AutoRandomBone = v end)
    addButton(pQuest, "Bay toi Haunted Castle (Bai Bone)", function()
        if tpToIslandByName("Haunted Castle") then notify("Bone", "Dang bay toi Haunted Castle!")
        else notify("Bone", "Khong the di chuyen") end
    end)
    addButton(pQuest, "Doi 1 lan Random Bone ngay", function()
        local ok, res = buyRandomBone()
        notify("Random Bone", ok and ("Ket qua: " .. tostring(res)) or "Khong gui duoc lenh")
    end)
    addButton(pQuest, "Kiem tra so Bone hien co", function()
        local c = checkBoneCount()
        notify("Bone", c and ("Ban dang co: " .. tostring(c) .. " Bone") or "Khong doc duoc so Bone")
    end)
    addButton(pQuest, "Kiem tra / Trieu hoi Cake Prince", function()
        notify("Cake Prince", "Trang thai: " .. checkCakeCount())
    end)

    addSectionLabel(pQuest, "Quest An & Lay Item Nhanh")
    addButton(pQuest, "[Quest] Kich hoat Saber Expert", function()
        invokeCommF("ProgressoQuest", "Saber"); invokeCommF("OpenDoor", "Saber")
        notify("Saber", "Da gui lenh kich hoat Saber Quest")
    end)
    addButton(pQuest, "[Quest] Nhan Bartilo Quest (Colosseum S2)", function()
        invokeCommF("BartiloQuestProgress", "Bartilo"); invokeCommF("StartQuest", "BartiloQuest", 1)
        notify("Bartilo", "Da gui lenh nhan Bartilo Quest")
    end)
    addButton(pQuest, "[Item] Kiem tra & Rut Kiem Yama (30 Elite)", function()
        local ok, res = invokeCommF("EliteHunter", "Verify")
        invokeCommF("LoadItem", "Yama")
        notify("Yama", ok and tostring(res) or "Chua du dieu kien")
    end)
    addButton(pQuest, "[Item] Kiem tra tien do CDK (Good / Evil)", function()
        invokeCommF("CDKQuest", "Progress", "Good")
        local ok, res = invokeCommF("CDKQuest", "Progress", "Evil")
        notify("CDK", ok and tostring(res) or "Khong doc duoc")
    end)
    addButton(pQuest, "[Item] Mua Haki Quan Sat V2 (Instinct V2)", function()
        local ok, res = invokeCommF("KenTalk", "Buy")
        notify("Instinct V2", ok and tostring(res) or "Khong mua duoc")
    end)
    addButton(pQuest, "[Item] Nang cap Toc V2 / V3", function()
        invokeCommF("Alchemist", "1"); invokeCommF("Alchemist", "2")
        invokeCommF("Wenlocktoad", "1"); local ok, res = invokeCommF("Wenlocktoad", "2")
        notify("Race V2/V3", ok and tostring(res) or "Da gui lenh")
    end)
    addButton(pQuest, "[Item] Mua Kiem Legendary Sword Dealer", function()
        invokeCommF("LegendarySwordDealer", "1"); invokeCommF("LegendarySwordDealer", "2")
        local ok, res = invokeCommF("LegendarySwordDealer", "3")
        notify("Sword Dealer", ok and tostring(res) or "Khong co kiem")
    end)

    -- ==================== 5. TAB SHOP / FRUIT ====================
    local pShop = page("Shop/Fruit")
    addSectionLabel(pShop, "Trai Ac Quy & Redeem 22 Codes")
    addButton(pShop, "Nhap Toan Bo Code x2 EXP & Reset Stat (22 Codes)", redeemAllCodes, true)
    addToggle(pShop, "Auto Random Trai (Zioles)", S.AutoRandomFruit, function(v) S.AutoRandomFruit = v end)
    addToggle(pShop, "Auto Cat Trai vao Kho (Store)", S.AutoStoreFruit, function(v) S.AutoStoreFruit = v end)
    addToggle(pShop, "Sniper Fruit trong Server (Tuc thi)", S.FruitSniper, function(v) S.FruitSniper = v end)
    addToggle(pShop, "Tu bay toi Fruit roi trong Map", S.FruitAutoTp, function(v) S.FruitAutoTp = v end)
    addButton(pShop, "Random Trai ngay (1 lan)", function()
        local ok, res = buyRandomFruit()
        if S.AutoStoreFruit then task.delay(0.6, storeAllFruits) end
        notify("Random Fruit", ok and ("Ket qua: " .. tostring(res)) or "Khong mua duoc")
    end)
    addButton(pShop, "Cat tat ca Trai trong Tui vao Kho", function()
        local n = storeAllFruits()
        notify("Store Fruit", n > 0 and ("Da cat " .. n .. " trai vao kho") or "Khong co trai nao de cat")
    end)
    addInput(pShop, "Discord Webhook", Cfg.Webhook, function(v) Cfg.Webhook = tostring(v or "") end)

    addSectionLabel(pShop, "Mua Vo Thuat & Haki Nhanh")
    local shopQuick = {
        { "Mua Godhuman", { "BuyGodhuman" } },
        { "Mua Sanguine Art", { "BuySanguineArt" } },
        { "Mua Dragon Talon", { "BuyDragonTalon" } },
        { "Mua Electric Claw", { "BuyElectricClaw" } },
        { "Mua Sharkman Karate", { "BuySharkmanKarate" } },
        { "Mua Death Step", { "BuyDeathStep" } },
        { "Mua Superhuman", { "BuySuperhuman" } },
        { "Mua Dragon Claw", { "BlackbeardReward", "DragonClaw", "2" } },
        { "Mua Fishman Karate", { "BuyFishmanKarate" } },
        { "Mua Electro", { "BuyElectro" } },
        { "Mua Dark Step", { "BuyBlackLeg" } },
        { "Mua Geppo / Buso / Soru", { "BuyHaki", "Buso" } },
        { "Doi Toc Ngau Nhien (Reroll 3k F)", { "BlackbeardReward", "Reroll", "2" } },
    }
    for _, item in ipairs(shopQuick) do
        addButton(pShop, item[1], function()
            local ok, res = invokeCommF(unpack(item[2]))
            notify("Shop", ok and (item[1] .. ": " .. tostring(res)) or "Khong gui duoc lenh")
        end)
    end

    -- ==================== 6. TAB TP / ESP ====================
    local pTpEsp = page("TP/ESP")
    addSectionLabel(pTpEsp, "Dich Chuyen Dao Chuan Toa Do (Sea 1 -> Sea 3)")
    local selectedIsland = ISLAND_DROPDOWN_LIST[1]
    addDropdown(pTpEsp, "Chon Dao muon toi", ISLAND_DROPDOWN_LIST, 1, function(v) selectedIsland = v end)
    addButton(pTpEsp, "Bay Toi Dao Da Chon", function()
        if tpToIslandByName(selectedIsland) then
            notify("Island TP", "Dang bay toi " .. selectedIsland)
        else
            notify("Island TP", "Khong tim thay toa do dao")
        end
    end, true)

    addSectionLabel(pTpEsp, "Chuyen Sea Nhanh")
    addButton(pTpEsp, "TP toi Sea 1 (Main)", function() invokeCommF("TravelMain") end)
    addButton(pTpEsp, "TP toi Sea 2 (Dressrosa)", function() invokeCommF("TravelDressrosa") end)
    addButton(pTpEsp, "TP toi Sea 3 (Zou)", function() invokeCommF("TravelZou") end)

    addSectionLabel(pTpEsp, "ESP & Ruong (Khong Gioi Han Highlight)")
    addToggle(pTpEsp, "ESP Nguoi Choi (Player + Khoang cach)", S.PlayerEsp, function(v) S.PlayerEsp = v; if not v then clearESP("player") end end)
    addToggle(pTpEsp, "ESP Quai & Boss (Mob)", S.MobEsp, function(v) S.MobEsp = v; if not v then clearESP("mob") end end)
    addToggle(pTpEsp, "ESP Ruong (ChestModels & Map)", S.ChestEsp, function(v) S.ChestEsp = v; if not v then clearESP("chest") end end)
    addToggle(pTpEsp, "ESP Trai Ac Quy (Fruit)", S.FruitEsp, function(v) S.FruitEsp = v; if not v then clearESP("fruit") end end)
    addToggle(pTpEsp, "ESP Blue Gear / Mirage Gear", S.GearEsp, function(v) S.GearEsp = v; if not v then clearESP("gear") end end)
    addToggle(pTpEsp, "Auto Mo Ruong (Chest Farm)", S.ChestFarm, function(v) S.ChestFarm = v end)

    addSectionLabel(pTpEsp, "Fly & Luu Vi Tri Tu Chon")
    addToggle(pTpEsp, "Fly Tu Do (W A S D + Space/Shift)", S.Fly, function(v) S.Fly = v; if v then startFly() else stopFly() end end)
    addSlider(pTpEsp, "Toc do bay Fly", 50, 400, Cfg.FlySpeed, 0, function(v) Cfg.FlySpeed = v end)

    local function bindSpotButton(btn, name)
        btn.MouseButton1Click:Connect(function()
            local sp = Spots[name]
            if type(sp) == "table" and sp[1] and sp[2] and sp[3] then tpTo(Vector3.new(sp[1], sp[2], sp[3])) end
        end)
    end
    addButton(pTpEsp, "Luu vi tri hien tai", function()
        local _, hrp = getChar()
        if not hrp then return end
        SpotCount += 1
        local n = "Spot" .. tostring(SpotCount)
        while Spots[n] do SpotCount += 1; n = "Spot" .. tostring(SpotCount) end
        Spots[n] = { hrp.Position.X, hrp.Position.Y, hrp.Position.Z }
        saveSpots()
        notify("Da luu vi tri", n)
        local b = addButton(pTpEsp, "Bay toi Spot: " .. n, nil)
        b.TextColor3 = COL.accent
        bindSpotButton(b, n)
    end)
    for name in pairs(Spots) do
        local b = addButton(pTpEsp, "Bay toi Spot: " .. name, nil)
        bindSpotButton(b, name)
    end

    -- ==================== 7. TAB MISC ====================
    local pMisc = page("Misc")
    addSectionLabel(pMisc, "Tien Ich & Bao Mat")
    addToggle(pMisc, "Tu Dong Luu Cai Dat (Auto Save Config)", S.AutoSaveConfig, function(v) S.AutoSaveConfig = v end)
    addToggle(pMisc, "Safe Mode (Giam nguy co bi phat hien)", S.SafeMode, function(v) S.SafeMode = v end)
    addToggle(pMisc, "Anti-AFK (Chong kick treo may)", S.AntiAfk, function(v) S.AntiAfk = v end)
    addToggle(pMisc, "Auto Rejoin (Tu vao lai khi mat ket noi)", S.AutoRejoin, function(v) S.AutoRejoin = v end)
    addToggle(pMisc, "FPS Boost (Giam lag do hoa)", S.FpsBoost, function(v) S.FpsBoost = v; setFpsBoost(v) end)
    addButton(pMisc, "Server Hop (Server It Nguoi - De Farm)", function() serverHop(true) end)
    addButton(pMisc, "Server Hop (Server Dong Nguoi - San Boss/Raid)", function() serverHop(false) end)
    addToggle(pMisc, "Khoa Script vao Acc hien tai (UserId)", #Sec.UserIds > 0, function(v)
        if v then Sec.UserIds = { LP.UserId }; saveSec(); notify("ThanhBill Security", "Da khoa vao acc: " .. LP.Name)
        else Sec.UserIds = {}; saveSec(); notify("ThanhBill Security", "Da bo khoa UserId") end
    end)
    addButton(pMisc, "Dat / Doi ma PIN bao ve", showPinSetup)
    addButton(pMisc, "Khoa Panel ngay", lockPanel)
    addButton(pMisc, "Reset nhan vat", function()
        local _, _, hum = getChar()
        if hum then pcall(function() hum.Health = 0 end) end
    end)
    addButton(pMisc, "An giao dien (Phim RightShift / Nut TB)", function() Main.Visible = false end)

    switchTab("Farm")
end

-- ================= VONG LAP TONG HOP =================
local LastChestTick, LastFruitTick, LastRandomFruitTick, LastRandomBoneTick = 0, 0, 0, 0
local LastStoreTick, LastQuestTick, LastStatTick, LastMiscTick = 0, 0, 0, 0
local LastEspTick, LastStatusTick, LastRejoinTick, LastIslandFlyTick = 0, 0, 0, 0

local function isAnyFarmActive()
    return S.FarmLevel or S.FarmNearest or S.BoneFarm or S.CakeFarm
        or S.EliteFarm or S.BossFarm or S.SeaBeastFarm or S.RaidKillAura or S.FullAutoRaid
end

local function farmStep()
    if S.AutoSeaHunt then
        pcall(autoSeaHuntStep)
        return
    end
    if not isAnyFarmActive() or not isAlive() then
        cancelActiveTween()
        LastTweenTargetPos = nil
        local _, hrp = getChar()
        if hrp then ensureStabilizer(hrp, false) end
        return
    end
    local _, hrp = getChar()
    if not hrp then return end

    -- Kiem tra Quest truoc khi tim quai neu dang FarmLevel
    if S.FarmLevel and S.AutoQuest and not hasActiveQuest() then
        local qInfo = getBestQuestForLevel(getDataValue("Level"))
        if qInfo then
            if (os.clock() - LastQuestTick) >= 1.2 then
                LastQuestTick = os.clock()
                startQuestSmart(qInfo)
            end
            return
        end
    end

    local mob = getTargetMob(Cfg.Range)
    if not mob then
        mob = getTargetMob(4500)
    end

    if not mob then
        -- Neu khong thay quai nao stream trong workspace -> Bay toi dao cua Quest/Bone/Cake
        if (os.clock() - LastIslandFlyTick) > 1.2 then
            LastIslandFlyTick = os.clock()
            if S.FarmLevel then
                local qInfo = getBestQuestForLevel(getDataValue("Level"))
                if qInfo and qInfo.island then tpToIslandByName(qInfo.island) end
            elseif S.BoneFarm then
                tpToIslandByName("Haunted Castle")
            elseif S.CakeFarm then
                tpToIslandByName("Cake Land")
            end
        end
        return
    end

    if S.AutoEquip and (os.clock() - LastEquip) > 0.25 then
        LastEquip = os.clock()
        equipWeaponByTip(Cfg.WeaponType, mob)
    end

    if S.BringMob and not S.SeaBeastFarm then
        bringMobsAround(mob, hrp)
    end

    positionNearMob(mob, hrp)

    local mr = mob:FindFirstChild("HumanoidRootPart")
    if mr and (mr.Position - hrp.Position).Magnitude <= 55 then
        if S.FastAttack then fastClickAttack() end
        if S.AutoSkill then castSkills() end
    end
end

local function espStep()
    pruneInvalidESP()
    if S.MobEsp then
        for _, mob in ipairs(scanMobs(false)) do
            applyESP(mob, mob.Name, Color3.fromRGB(255, 85, 85), "mob", false)
        end
    end
    if S.PlayerEsp then
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LP and plr.Character then
                applyESP(plr.Character, plr.DisplayName or plr.Name, Color3.fromRGB(0, 200, 255), "player", true)
            end
        end
    end
    if S.ChestEsp then
        for _, c in ipairs(findChests(false)) do
            applyESP(c.part, c.obj.Name, Color3.fromRGB(255, 210, 0), "chest", false)
        end
    end
    if S.FruitEsp then
        for _, f in ipairs(findFruits(false)) do
            applyESP(f, f.Name, Color3.fromRGB(195, 95, 255), "fruit", true)
        end
    end
    if S.GearEsp then
        for _, obj in ipairs(workspace:GetDescendants()) do
            local low = string.lower(obj.Name)
            if (low == "gear" or low == "bluegear") and obj:IsA("BasePart") and obj.Transparency < 1 then
                applyESP(obj, "BLUE GEAR", Color3.fromRGB(0, 255, 255), "gear", true)
            end
        end
    end
end

local function startLoops()
    addConn(workspace.ChildAdded:Connect(function(child)
        if UNLOADED or not S.FruitSniper then return end
        task.defer(function()
            if not UNLOADED and S.FruitSniper and isFruitTool(child) then
                handleDetectedFruit(child)
            end
        end)
    end))

    addConn(LP.CharacterAdded:Connect(function()
        if UNLOADED then return end
        cancelActiveTween()
        LastTweenTargetPos = nil
        task.wait(0.8)
        if not UNLOADED and S.Fly then startFly() end
    end))

    addConn(RunService.Stepped:Connect(function()
        if UNLOADED then return end
        if S.NoClip or isAnyFarmActive() or S.AutoSeaHunt or S.ChestFarm then
            local char = LP.Character
            if char then
                for _, part in ipairs(char:GetDescendants()) do
                    if part:IsA("BasePart") and part.CanCollide then part.CanCollide = false end
                end
            end
        end
    end))

    addConn(RunService.Heartbeat:Connect(function()
        if UNLOADED then return end
        local now = os.clock()

        pcall(farmStep)
        if S.FullAutoRaid then pcall(fullAutoRaidStep) end
        if S.AutoBlueGear or S.AutoSoulGuitar then pcall(puzzleStep) end
        if S.AutoHaki or S.AutoKen then pcall(ensureBusoHaki) end

        if (S.StatMelee or S.StatDefense or S.StatSword or S.StatGun or S.StatFruit) and (now - LastStatTick) >= 0.35 then
            LastStatTick = now
            pcall(function()
                if getDataValue("Points") > 0 then
                    if S.StatMelee then addPoint("Melee") end
                    if S.StatDefense then addPoint("Defense") end
                    if S.StatSword then addPoint("Sword") end
                    if S.StatGun then addPoint("Gun") end
                    if S.StatFruit then addPoint("Demon Fruit") end
                end
            end)
        end

        if (now - LastMiscTick) >= 0.45 then
            LastMiscTick = now
            pcall(function()
                local char, hrp = getChar()
                if char and S.InfEnergy then
                    local energy = char:FindFirstChild("Energy")
                    if energy and energy:IsA("NumberValue") then energy.Value = energy.MaxValue end
                end
                if hrp and S.WalkOnWater then
                    local wo = workspace:FindFirstChild("_WorldOrigin")
                    local base = wo and wo:FindFirstChild("Base")
                    if base and base:IsA("BasePart") then base.CanCollide = true end
                end
                if S.AutoRaceV3 then
                    local commE = getComm("CommE_")
                    if commE then commE:FireServer("ActivateAbility") end
                end
                if S.AutoRaceV4 and char then
                    local wake = char:FindFirstChild("Awakening")
                    if wake and wake:IsA("RemoteFunction") then wake:InvokeServer(true) end
                end
                if S.AutoAwaken then invokeCommF("Awakener", "Awaken") end
                if S.AutoNextIsland then
                    local wo = workspace:FindFirstChild("_WorldOrigin")
                    local locs = wo and wo:FindFirstChild("Locations")
                    if locs then
                        for i = 5, 1, -1 do
                            local isl = locs:FindFirstChild("Island " .. i)
                            if isl then tpToModel(isl); break end
                        end
                    end
                end
            end)
        end

        if S.ChestFarm and (now - LastChestTick) >= randomDelay(Cfg.ChestDelay) then LastChestTick = now; pcall(chestTick) end
        if S.FruitSniper and (now - LastFruitTick) >= 2.5 then LastFruitTick = now; pcall(fruitTick) end
        if S.AutoRandomFruit and (now - LastRandomFruitTick) >= Cfg.RandomFruitCd then
            LastRandomFruitTick = now
            pcall(function()
                local ok, res = buyRandomFruit()
                if ok and res and type(res) == "string" and res ~= "" then notify("Random Fruit", tostring(res)) end
            end)
        end
        if S.AutoStoreFruit and (now - LastStoreTick) >= 1.6 then LastStoreTick = now; pcall(storeAllFruits) end
        if S.AutoRandomBone and (now - LastRandomBoneTick) >= Cfg.RandomBoneCd then LastRandomBoneTick = now; pcall(buyRandomBone) end
        if (S.MobEsp or S.PlayerEsp or S.ChestEsp or S.FruitEsp or S.GearEsp) and (now - LastEspTick) >= 0.55 then LastEspTick = now; pcall(espStep) end

        if S.AutoRejoin and (now - LastRejoinTick) >= 6.0 then
            LastRejoinTick = now
            pcall(function() if not LP or not LP.Parent or not workspace:FindFirstChild(LP.Name) then tryRejoin() end end)
        end

        if (now - LastStatusTick) >= 0.8 then
            LastStatusTick = now
            pcall(function()
                local plv = getDataValue("Level")
                local beli = getDataValue("Beli")
                local frag = getDataValue("Fragments")
                if PlayerInfoLbl then
                    PlayerInfoLbl.Text = string.format("Lv %d · B$ %d · F %d", plv, beli, frag)
                end
                local active = isAnyFarmActive() or S.AutoSeaHunt or S.ChestFarm
                local mode = S.FullAutoRaid and "FULL RAID"
                    or (S.AutoSeaHunt and "SEA HUNT")
                    or (S.FarmLevel and "FARM LV")
                    or (S.BoneFarm and "BONE FARM")
                    or (S.CakeFarm and "CAKE FARM")
                    or (S.BossFarm and "BOSS FARM")
                    or (S.ChestFarm and "CHEST FARM")
                    or (S.FarmNearest and "NEAREST")
                    or "IDLE · READY"
                if StatusPill then
                    StatusPill.Text = mode
                    StatusPill.TextColor3 = active and COL.accent or COL.sub
                end
                if StatusDot then
                    StatusDot.BackgroundColor3 = active and COL.accent or COL.sub
                end
            end)
        end
    end))
end

-- ================= KHOI DONG & UNLOAD =================
local function unload()
    if UNLOADED then return end
    UNLOADED = true
    cancelActiveTween()
    for k in pairs(S) do S[k] = false end
    stopFly()
    local _, hrp = getChar()
    if hrp then ensureStabilizer(hrp, false) end
    clearESP(nil)
    for i = #CONN, 1, -1 do pcall(function() CONN[i]:Disconnect() end); CONN[i] = nil end
    closeGate()
    if LockedMini then pcall(function() LockedMini:Destroy() end); LockedMini = nil end
    if FloatBtn then pcall(function() FloatBtn:Destroy() end); FloatBtn = nil end
    if GUI then pcall(function() GUI:Destroy() end); GUI = nil end
    if getgenv then getgenv().__THANHBILL_UNLOAD = nil end
end

if getgenv then getgenv().__THANHBILL_UNLOAD = unload end

if not userIdAllowed() then
    local blocked = mk("ScreenGui", { Name = "ThanhBill_Blocked", ResetOnSpawn = false }, guiParent())
    local f = mk("Frame", { Size = UDim2.fromOffset(320, 120), Position = UDim2.new(0.5, -160, 0.3, 0), BackgroundColor3 = COL.bg }, blocked)
    corner(f, 10)
    mk("TextLabel", { Size = UDim2.new(1, -20, 1, -20), Position = UDim2.new(0, 10, 0, 10), BackgroundTransparency = 1, Text = "ThanhBill Hub da khoa vao tai khoan khac. Xoa ThanhBill_Security.json neu can mo lai.", Font = Enum.Font.Gotham, TextSize = 12, TextColor3 = COL.text, TextWrapped = true }, f)
    return
end

buildUI()
setupAntiAfk()
startLoops()
if S.FpsBoost then setFpsBoost(true) end
if Sec.PinHash ~= "" then lockPanel() end

local function makeDraggable(dragHandle, targetFrame)
    if not (dragHandle and targetFrame) then return end
    local dragging, dragStart, startPos = false, nil, nil
    addConn(dragHandle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragStart = input.Position; startPos = targetFrame.Position
            input.Changed:Connect(function() if input.UserInputState == Enum.UserInputState.End then dragging = false end end)
        end
    end))
    addConn(UIS.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            targetFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end))
end
makeDraggable(Main:FindFirstChild("TopBar"), Main)
makeDraggable(Sidebar, Main)
makeDraggable(FloatBtn, FloatBtn)

addConn(UIS.InputBegan:Connect(function(input, gp)
    if gp or UNLOADED then return end
    if input.KeyCode == Enum.KeyCode.RightShift then
        toggleMainVisibility()
    end
end))

CloseBtn.MouseButton1Click:Connect(unload)
LockBtn.MouseButton1Click:Connect(lockPanel)
MinBtn.MouseButton1Click:Connect(function()
    Minimized = not Minimized
    Content.Visible = not Minimized
    Sidebar.Visible = not Minimized
    MinBtn.Text = Minimized and "+" or "—"
    Main.Size = Minimized and UDim2.fromOffset(580, 43) or UDim2.fromOffset(580, 405)
end)

notify("THANHBILL HUB · FINAL v6.1", "Da nang cap giao dien Sidebar & sua toan bo loi chuc nang!")

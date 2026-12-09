-- Custom skybox for Rivals (client-side, only you see it)
-- 1) Put your image in Delta's "workspace" folder and name it: sky_bk.png
--    (or upload it to Roblox as a Decal and paste the ID in USE_ASSET_ID)
--    (or set IMAGE_URL below so it downloads by itself)
-- 2) Run this script in Delta, or host it and use:
--    loadstring(game:HttpGet("YOUR_RAW_LINK"))()

local USE_ASSET_ID = nil        -- e.g. "rbxassetid://1234567890"  (leave nil to use the file)
local FILE_NAME    = "sky_bk.png"

-- Optional: separate image per face. Leave as nil to reuse the main image on every side.
local FACES = {
    Bk = nil, Ft = nil, Lf = nil, Rt = nil, Up = nil, Dn = nil,
}

local REMOVE_ATMOSPHERE = true  -- removes haze that can wash out the sky
local REMOVE_CLOUDS     = true

local Lighting = game:GetService("Lighting")

-- Optional: direct link to the PNG (e.g. GitHub raw link). If set, the image downloads automatically.
local IMAGE_URL = "https://raw.githubusercontent.com/hectorshabaana-stack/Lynx4-/refs/heads/main/sky_bk.png"

local function getTexture()
    if USE_ASSET_ID then return USE_ASSET_ID end
    if IMAGE_URL and writefile and not isfile(FILE_NAME) then
        local ok, data = pcall(game.HttpGet, game, IMAGE_URL)
        if ok and data then writefile(FILE_NAME, data) end
    end
    if not (isfile and isfile(FILE_NAME)) then
        warn("[Skybox] " .. FILE_NAME .. " not found in Delta workspace folder")
        return nil
    end
    return getcustomasset(FILE_NAME)
end

local mainTex = getTexture()
if not mainTex then return end

local function faceTex(face)
    local f = FACES[face]
    if not f then return mainTex end
    if f:find("rbxassetid://") then return f end
    return getcustomasset(f)
end

local applying = false
local function applySky()
    if applying then return end
    applying = true

    for _, obj in ipairs(Lighting:GetChildren()) do
        if obj:IsA("Sky") and obj.Name ~= "CustomSky"
            or (REMOVE_ATMOSPHERE and obj:IsA("Atmosphere")) then
            obj:Destroy()
        end
    end
    if REMOVE_CLOUDS then
        local terrainClouds = workspace.Terrain:FindFirstChildOfClass("Clouds")
        if terrainClouds then terrainClouds:Destroy() end
    end

    local sky = Lighting:FindFirstChild("CustomSky") or Instance.new("Sky")
    sky.Name = "CustomSky"
    sky.SkyboxBk = faceTex("Bk")
    sky.SkyboxFt = faceTex("Ft")
    sky.SkyboxLf = faceTex("Lf")
    sky.SkyboxRt = faceTex("Rt")
    sky.SkyboxUp = faceTex("Up")
    sky.SkyboxDn = faceTex("Dn")
    sky.CelestialBodiesShown = false
    sky.Parent = Lighting

    applying = false
end

applySky()

-- Re-apply when the game swaps maps / resets lighting
Lighting.ChildAdded:Connect(function(child)
    if child:IsA("Sky") and child.Name ~= "CustomSky"
        or (REMOVE_ATMOSPHERE and child:IsA("Atmosphere")) then
        task.wait()
        applySky()
    end
end)

print("[Skybox] Custom sky applied")
%20Pistols.json"><img src="preview/VoidPistols_Icon.webp" width="120"/></a><br/>
  <sub>Void Pistols</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Secondary/Energy%20pistols/hyperlaser%20over%20default%20energy.json"><img src="preview/HyperlaserGuns_Icon.webp" width="120"/></a><br/>
  <sub>hyperlaser over default energy</sub>
  </td>

  </tr>
  </table>
  </div>


  ### Exo


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Secondary/Exo/MidnightExogun.json"><img src="preview/MidnightFestiveExogun_Icon.webp" width="120"/></a><br/>
  <sub>MidnightExogun</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Secondary/Exo/Singularity.json"><img src="preview/Singularity_Icon.webp" width="120"/></a><br/>
  <sub>Singularity</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Secondary/Exo/pearl%20exo.json"><img src="preview/PearlExogun_Icon.webp" width="120"/></a><br/>
  <sub>pearl exo</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Secondary/Exo/singularity%20exo.json"><img src="preview/Singularity_Icon.webp" width="120"/></a><br/>
  <sub>singularity exo</sub>
  </td>

  </tr>
  </table>
  </div>



  ### Hand gun


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Secondary/Hand%20gun/Gumball%20Handgun.json"><img src="preview/GumballHandgun_Icon.webp" width="120"/></a><br/>
  <sub>Gumball Handgun</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Secondary/Hand%20gun/Pixelhandgun%20%281%29.json"><img src="preview/PixelHandgun_Icon.webp" width="120"/></a><br/>
  <sub>Pixelhandgun (1)</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Secondary/Hand%20gun/Stealth%20Pistol.json"><img src="preview/StealthHandgun_Icon.webp" width="120"/></a><br/>
  <sub>Stealth Pistol</sub>
  </td>

  </tr>
  </table>
  </div>



  ### Revolver


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Secondary/Revolver/Uh%20boneclaw%20rev.json"><img src="preview/BoneclawRevolver_Icon.webp" width="120"/></a><br/>
  <sub>Uh boneclaw rev</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Secondary/Revolver/keyrev.json"><img src="preview/Keyvolver_Icon.webp" width="120"/></a><br/>
  <sub>keyrev</sub>
  </td>

  </tr>
  </table>
  </div>



  ### Spray


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Secondary/Spray/key%20spray.json"><img src="preview/KeySpray_Icon.webp" width="120"/></a><br/>
  <sub>key spray</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Secondary/Spray/spray%20bottle.json"><img src="preview/SprayBottle_Icon.webp" width="120"/></a><br/>
  <sub>spray bottle</sub>
  </td>

  </tr>
  </table>
  </div>


  ### Uzi


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Secondary/Uzi/keyzi.json"><img src="preview/Keyzi_Icon.webp" width="120"/></a><br/>
  <sub>keyzi</sub>
  </td>

  </tr>
  </table>
  </div>



</details>

<details>
<summary><b>⚔️ Melee</b></summary>


  ### Battle Axe


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Battle%20Axe/NordicAxe.json"><img src="preview/NordicAxe_Icon.webp" width="120"/></a><br/>
  <sub>NordicAxe</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Battle%20Axe/keyttle%20%28Key%20Battle%20Axe%29.json"><img src="preview/KeyttleAxe_Icon.webp" width="120"/></a><br/>
  <sub>keyttle (Key Battle Axe)</sub>
  </td>

  </tr>
  </table>
  </div>


  ### Chainsaw


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Chainsaw/CHAINSAW-BUZ.json"><img src="preview/Buzzsaw_Icon.webp" width="120"/></a><br/>
  <sub>CHAINSAW-BUZ</sub>
  </td>

  </tr>
  </table>
  </div>


  ### Fist


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Fist/brass.json"><img src="preview/BrassKnuckles_Icon.webp" width="120"/></a><br/>
  <sub>brass</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Fist/pumpkinfist%20over%20boxing%20gloves.json"><img src="preview/PumpkinClaws_Icon.webp" width="120"/></a><br/>
  <sub>pumpkinfist over boxing gloves</sub>
  </td>

  </tr>
  </table>
  </div>



  ### Katana


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Katana/arch%20katana.json"><img src="preview/ArchKatana_Icon.webp" width="120"/></a><br/>
  <sub>arch katana</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Katana/crystal%20katana.json"><img src="preview/CrystalKatana_Icon.webp" width="120"/></a><br/>
  <sub>crystal katana</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Katana/keytana.json"><img src="preview/Keytana_Icon.webp" width="120"/></a><br/>
  <sub>keytana</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Katana/linked%20sword.json"><img src="preview/LinkedSword_Icon.webp" width="120"/></a><br/>
  <sub>linked sword</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Katana/riptide%20%281%29.json"><img src="preview/RiptideKatana_Icon.webp" width="120"/></a><br/>
  <sub>riptide (1)</sub>
  </td>

  </tr>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Katana/saber%20over%20default%20katana.json"><img src="preview/Saber_Icon.webp" width="120"/></a><br/>
  <sub>saber over default katana</sub>
  </td>

  </tr>
  </table>
  </div>



  ### Knife


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Knife/Candy%20cane%20%281%29.json"><img src="preview/CandyCane_Icon.webp" width="120"/></a><br/>
  <sub>Candy cane (1)</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Knife/Keyrambit.json"><img src="preview/Keyrambit_Icon.webp" width="120"/></a><br/>
  <sub>Keyrambit</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Knife/armature%20default.json"><img src="preview/Armature001_Icon.webp" width="120"/></a><br/>
  <sub>armature default</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Knife/caladbolg%20%28Anim%20only%20I%20think%29.json"><img src="preview/Caladbolg_Icon.webp" width="120"/></a><br/>
  <sub>caladbolg (Anim only I think)</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Knife/keylisong%20over%20balisong.json"><img src="preview/Keylisong_Icon.webp" width="120"/></a><br/>
  <sub>keylisong over balisong</sub>
  </td>

  </tr>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Knife/pencil%20over%20default%20knife.json"><img src="preview/Pencil_Icon.webp" width="120"/></a><br/>
  <sub>pencil over default knife</sub>
  </td>

  </tr>
  </table>
  </div>



  ### Maul


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Maul/BanHammer.json"><img src="preview/BanHammer_Icon.webp" width="120"/></a><br/>
  <sub>BanHammer</sub>
  </td>

  </tr>
  </table>
  </div>


  ### Riot


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Riot/EnergyShield.json"><img src="preview/EnergyShield_Icon.webp" width="120"/></a><br/>
  <sub>EnergyShield</sub>
  </td>

  </tr>
  </table>
  </div>



  ### Scythe


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Scythe/Bug%20Net%20over%20Default%20Scythe.json"><img src="preview/BugNet_Icon.webp" width="120"/></a><br/>
  <sub>Bug Net over Default Scythe</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Scythe/Keythe%20over%20Default%20Scythe.json"><img src="preview/Keythe_Icon.webp" width="120"/></a><br/>
  <sub>Keythe over Default Scythe</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Scythe/Palm%20Scythe.json"><img src="preview/PalmScythe_Icon.webp" width="120"/></a><br/>
  <sub>Palm Scythe</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Scythe/anchor%20scythe.json"><img src="preview/Anchor_Icon.webp" width="120"/></a><br/>
  <sub>anchor scythe</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Scythe/bat%20scythe.json"><img src="preview/BatScythe_Icon.webp" width="120"/></a><br/>
  <sub>bat scythe</sub>
  </td>

  </tr>
  <tr>

  <td align="center" width="20%">
  <a href="skins/Melee/Scythe/cryo.json"><img src="preview/CryoScythe_Icon.webp" width="120"/></a><br/>
  <sub>cryo</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Scythe/crystal%20syth%20over%20normal%20syth%20%281%29.json"><img src="preview/CrystalScythe_Icon.webp" width="120"/></a><br/>
  <sub>crystal syth over normal syth (1)</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/Melee/Scythe/sakrua%20sycthe.json"><img src="preview/SakuraScythe_Icon.webp" width="120"/></a><br/>
  <sub>sakrua sycthe</sub>
  </td>

  </tr>
  </table>
  </div>



</details>

<details>
<summary><b>🎒 Utility</b></summary>


  ### Greanade


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/utility/Greanade/WaterBalloon%20%281%29.json"><img src="preview/WaterBalloon_Icon.webp" width="120"/></a><br/>
  <sub>WaterBalloon (1)</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/utility/Greanade/dynamite%20%28grenade%29.json"><img src="preview/Dynamite_Icon.webp" width="120"/></a><br/>
  <sub>dynamite (grenade)</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/utility/Greanade/keynade.json"><img src="preview/Keynade_Icon.webp" width="120"/></a><br/>
  <sub>keynade</sub>
  </td>

  </tr>
  </table>
  </div>



  ### Jumppad


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/utility/Jumppad/BouncyHouse%20%28colorless%29.json"><img src="preview/BounceHouse_Icon.webp" width="120"/></a><br/>
  <sub>BouncyHouse (colorless)</sub>
  </td>

  </tr>
  </table>
  </div>


  ### Mototv


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/utility/Mototv/Arch%20Molotov%20green%20flame.json"><img src="preview/ArchMolotov_Icon.webp" width="120"/></a><br/>
  <sub>Arch Molotov green flame</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/utility/Mototv/Arch%20Molotov%20red%20flame.json"><img src="preview/ArchMolotov_Icon.webp" width="120"/></a><br/>
  <sub>Arch Molotov red flame</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/utility/Mototv/norm%20molly%20to%20vexed%20candle.json"><img src="preview/VexedCandle_Icon.webp" width="120"/></a><br/>
  <sub>norm molly to vexed candle</sub>
  </td>

  </tr>
  </table>
  </div>


  ### Satchel


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/utility/Satchel/notebook%20satchel.json"><img src="preview/NotebookSatchel_Icon.webp" width="120"/></a><br/>
  <sub>notebook satchel</sub>
  </td>

  </tr>
  </table>
  </div>



  ### WarHorn


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/utility/WarHorn/air%20horn%20%28war%20horn%29.json"><img src="preview/AirHorn_Icon.webp" width="120"/></a><br/>
  <sub>air horn (war horn)</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/utility/WarHorn/bone%20claw%20war%20horn.json"><img src="preview/BoneclawHorn_Icon.webp" width="120"/></a><br/>
  <sub>bone claw war horn</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/utility/WarHorn/mammoth%20warhorn.json"><img src="preview/MammothHorn_Icon.webp" width="120"/></a><br/>
  <sub>mammoth warhorn</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/utility/WarHorn/megaphone%20war%20horn%20faced%20backwards.json"><img src="preview/Megaphone_Icon.webp" width="120"/></a><br/>
  <sub>megaphone war horn faced backwards</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/utility/WarHorn/trumpet%20%28warhorn%29.json"><img src="preview/Trumpet_Icon.webp" width="120"/></a><br/>
  <sub>trumpet (warhorn)</sub>
  </td>

  </tr>
  </table>
  </div>


  ### subspacetripmine


  <div align="center">

  <table>
  <tr>

  <td align="center" width="20%">
  <a href="skins/utility/subspacetripmine/DontPress.json"><img src="preview/Don%27tPress_Icon.webp" width="120"/></a><br/>
  <sub>DontPress</sub>
  </td>

  <td align="center" width="20%">
  <a href="skins/utility/subspacetripmine/spring%20over%20default.json"><img src="preview/Spring_Icon.webp" width="120"/></a><br/>
  <sub>spring over default</sub>
  </td>

  </tr>
  </table>
  </div>


</details>

---

## 🎁 Wraps

Bubble wrap skins:

- [Glass](Wrap%20%28only%20for%20bubble%20wrap%29/glass.json)
- [Cherry Blossom](Wrap%20%28only%20for%20bubble%20wrap%29/cherry%20blossom%20wrap.json)

Find them in [`Wrap (only for bubble wrap)/`](Wrap%20(only%20for%20bubble%20wrap)).

---

## 🔊 Kill & Hit Sounds

- [Hit sounds](Kill%20and%20hit%20sound/Hit%20sounds.json)
- [MEOW sound (kill)](Kill%20and%20hit%20sound/MEOW%20sound%20KILL%20working.json)
- [Body kill](Kill%20and%20hit%20sound/body%20kill%20working.json)
- [Head hits](Kill%20and%20hit%20sound/head%20hits%20working.json)
- [Kill confirmation](Kill%20and%20hit%20sound/killllll.json)

Find them all in [`Kill and hit sound/`](Kill%20and%20hit%20sound).

---

## 🚀 How to Use

| Step | What to do |
|:---:|---|
| 1️⃣ | Install [Fleasion](https://github.com/fleasion/Fleasion) — Windows, macOS, and Linux/Sober are all supported. |
| 2️⃣ | Download the config(s) you want from this repo. |
| 3️⃣ | Open Fleasion → **Open Config** — this opens your config folder. Paste/move the downloaded file(s) there. |
| 4️⃣ | Back in Fleasion, click **Enable** on the config to activate it. |


---

## 📌 Others

- **All configs in this repository are collected from the community — none of them are made or owned by me.** Full credit goes to their original creators. This repo just organizes them for easy access.
- This pack only works with [Fleasion](https://github.com/fleasion/Fleasion), which performs **client-side only** asset replacement — other players never see your changes. Roblox has stated these modifications aren't officially permitted, so use at your own discretion.
- Released under the [MIT License](LICENSE).

## 🧱 object.dat Extension Support

### 📄 Description

The `object.dat` file contains **physical and behavioral definitions** for map objects (not models or draw distances – those are in IDE files).  
This includes parameters like **mass, collision response, smashability, explosion effects, and more**.

FastLoader allows you to add new `.txt` files with properly formatted object data into ModLoader.  
All lines will be injected into `data/object.dat` without overwriting base game entries.

This is especially useful when adding **custom breakable props**, **physics objects**, or **exploding scenery**.

---

### ⚙️ Format

Each line defines the physical properties of a map object using this structure:

```
objectName  mass  turnMass  airResist  elasticity  submerged  uproot  dmgMult  dmgEffect  colResponse  avoidCam  explosion
fxType  fxOffsetX  fxOffsetY  fxOffsetZ  fxName
smashMult  breakVx  breakVy  breakVz  breakRand  gunBreak  sparks
```

---

### 🧩 Field Overview

**General Physics:**

- `mass` – 1 to 50000 (kg)  
- `turnMass` – kg·m² (rotational inertia)  
- `airResist` – 0.0 = high resistance, 1.0 = no resistance  
- `elasticity` – 0.0 = no bounce, 1.0 = full bounce  
- `submerged` – percent submerged (10–120)  
- `uproot` – force needed to uproot  
- `dmgMult` – collision damage multiplier (0.1–5.0)

**Damage Behavior:**

- `dmgEffect` – what happens when damaged:
  - `0`: none
  - `1`: change model
  - `20`: smash completely
  - `21`: change then smash
  - `200`: breakable
  - `202`: breakable then removed (no respawn)

- `colResponse` – special collision handling:
  - `0`: none
  - `1`: lamppost
  - `2`: small box
  - `3`: big box
  - `4`: fence
  - `5`: grenade
  - `6`: swing door
  - `7`: lock door
  - `8`: hanging object
  - `9`: pool ball

**Camera & Explosion:**

- `avoidCam` – camera avoids object (0 = no, 1 = yes)  
- `explosion` – 0 or FX trigger (effect must be defined)

**FX:**

- `fxType` – 0 = none, 1 = on hit, 2 = on destroy, 3 = both  
- `fxOffset` – x/y/z offset (x = -999.0 = collision point)  
- `fxName` – name of FX system (or `noname` if fxType = 0)

**Break Info:**

- `smashMult` – 1.0 = only smashable, larger = only breakable  
- `breakVx/Vy/Vz` – velocity of broken pieces  
- `breakRand` – randomness of break speed  
- `gunBreak` – 0 = not breakable by gun, 1 = breakable, 2 = smashable  
- `sparks` – 1 = emit sparks on impact

---

### 🧪 Example

```
prop_crate1 50.0 100.0 0.5 0.2 100 600 1.0 200 2 0 0
1 -999.0 0.0 0.0 fx_crate_smash
2.0 0.0 0.0 0.0 0.2 1 1
```

🪵 This creates a breakable crate with proper physics, effects, and spark emission.

---

### 💡 Notes

- Place the `.txt` file into your **ModLoader** folder.
- FastLoader merges the data on startup.
- Combine with IDE/IPL files for full in-game integration.

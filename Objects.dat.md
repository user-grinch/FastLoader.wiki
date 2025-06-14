## 🧱 objects.dat Extension Support

### 📄 Description

You can define new objects (props, environment elements, etc.) by creating a `.txt` file with definitions in the format used by `data/objects.dat`.

FastLoader will scan ModLoader for such `.txt` files and inject their content into the main `objects.dat` during startup.  
This allows you to add **custom objects** without overwriting the original file or manually merging changes.

This feature is especially useful when working with **custom maps**, **interiors**, or **prop packs**.

---

### 📦 Format

Each line defines one object and follows the same format as in `objects.dat`:

```
ID   modelName   txdName   drawDist   flags
```

- `ID` – unique object ID (between 15000 and 19999 recommended for user content)
- `modelName` – name of the DFF model file (without extension)
- `txdName` – name of the TXD texture dictionary (without extension)
- `drawDist` – draw distance (e.g. `200.0`)
- `flags` – object behavior flags (bitwise)

📘 Full documentation of `flags` is available [here](https://gta.fandom.com/wiki/Objects.dat)

---

### 🧪 Example

To add a new vending machine prop:

```
18000  prop_cola  vending_tex  90.0  0
```

Place this line in a file named e.g. `myprops_objects.txt` and drop it into your ModLoader folder.

✅ On startup, FastLoader will merge it into `objects.dat` automatically.

---

### 💡 Notes

- Original `objects.dat` entries are preserved.
- No need to edit or replace the base game files.
- Combine with IPL/IDE support to spawn and define placement.

## 🚗 Vehicle Audio Settings Support

### 📄 Description

When you install an **added vehicle**, modders should provide an audio configuration line to append to:

```
data/gtasa_vehicleAudioSettings.cfg
```
You can also **copy an existing line** from `gtasa_vehicleAudioSettings.cfg` and change the model name for your custom car.

The format is simple:  
**car name** followed by **14 values** separated by spaces.

### 🧠 FLA Audio File Structure

Below is the meaning of each field:

```
; (A) model name from IDE file : char[40]
;     - name is not static! You CAN define a new name if it's present in your IDE file.
;
; (B) VehicleType : __int16
;     0: car      1: motorcycle  2: bicycle   3: boat
;     4: heli     5: plane       6: none      7: used by none vehicle
;     8: train    9: trailer     10: special
;
; (C) EngineOnSound  : __int16
; (D) EngineOffSound : __int16
; (E) field_6        : __int8
; (F) field_8        : float
; (G) field_C        : float
; (H) HornTon        : __int8
; (I) HornHigh       : float
; (J) DoorSound      : __int8
; (K) field_19       : __int8
;
; (L) RadioNum : __int8  
;     1: Playback FM    2: K Rose          3: K-DST         4: Bounce FM  
;     5: SF-UR          6: Los Santos      7: Radio X       8: CSR 103.9  
;     9: K-JAH West     10: Master Sounds  11: WCTR         12: User tracks  
;     13: none
;
; (M) RadioType : __int8  
;     -1 = no radio, 0 = civilian, 1 = special, 2 = may not exist, 3 = emergency
;
; (N) vehicleTypeForAudio : __int8  
; (O) increaseTheVolume   : float
```


### ✅ Example

To add audio support for a custom vehicle:

1. Create a `.txt` file (e.g. `sacgburrito_audio.txt`)
2. Add this line:

```
sacgburrito 0 137 136 0 0.78 1.0 7 1.12246 4 0 13 3 38 0.0
```

3. Place the file into your **ModLoader** folder.

> 💡 FastLoader will detect this line and ensure it’s automatically injected into `gtasa_vehicleAudioSettings.cfg` on game launch.

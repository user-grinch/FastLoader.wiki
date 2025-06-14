## Description
When you intstall an added vehicle modder should provide you an audio line to add to the data/gtasa_vehicleAudioSettings.cfg
Format is following - car name and 14 numbers separated by a space

##FLA audio file description
; (A) model name from IDE file : char[40]
;	- name is not static! You CAN add a new name here if you defined a new vehicle in IDE file!!
;
; (B) VehicleType : __int16
;
;		0: car		1: motorcycle		2: bicycle		3: boat
;		4: heli		5: plane			6: none veh		7: used by none vehicle
;		8: train	9: trailer			10: special
;
; (C) EngineOnSound : __int16
; (D) EngineOffSound : __int16
; (E) field_6 : __int8
; (F) field_8 : float
; (G) field_C : float
; (H) HornTon : __int8
; (I) HornHigh : float
; (J) DoorSound : __int8
; (K) field_19 : __int8
;
; (L) RadioNum : __int8
;
;	1: Playback FM		2: K Rose				3: K-DST	4: Bounce FM
;	5: SF-UR			6: Los Santos			7: Radio X	8: CSR 103.9
;	9: K-JAH West		10: Master Sounds 98.3	11: WCTR	12: User tracks
;	13: none
;
; (M) RadioType : __int8 	(-1 = no radio, 0 = civilian, 1 = special, 2 = may not exist, 3 = emergency)
; (N) vehicleTypeForAudio : __int8
; (O) increaseTheVolume : float

You can also copy another line from gtasa_vehicleAudioSettings.cfg if you want to install your car as added vehicle. 

## Example

Create a .txt file with this line and put into modloader. FastLoader will load it and you will have sound for an added car.
```
sacgburrito 0 137 136 0 0.78 1.0 7 1.12246 4 0 13 3 38 0.0
```








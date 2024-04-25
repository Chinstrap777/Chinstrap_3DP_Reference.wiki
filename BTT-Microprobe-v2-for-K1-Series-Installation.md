
[FAQ_v1.1_-_Use_microprobe_for_K1_EN.pdf](https://github.com/Chinstrap777/Chinstrap_3DP_Reference/files/15119743/FAQ_v1.1_-_Use_microprobe_for_K1_EN.pdf)
[Instructions](https://cdn.discordapp.com/attachments/1181890048933773312/1232342135039328316/FAQ_v1.1_-_Use_microprobe_for_K1_EN.pdf?ex=662bbe8c&is=662a6d0c&hm=d4c5826d37a8aefa9622577fae15c1e4188993c7363760a0c97ee4add1d0a4d5&)

> # Model
[Model by Mr. Ferro](Resources/K1_BIQU_MicroProbe_Adapter_v1.step)
<img width="447" alt="Screenshot 2024-04-25 at 1 41 47 PM" src="https://github.com/Chinstrap777/Chinstrap_3DP_Reference/assets/147956858/0948ab5b-f092-492f-8d4a-0b4ef4df0ee9">
Place a picture of the mod here  
# Information  
* This mod requires the installation of [Other Prerequisite Mod Link](https://www.anywebsite.com)  
* Be sure to use 2 spaces at the end of a line to force a break.  
```  
This is how you create a copy-able code line 
```  
  
* Pros of this mod:  
    * Pro #1  
    * Pro #2  
* Cons of this mod:  
    * Con #1  
    * Con #2

# BOM
| Description | QTY | Link to product
| :- | :- | :-
| Item #1 | 1 | [Amazon](https://www.amazon.com)  
| Item #2 | 1 | [Amazon](https://www.amazon.com)
| Item #3 | 1 | [Amazon](https://www.amazon.com)

# Tools required
- 2.5mm hex key  
  
# Recommended Print Setting  
  
| Parameter | Setting |
| :- | :- |
| Material | ASA |
| Layer Height | 0.2 |
| Perimeters/walls | 0.6 |
| Top/Bottom | 1 mm |
| infill | 50% |
| supports | tree |  
| Brim | 8 mm |  

**INSERT ORIENTATION PREVIEW HERE**



# Assembly \ Installation  
- Step 1  
    - substep 1  
        - sub-substep 1  
        - [video](https://youtu.be/4kJ_ahcDnwE?si=lfLyZSnfYw8mdQuE)  
    - substep 2  
  
# Configuration
- Provide one copy-able block to add into printer.cfg. You may add more blocks if there are separate areas to copy/paste
  
```  
[stepper_x]
step_pin: PC2
dir_pin: !PB9
enable_pin: !PC3
microsteps: 32
rotation_distance: 72
endstop_pin: tmc2209_stepper_x:virtual_endstop
position_endstop: 306.5
position_min: -2
position_max: 306.5
homing_speed: 36
homing_retract_dist:0
```  
  
Then add another block for macros.  
  
```  
[gcode_macro LOAD_MATERIAL]
gcode:
  LOAD_MATERIAL_CLOSE_FAN2
  M109 S{printer.custom_macro.default_extruder_temp}
  G91
  G1 E80 F180
  LOAD_MATERIAL_RESTORE_FAN2
```  
  
# Credits
- Be sure to give credit to those who have helped you and others with this mod.
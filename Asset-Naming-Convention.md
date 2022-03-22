Asset names must contain only letter, digits and underscores.  
Asset names must be in: `Pascal_Snake_Case`.

`Automated` column indicates that that type of asset can be renamed via `asset naming manager`.

## Meshes
|Type|Prefix|Suffix|Example|Automated|
|:----|:----|:----:|:----:|:----:|
|`Static Mesh`|`SM`||`SM_Chair`|`Yes`|
|`Skeletal Mesh`|`SKM`||`SKM_Player`|`Yes`|
|`Skeleton`|`SK`||`SK_Player`|`Yes`|

## Physics
|Type|Prefix|Suffix|Example|Automated|
|:----|:----|:----:|:----:|:----:|
|`Physical Asset`|`PA`||`PA_Player`|`Yes`|
|`Physical Material`|`PM`||`PM_Concrete`|`Yes`|

## Levels/Maps
|Type|Prefix|Suffix|Example|Automated|
|:----|:----|:----:|:----:|:----:|
|`Level Persistent`|`LVL`||`LVL_Stadium`|`No`|

## Levels/Maps Streaming
If base level name is `Stadium`, then streaming levels must have same name appended with appropriate suffix. Examples are below
|Type|Prefix|Suffix|Example|Automated|
|:----|:----|:----:|:----:|:----:|
|`Level Geometry`|`LVL`|`_Geo`|`LVL_Stadium_Geo`|`No`|
|`Level Lighting`|`LVL`|`_Light`|`LVL_Stadium_Light`|`No`|
|`Level Audio`|`LVL`|`_Audio`|`LVL_Stadium_Audio`|`No`|
|`Level Gameplay`|`LVL`|`_Gameplay`|`LVL_Stadium_Gameplay`|`No`|

## Blueprints
Below is most common blueprint types that are defined by default. In All other cases if blueprint class not specified we will just add `BP` prefix to it.
You can turn on ClassNameAsSuffix option, if you want to append class as suffix to asset name.

|Type|Prefix|Suffix|Example|Automated|
|:----|:----|:----:|:----:|:----:|
|`Blueprint`|`BP`||`BP_Car`|`Yes`|
|`Blueprint Actor`|`BP`||`BP_Car`|`Yes`|
|`Blueprint Actor Component`|`BP`|`Comp`|`BP_CarEngine_Comp`|`Yes`|
|`Blueprint Scene Component`|`BP`|`Comp`|`BP_Tree_Comp`|`Yes`|
|`Blueprint Pawn`|`BP`|`Pawn`|`BP_Player_Pawn`|`Yes`|
|`Blueprint Character`|`BP`|`Char`|`BP_Player_Char`|`Yes`|
|`Blueprint PlayerController`|`BP`|`Ctrl`|`BP_Player_Ctrl`|`Yes`|
|`Blueprint Game Mode`|`BP`|`GM`|`BP_Main_GM`|`Yes`|
|`Blueprint Animation`|`BPA`||`BPA_Player`|`Yes`|
|`Blueprint Widget`|`BPW`||`BPW_MainMenu`|`Yes`|
|`Blueprint Function Library`|`BPFL`||`BPFL_Asset`|`Yes`|
|`Blueprint Macro Library`|`BPML`||`BPML_Asset`|`Yes`|
|`Blueprint Interface`|`BPI`||`BPI_PlayerActions`|`Yes`|
|`Blueprint Enum`|`BPE`||`BPE_CarType`|`Yes`|
|`Blueprint Struct`|`BPS`||`BPS_CarInfo`|`Yes`|
|`Blueprint Tutorial`|`BPT`||`BPT_SequenceGeneration`|`Yes`|

## Animation
|Type|Prefix|Suffix|Example|Automated|
|:----|:----|:----:|:----:|:----:|
|`Anim Sequence`|`A`||`A_PlayerWalk`|`Yes`|
|`Anim Montage`|`AM`||`AM_PlayerHit`|`Yes`|
|`Anim Composite`|`AC`||`AC_PlayerHit`|`Yes`|
|`Anim Offset`|`AO`||`AO_Player`|`Yes`|
|`Anim Offset 1D`|`AO`|`1D`|`AO_Player_1D`|`Yes`|
|`Anim BlendSpace`|`ABS`||`ABS_PlayerLoco`|`Yes`|
|`Anim BlendSpace 1D`|`ABS`|`1D`|`ABS_PlayerLoco_1D`|`Yes`|
|`Anim Layer Interface`|`ALI`||`ALI_Player`|`Yes`|
|`Anim Sharing Setup`|`A`|`SS`|`A_Player_SS`|`Yes`|
|`Anim Bone Compression Settings`|`A`|`BCS`|`A_Player_BCS`|`Yes`|
|`Anim Curve Compression Settings`|`A`|`CCS`|`A_Player_CCS`|`Yes`|
|`Control Rig`|`A`|`Rig`|`A_Player_Rig`|`Yes`|
|`Control Rig Gizmo Library`|`A`|`RGL`|`A_Player_RGL`|`Yes`|
|`Pose Asset`|`A`|`Pose`|`A_Player_Pose`|`Yes`|
|`Level Sequence`|`LS`||`LS_Shot01`|`Yes`|
|`Template Sequence`|`TS`||`TS_Shot01`|`Yes`|
|`Camera Anim Sequence`|`LS`||`LS_CameraShot01`|`Yes`|


|Type|Prefix|Suffix|Example|
|:----|:----|:----:|:----:|
|`Editor Utility Blueprint`|`BP_`|`EUB`|`BP_SequenceGenerator_EUB`|
|`Editor Utility Widget`|`BP_`|`EUW`|`BP_SequenceGenerator_EUW`|
|**Materials**||||
|`Material`|`M_`||`M_Chair`|
|`Material Instance`|`MI_`||`MI_Chair_Red`|
|`Material Layer`|`ML_`||`ML_Chair`|
|`Material Layer Blend`|`MLB_`||`MLB_Chair`|
|`Material Post Process`|`MPP_`||`MPP_MotionBlur`|
|`Material Function`|`MF_`||`MF_VertexAnimation`|
|`Material Parameter Collection`|`MPC_`||`MPC_CrowdAnimController`|
|`Subsurface Profile`|`SSP_`||`SSP_Player`|
|`Physical Material`|`M_`|`Phys`|`M_Concrete_Phys`|
|`Decal`|`MD_`||`MD_Line_Red_01`|
|**Textures**||||
|`Texture (Diffuse/Albedo/Base Color)`|`T_`|`_COL`|`T_Ball_Red_D`|
|`Texture (Normal)`|`T_`|`_NRM`|`T_Ball_N`|
|`Texture (Roughness)`|`T_`|`_R`|`T_Ball_R`|
|`Texture (Alpha/Opacity)`|`T_`|`_OP`|`T_Ball_A`|
|`Texture (Ambient Occlusion)`|`T_`|`_AO`|`T_Ball_AO`|
|`Texture (Bump)`|`T_`|`_BMP`|`T_Ball_B`|
|`Texture (Emissive)`|`T_`|`_EM`|`T_Ball_E`|
|`Texture (Mask)`|`T_`|`_MSK`|`T_Ball_Mask`|
|`Texture (Specular)`|`T_`|`_SPC`|`T_Ball_S`|
|`Texture (Metallic)`|`T_`|`_MET`|`T_Ball_M`|
|`Texture (Packed)`|`T_`|`_ORM`, `_RMO`|`T_Ball_ORM`, `T_Ball_RMO`|
|`Texture Cube, HDR`|`T_`|`HDR`|`T_Stadium_HDR`|
|`Render Target`|`RT_`||`RT_WaterDroplet`|
|`Render Target2D`|`RT_`|`2D`|`RT_WaterDroplet_2D`|
|`Render Target2D Array`|`RT_`|`2DARR`|`RT_WaterDroplet_2DARR`|
|`Render CanvasTarget2D`|`RT_`|`Canvas2D`|`RT_WaterDroplet_Canvas2D`|
|`Render Target Cube`|`RT_`|`Cube`|`RT_WaterDroplet_Cube`|
|`Render Target Volume`|`RT_`|`Volume`|`RT_WaterDroplet_Volume`|
|`Media Texture`|`T_`|`Media`|`T_WaterDroplet_Cube_Media`|
|`Volume Texture`|`T_`|`Volume`|`T_WaterDroplet_Volume`|
|**FX**||||
|`Particle System (Cascade)`|`FX_`|`Cascade`|`FX_Fire_Cascade`|
|`Niagara System`|`FX_`|`System`|`FX_Fire_System`|
|`Niagara Emitter`|`FX_`|`Emitter`|`FX_FireSparkle_Emitter`|
|`Niagara Dynamic Input Script`|`FX_`|`NDIS`|`FX_FireSpeed_NDIS`|
|`Niagara Effect Type`|`FX_`|`Type`|`FX_FireWhite_Type`|
|`Niagara Function Script`|`FX_`|`NFS`|`FX_FireDirection_NFS`|
|`Niagara Module Script`|`FX_`|`NMS`|`FX_FireTypes_NMS`|
|`Niagara Parameter Collection`|`FX_`|`_PC`|`NP_FireTypes_PC`|
|`Niagara Parameter Collection Instance`|`FX_`|`_PCI`|`FX_FireTypes_PCI`|
|`Niagara Parameter Definition`|`FX_`|`_DEF`|`FX_FireTypes_DEF`|
|**Animations**||||
|`Animation Sequence`|`AN_`||`AN_Player_Idle`|
|`Animation Blueprint`|`ABP_`||`ABP_Player`|
|`Animation Montage`|`AM_`||`AM_Player_Hit`|
|`Animation Composite`|`AC_`||`AC_Player_WalkCycle`|
|`Animation Pose Asset`|`A_`|`Pose`|`A_Player_Pose`|
|`Anim Bone Compression Settings`|`A_`|`BCS`|`A_Player_BCS`|
|`Anim CurveCompression Settings`|`A_`|`CCS`|`A_Player_CCS`|
|`Level Sequence`|`LS_`||`LS_CameraShot_01`|
|`Blend Space`|`BS_`||`BS_Player_Locomotion`|
|`Blend Space 1D`|`BS_`|`1D`|`BS1_Player_WalkToRun_1D`|
|`Aim Offset`|`AO_`||`AO_Player`|
|`Aim Offset 1D`|`AO_`|`1D`|`AO_Player_1D`|
|`Skeletal Mesh`|`SKM_`||`SKM_Player`|
|`Static Mesh`|`SM_`||`SM_Player`|
|`Skeleton`|`SK_`||`SK_Player`|
|`Physics Asset`|`PA_`||`PA_Player`|
|**AI**||||
|`Behavior Tree`|`BT_`||`BT_Player`|
|`Blackboard Data`|`BB_`||`BB_Player`|
|`Environment Query System`|`EQS_`||`EQS_Player`|
|`Task`|`AI_`|`Task`|`AI_Player_Task`|
|`Service`|`AI_`|`Service`|`AI_Player_Service`|
|`Decorator`|`AI_`|`Decorator`|`AI_Player_Decorator`|
|**Foliage**||||
|`Foliage Actor`|`FOL_`||`FOL_Grass`|
|`Foliage Instance Static Mesh`|`FOL_`|`ISM`|`FOL_Grass_ISM`|
|`Landscape Grass Type`|`FOL_`|`LGT`|`FOL_Grass_LGT`|
|**Slate**||||
|`Slate Brush Asset`|`SLT_`|`Brush`|`SLT_Border_Brush`|
|`Slate Widget Style Asset`|`SLT_`|`WSA`|`SLT_Border_WSA`|
|`Font`|`Font_`||`Font_Roboto`|
|**Paper2D**||||
|`Paper2D Flipbook`|`P2_`|`Flipbook`|`P2_PlayerWalk_Flipbook`|
|`Paper2D Sprite`|`P2_`|`Sprite`|`P2_Player_Sprite`|
|`Paper2D Tile Map`|`P2_`|`TileMap`|`P2_Player_TileMap`|
|`Paper2D Tile Set`|`P2_`|`TileSet`|`P2_Player_TileSet`|
|**Sound**||||
|`Dialog Voice`|`S_`|`DV`|`S_Male_DV`|
|`Dialog Wave`|`S_`|`DW`|`S_Male_DW`|
|`Sound Class`|`S_`|`Class`|`S_Male_Class`|
|`Sound Concurrency`|`S_`|`Concurrency`|`S_Male_Concurrency`|
|`Sound Cue`|`S_`|`Cue`|`S_Male_Cue`|
|`Sound Mix`|`S_`|`Mix`|`S_Male_Mix`|
|`Sound Wave`|`S_`|`Wave`|`S_Male_Wave`|
|`Sound Attenuation`|`S_`|`ATT`|`S_Male_ATT`|
|**Sound Effects**||||
|`Reverb Effect`|`SX_`|`Reverb`|`SX_Male_Reverb`|
|**Misc**||||
|`Data Asset`|`DA_`||`DA_PlayerInfo`|
|`Data Table`|`DT_`||`DT_PlayerInfo`|
|`Curve Float`|`C_`|`F`|`C_AnimationBlendWeight_F`|
|`Curve Vector`|`C_`|`V`|`C_AnimationBlendWeight_V`|
|`Curve Linear Color`|`C_`|`LC`|`C_AnimationBlendWeight_LC`|
|`Enumaration`|`E_`||`E_CarNames`|
|`Structure`|`F_`||`F_CarData`|
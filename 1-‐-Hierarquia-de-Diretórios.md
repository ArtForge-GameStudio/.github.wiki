***
![image](https://github.com/ArtForge-GameStudio/.github/assets/14657360/be276c8f-3c7c-422a-9a8c-96a0d42bf1ba)

A organização da estrutura de arquivos e pastas desempenha um papel crucial na eficiência e na facilidade de manutenção. A hierarquia bem organizada não apenas facilita a navegação, mas também otimiza o fluxo de trabalho e a colaboração entre membros da equipe. Segue abaixo a estrutura de diretórios dos nossos projetos.
***

## Estrutura de Diretórios Utilizada
```
ProjectRoot
├── Content
│   ├── Assets
│   │   ├── Animations
│   │   │   ├── Player
│   │   │   │   ├── BaseMovimentation
│   │   │   │   │   ├── [] AN_PlayerIdle
│   │   │   │   │   └── [] ...
│   │   │   │   ├── Combat
│   │   │   │   ├── Climbing
│   │   │   │   ├── Dialogues
│   │   │   │   ├── Interactions
│   │   │   │   └── ...
│   │   │   ├── NPC_Merchant
│   │   │   └── ...
│   │   ├── Models
│   │   │   ├── Architectures
│   │   │   │   ├── CastleWall01
│   │   │   │   │   ├── [] MI_CastleWall01_Mat01
│   │   │   │   │   ├── [] SM_CastleWall01
│   │   │   │   │   ├── [] T_CastleWall01_AL
│   │   │   │   │   ├── [] T_CastleWall01_NM
│   │   │   │   │   └── ...
│   │   │   │   ├── Pillar01
│   │   │   │   └── ...
│   │   │   ├── Characters
│   │   │   │   ├── Enemy01
│   │   │   │   │   ├── [] MI_Enemy01_Mat01
│   │   │   │   │   ├── [] SM_Enemy0101
│   │   │   │   │   ├── [] T_Enemy01_AL
│   │   │   │   │   ├── [] T_Enemy01_NM
│   │   │   │   │   └── ...
│   │   │   │   ├── Player
│   │   │   │   └── ...
│   │   │   ├── Environments
│   │   │   ├── Furnitures          
│   │   │   └── Nature
│   │   ├── PrototypeObjects
│   │   │   ├── LevelBlockout
│   │   │   │   ├── Materials
│   │   │   │   │   ├── [] MI_Prototype01
│   │   │   │   │   └── ...
│   │   │   │   └── Meshes            
│   │   │   └── LightCorrection
│   │   │       ├── [] SM_LightCorrector
│   │   │       ├── [] MI_LightCorrector_Mat01
│   │   │       └── ...
│   │   └── Surfaces
│   │       ├── Forest01
│   │       │   ├── [] T_Forest01_AL
│   │       │   ├── [] T_Forest01_CP
│   │       │   └── ...
│   │       ├── Grass01
│   │       └── ...     
│   ├── Blueprints
│   │   ├── Components
│   │   │   ├── [] BP_InventorySystem
│   │   │   ├── [] BP_ClimbSystem
│   │   │   └── ...
│   │   ├── Enemies
│   │   │   ├── Enemy01
│   │   │   │   ├── [] BP_IAEnemy01
│   │   │   │   └── ...
│   │   │   └── ...
│   │   ├── NPCs
│   │   └── Player
│   ├── Developers
│   │   ├── YourUserName
│   │   │   ├── [] BP_TestObject01
│   │   │   └── ...
│   │   └── ...
│   ├── GameModes
│   │   ├── Gameplay
│   │   │   ├── [] GM_PlayerGameMode_DEFAULT
│   │   │   └── ...
│   │   └── UI
│   ├── UI
│   │   ├── Widgets
│   │   │   ├── [] UI_MainMenu
│   │   │   ├── [] UI_OptionsMenu
│   │   │   └── ...
│   │   ├── Elements          
│   │   └── Fonts
│   ├── ProjectSettings
│   │   ├── [] T_SplashProject
│   │   └── ...
│   ├── Sounds
│   │   ├── OST
│   │   │   ├── [] SW_MainMenu_Theme
│   │   │   └── ...
│   │   └── SFX
│   ├── Scenes
│   │   ├── MapLevels
│   │   │   ├── Level01
│   │   │   │   ├── Layers
│   │   │   │   │   ├── [] LL_GrassLayer_LayerInfo
│   │   │   │   │   └── ...
│   │   │   │   ├── [] MAP_Level01
│   │   │   │   └── ...
│   │   │   └── ...
│   │   └── UILevels
│   │       ├── [] UMAP_MainMenu
│   │       └── ...
│   ├── VFX
│   │   ├── Particles
│   │   │   ├── Explosion01
│   │   │   │   ├── [] NE_Explosion01
│   │   │   │   ├── [] T_Explosion01_Particle01
│   │   │   │   └── ...
│   │   │   └── ...
│   │   ├── Shaders
│   │   │   ├── Materials
│   │   │   │   ├── [] M_MaterialMaster01
│   │   │   │   └── ...
│   │   │   ├── MaterialFunctions
│   │   │   │   ├── AssetMaterial
│   │   │   │   │   ├── [] MF_BlendNoise
│   │   │   │   │   └── ...
│   │   │   │   ├── COMMON
│   │   │   │   │   ├── [] MF_UVTileFunction
│   │   │   │   │   └── ...
│   │   │   │   ├── RiverMaterial
│   │   │   │   └── ...
│   │   │   └── SourceTextures
│   │   │       ├── [] T_MipMapChecker
│   │   │       ├── [] T_Checker2k
│   │   │       └── ...
│   │   └── LUTs
│   │       ├── BLACK_LUTs
│   │       │   ├── [] LUT_Black01
│   │       │   └── ...
│   │       └── ...
│   └── C++ Classes
│       ├── ProjectName
│       │   ├── [] GMCD_CppGameMode_DEFAULT
│       │   └── ...
│       ├── Climb_MODULE
│       │   ├── Private
│       │   │   ├── [] CD_PlayerCharacter
│       │   │   ├── [] ICD_PlayerCombat
│       │   │   └── ...
│       │   └── Public
│       ├── Combat_MODULE
│       └── ...
├── [] .gitignore
├── [] .gitattributes
├── [] LICENSE
└── [] README
```
***
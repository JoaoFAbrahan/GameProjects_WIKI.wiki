***
![HierarquiaDeDiretorios](https://github.com/user-attachments/assets/c53aff8d-fa2d-4288-a649-7cfceeacb875)


A organização da estrutura de arquivos e pastas desempenha um papel crucial na eficiência e na facilidade de manutenção. A hierarquia bem organizada não apenas facilita a navegação, mas também otimiza o fluxo de trabalho e a colaboração entre membros da equipe. Segue abaixo a estrutura de diretórios dos nossos projetos.
***

## Estrutura de Diretórios Utilizada
```
ProjectRoot
├── Content
│   ├── Assets
│   │   ├── BlueprintProps
│   │   │   ├── Architectures
│   │   │   │   ├── AncientRuins
│   │   │   │   ├── Cities
│   │   │   │   │   ├── FactionName
│   │   │   │   │   └── ...
│   │   │   │   ├── Dungeon
│   │   │   │   │   ├── DungeonName
│   │   │   │   │   └── ...
│   │   │   │   ├── Furnitures
│   │   │   │   └── Others
│   │   │   ├── Characters
│   │   │   │   ├── Bosses
│   │   │   │   ├── Fauna
│   │   │   │   │   ├── Arid
│   │   │   │   │   ├── Cold
│   │   │   │   │   ├── Forests
│   │   │   │   │   ├── Grasslands
│   │   │   │   │   ├── Underwater
│   │   │   │   │   └── Wetlands
│   │   │   │   ├── NPCs
│   │   │   │   │   ├── RaceName
│   │   │   │   │   └── ...
│   │   │   │   ├── Enemies
│   │   │   │   │   ├── Humanoids
│   │   │   │   │   ├── Monsters
│   │   │   │   │   └── ...
│   │   │   │   └── Playable
│   │   │   │       ├── CharacterName
│   │   │   │       └── ...
│   │   │   ├── Nature
│   │   │   │   ├── Arid
│   │   │   │   │   ├── Ashes
│   │   │   │   │   │   └── Surfaces
│   │   │   │   │   ├── Desert
│   │   │   │   │   │   └── ...
│   │   │   │   │   ├── Toxic
│   │   │   │   │   │   └── ...
│   │   │   │   │   └── Vulcanic
│   │   │   │   │       └── ...
│   │   │   │   ├── Cold
│   │   │   │   │   ├── Taiga
│   │   │   │   │   │   └── ...
│   │   │   │   │   └── Tundra
│   │   │   │   │       └── ...
│   │   │   │   ├── Forests
│   │   │   │   │   ├── Ancient
│   │   │   │   │   │   └── ...
│   │   │   │   │   ├── Tropical
│   │   │   │   │   │   └── ...
│   │   │   │   │   └── Temperate 
│   │   │   │   │       └── ...        
│   │   │   │   ├── Grasslands
│   │   │   │   │   ├── Savanna
│   │   │   │   │   │   └── ...
│   │   │   │   │   └── Plains
│   │   │   │   │       └── ...
│   │   │   │   ├── Underwater
│   │   │   │   │   ├── Ocean
│   │   │   │   │   │   └── ...
│   │   │   │   │   └── River
│   │   │   │   │       └── ...
│   │   │   │   └── Wetlands
│   │   │   │       ├── Swamp
│   │   │   │       │   └── ...
│   │   │   │       └── Coast
│   │   │   │           └── ...
│   │   │   └── Vehicles
│   │   │       ├── Airships
│   │   │       ├── Mounts
│   │   │       ├── Ships
│   │   │       └── Wagons
│   │   └── Models
│   │       ├── Architectures
│   │       │   ├── AncientRuins
│   │       │   │   ├── ModelName
│   │       │   │   │   ├── Animatioms
│   │       │   │   │   ├── Materials
│   │       │   │   │   ├── Meshes
│   │       │   │   │   ├── Particles
│   │       │   │   │   ├── SoundEffects
│   │       │   │   │   └── Textures
│   │       │   │   └── ... 
│   │       │   ├── Cities
│   │       │   │   └── ... 
│   │       │   ├── Dungeon
│   │       │   │   └── ...  
│   │       │   ├── Furnitures
│   │       │   │   └── ... 
│   │       │   └── Others
│   │       │       └── ... 
│   │       ├── Characters
│   │       │   ├── Bosses
│   │       │   │   ├── CharacterName
│   │       │   │   │   ├── Animatioms
│   │       │   │   │   ├── Materials
│   │       │   │   │   ├── Meshes
│   │       │   │   │   ├── Particles
│   │       │   │   │   ├── SoundEffects
│   │       │   │   │   └── Textures
│   │       │   │   └── ...
│   │       │   ├── Enemies
│   │       │   │   └── ...
│   │       │   ├── Fauna
│   │       │   │   └── ...
│   │       │   ├── NPCs
│   │       │   │   └── ...
│   │       │   └── Playable
│   │       │       └── ...
│   │       ├── Nature
│   │       │   ├── Arid
│   │       │   │   ├── ModelName
│   │       │   │   │   ├── Animatioms
│   │       │   │   │   ├── Materials
│   │       │   │   │   ├── Meshes
│   │       │   │   │   ├── Particles
│   │       │   │   │   ├── SoundEffects
│   │       │   │   │   └── Textures
│   │       │   │   └── ... 
│   │       │   ├── Cold
│   │       │   │   └── ... 
│   │       │   ├── Forests
│   │       │   │   └── ...        
│   │       │   ├── Grasslands
│   │       │   │   └── ... 
│   │       │   ├── Underwater
│   │       │   │   └── ... 
│   │       │   └── Wetlands
│   │       │       └── ... 
│   │       ├── PrototypeObjects
│   │       │   ├── FurnitureBlockout
│   │       │   └── SceneBlockout
│   │       ├── Shared
│   │       │   ├── Animatioms
│   │       │   ├── Materials
│   │       │   ├── Particles
│   │       │   ├── SoundEffects
│   │       │   └── Textures
│   │       └── Vehicles
│   │           ├── ModelName
│   │           │   ├── Animatioms
│   │           │   ├── Materials
│   │           │   ├── Meshes
│   │           │   ├── Particles
│   │           │   ├── SoundEffects
│   │           │   └── Textures
│   │           └── ...       
│   ├── Blueprints
│   │   ├── FeatureName
│   │   │   ├── Components
│   │   │   ├── Enumerators
│   │   │   └── Structs
│   │   ├── ...
│   │   └── Shared
│   │       ├── Components
│   │       ├── Enumerators
│   │       └── Structs
│   ├── Developers
│   │   └── User
│   ├── GameModes
│   │   ├── Gameplay
│   │   └── UserInterface
│   ├── Scenes
│   │   ├── DEBUG_Level
│   │   ├── MAP_Level
│   │   └── UI_Level
│   ├── SoundTracks
│   ├── UserInteface
│   │   ├── Fonts
│   │   ├── HUD
│   │   │   ├── WidgetName
│   │   │   │   ├── Components
│   │   │   │   ├── Enumerators
│   │   │   │   ├── Resources
│   │   │   │   │   ├── Icons
│   │   │   │   │   ├── Images
│   │   │   │   │   ├── Particles
│   │   │   │   │   └── SoundEffects
│   │   │   │   └── Structs
│   │   │   ├── ...
│   │   │   └── Shared
│   │   │       └── ...
│   │   └── UI
│   │       └── ...
│   └── VisualEffects
│       ├── LUTs
│       ├── Particles
│       │   ├── NiagaraEffectName
│       │   │   └── Components
│       │   │       ├── Materials
│       │   │       └── Textures
│       │   ├── ...
│       │   └── Shared
│       └── Shaders
│           ├── Materials
│           │   ├── MaterialCategoryName
│           │   │   ├── MaterialFunction
│           │   │   └── Textures
│           │   └── ...
│           ├── PostProcess
│           │   └── ...
│           └── Shared
│               ├── MaterialFunction
│               └── Textures
├── C++ Classes
├── [].gitignore
├── [].gitattributes
├── [] LICENSE
└── [] README
```
***
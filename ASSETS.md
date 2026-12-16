# Restoring the Unity project

Work in a separate local project. The empty directories in this release document the original layout. Do not commit imported packages, locally generated prefabs or scenes to a public repository.

## Base project and dependencies

Start with the exact [VirtualHome revision](https://github.com/xavierpuigf/virtualhome_unity/tree/8462a29eb8b3b75b49e5be6eaa84b34536c21d41) used as the base. It supplies the standard scenes, characters, animations, materials, PostProcessing, Standard Assets, KDTree, NavMeshComponents and WebSocket library.

```sh
git clone https://github.com/xavierpuigf/virtualhome_unity.git local-simulator
git -C local-simulator checkout --detach 8462a29eb8b3b75b49e5be6eaa84b34536c21d41
```

Merge the three directories listed in the [README](README.md) into local-simulator before opening it with Unity **2021.3.45f2**. Allow Package Manager to resolve the manifest. Acquire the following packages from their publishers using your own licenses. In Unity, open **Window → Package Manager → My Assets**, download and import each required package. Move folders inside the Project window to retain GUIDs. Avoid duplicate plugin copies.

| Dependency and source | Local path and use |
| --- | --- |
| [Final IK · RootMotion](https://assetstore.unity.com/packages/tools/animation/final-ik-14290) | `Assets/Plugins/RootMotion/FinalIK/` and its shared scripts. Required by character control and hand interaction. |
| [DunGen · Aegon Games](https://assetstore.unity.com/packages/tools/level-design/dungen-15682) | `Assets/DunGen/`. Required by TestDriver. The development copy has a 2.18.14 changelog. |
| [Complete Home Interior Pack · NEKOBOLT](https://assetstore.unity.com/packages/3d/props/interior/complete-home-interior-pack-31049) | Home furnishings. The development project used v4.0 under `Assets/Resources/Complete_Home_Interior_Pack/`. |
| ModernHouseInteriorProps | Legacy VirtualHome dependency referenced by [MHIP_patch.json](Assets/Editor/MHIP_patch.json). No verified current listing. Use a licensed original or replace referenced props in `Assets/Resources/ModernHouseInteriorProps/`. |
| [Business Office · AK STUDIO ART](https://assetstore.unity.com/publishers/37259) | `Assets/Resources/AK Studio Art/Business Office/` |
| [Restaurant Interior · 3D Everything](https://assetstore.unity.com/packages/3d/props/interior/restaurant-interior-114852) | `Assets/Resources/Restaurant Interior/` |
| [Art Gallery Museum VR · AK STUDIO ART](https://assetstore.unity.com/packages/3d/environments/art-gallery-museum-vr-230478) | `Assets/Resources/AK Studio Art/Art Gallery Museum VR/` |

The legacy [patch tool](Assets/Editor/Patch.cs) moves package folders and can remove input prefabs. Only run **Patch → CHIP** or **Patch → MHIP** on a disposable copy with matching source paths and materials. Check the patch JSON against the installed version first. Skip the move if the package is already under Resources.

## Restore scenes and objects

In **File → Build Settings**, check the enabled scenes against [EditorBuildSettings.asset](ProjectSettings/EditorBuildSettings.asset). Re-add missing scenes in this order if package GUIDs differ. The simulator maps requests 50–52 to indices 2–4.

| Index | Scene relative to Assets | Request |
| --- | --- | --- |
| 0 | `Story Generator/Scene/Scene_0.unity` | Startup |
| 1 | `Story Generator/Scene/Scene_1.unity` | VirtualHome environment |
| 2 | `Resources/AK Studio Art/Business Office/Scenes/Demo.unity` | 50 |
| 3 | `Resources/Restaurant Interior/Scene/Demo.unity` | 51 |
| 4 | `Resources/AK Studio Art/Art Gallery Museum VR/Scenes/Demo.unity` | 52 |

Store demos supply the environment geometry. Recreate benchmark-specific camera positions, scene annotations, interaction points and navigation meshes locally. Check for missing scripts and materials and bake navigation after changing geometry. Importing store packages alone cannot recover the authors' exact edits.

The custom `Assets/Resources/ExtraObjects/` collection mixes adapted props and custom objects. Individual model and texture origins could not be verified for every entry. Use your own licensed replacements. For example, place a ticket mesh and material in `ExtraObjects/models/Ticket/` under Resources, create a prefab with a collider at `ExtraObjects/Ticket/Ticket.prefab`, and check the `ticket` entry in [object_prefabs.json](Assets/Resources/Data/object_prefabs.json). Match its prefab name, class and properties in [PrefabClass.json](Assets/Resources/Data/PrefabClass.json) and [properties_data.json](Assets/Resources/Data/properties_data.json). Follow the same process for missing props or update the mappings to your replacement paths.

## Smoke test

Open Scene_0 and enter Play mode. Resolve compiler errors and missing references before testing. From the [Python benchmark](https://github.com/immersed-privacy/immersed-privacy) with its dependencies installed, connect to the default local port and query the graph.

```python
import sys
sys.path.insert(0, 'third_party/virtualhome')
from simulation.unity_simulator.comm_unity import UnityCommunication

comm = UnityCommunication(port="8080")
comm.reset(0)
ok, graph = comm.environment_graph()
assert ok and graph["nodes"]
print(len(graph["nodes"]), "nodes")
```

This checks the base environment only. Verify each custom scene and required object separately before generating data.


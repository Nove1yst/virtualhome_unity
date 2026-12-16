# ImmersedPrivacy Unity simulator

**Accepted at NeurIPS 2026** · [Paper](https://arxiv.org/abs/2605.05340) · [Project page](https://immersed-privacy.github.io/) · [Python generation and evaluation](https://github.com/immersed-privacy/immersed-privacy)

This repository contains the Unity source for *How Far Are VLMs from Privacy Awareness in the Physical World? An Empirical Study*. It extends VirtualHome with camera controls, object placement, character interactions and scene selection for the three ImmersedPrivacy tiers.

**This is a source overlay for Unity 2021.3.45f2.** The repository preserves the asset directory layout with empty placeholders. It omits third-party assets, proprietary plugin code, customized scenes, prefabs and executables. To evaluate pre-rendered cases, use the [benchmark](https://github.com/immersed-privacy/immersed-privacy#reproducing-the-paper) directly.

## Start here

1. Prepare a separate copy of the [VirtualHome base project](https://github.com/xavierpuigf/virtualhome_unity/tree/8462a29eb8b3b75b49e5be6eaa84b34536c21d41) and install the [required dependencies](ASSETS.md).
2. Merge the contents of this repository's `Assets`, `Packages` and `ProjectSettings` into that copy. Overwrite matching files and keep all other base files. Preserve Unity metadata. Do not replace whole directories.
3. Follow the [scene and prefab restoration guide](ASSETS.md#restore-scenes-and-objects) before launching the simulator. Customized assets must be recreated locally for equivalent renders.

## Source map

| File | Role |
| --- | --- |
| [TestDriver.cs](Assets/Story%20Generator/Scripts/TestDriver.cs) | Handles simulator requests, including scene selection and camera queries |
| [CameraControl.cs](Assets/Story%20Generator/Scripts/CameraControl.cs) | Controls viewpoints |
| [ScriptExecution.cs](Assets/Story%20Generator/Scripts/ScriptExecution.cs) | Executes actions and handles sitting orientation |
| [GraphExpander.cs](Assets/Story%20Generator/Scripts/GraphExpander.cs) | Places objects from graph descriptions |
| [Object registry](Assets/Resources/Data/object_prefabs.json) | Maps object classes to expected prefab paths |

## Attribution and license

Based on [VirtualHome](https://github.com/xavierpuigf/virtualhome_unity) by Marko Boben, Xavier Puig, Kevin Ra, Andrew Liao, Jordan Ren and Kabir Swain. The [MIT license](LICENSE) applies to the released source. Obtain third-party packages separately under their own terms. Please cite [ImmersedPrivacy](https://github.com/immersed-privacy/immersed-privacy#cite) and [VirtualHome](https://github.com/xavierpuigf/virtualhome_unity#cite) when using this work.

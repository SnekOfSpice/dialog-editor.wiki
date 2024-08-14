- If it is not set, ``stages/scene_root.tscn`` should be your main scene.
- Add all the autoload **scenes** (``.tscn`` files) to your autoloads.
- All ``Character`` nodes need to connected to ``GameStage.remove_blocker()`` **manually**.
- ``GameStage.blockers`` needs to be adjusted to be 1 + the number of characters
- Set up the InputMap

![grafik](https://github.com/user-attachments/assets/91ee9d44-908e-4954-a4b0-5f658686c8c1)
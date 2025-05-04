# Changing & Testing different options

**Options come from Options and get applied on game startup**

The template comes with its own set of autoloaded systems. Editing the default values of LineReader in GameStage, e.g. ``text_speed`` won't do anything. Instead, use ``Options.tscn`` to set the default behavior.

![grafik](https://github.com/user-attachments/assets/2fee65e2-bba4-4e13-8fc2-505fe7579bef)

Once the template has been booted up once, the user preferences will be saved in [``user://preferences.cfg``](https://docs.godotengine.org/en/stable/tutorials/io/data_paths.html#accessing-persistent-user-data-user). When you launch the game (exported or via F5 in editor), those will get applied. So if you want to test your game with various text speeds, use the options menu in the actual game, and not the nodes in the scenes. (Or delete the preferences.cfg file)

# Adding your own characters
- Add Character to ``game_stage.tscn``
    - **Make sure to adapt ``character_name``**

![grafik](https://github.com/user-attachments/assets/768dc0f2-5c6a-4908-95b1-a02caa6e69ce)

Add respective dropdowns & set the emotions you want to start out with. Adding "neutral" and "invisible" is a good idea. ("invisible" is a reserved emotion that does what you think it does.)

![grafik](https://github.com/user-attachments/assets/c72141f2-4392-4eeb-bf28-60b1865d48af)

Add them to the argument list

![grafik](https://github.com/user-attachments/assets/ae2321a0-91f8-4c3c-965d-39d86e8588ce)

Have assets for all your required emotions

![grafik](https://github.com/user-attachments/assets/2fc25e77-b8f7-475a-b50a-b211970d5149)

Using the ``{}``-syntax here (``[]>character{character-emotion|neutral}:``) will call ``set_emotion()`` in ``character.gd``.

# reserved names
out of convention in my own gamedev processes, a few words are reserved within the vn template:
- for any instruction that references backgrounds or bgm, "none" and "null" will keep whatever value is currently set there
- "invisible" as emotion for characters will make them invisible instead of loading a sprite

# Upgrade to a new version
1. disable addon 

    ![grafik](https://github.com/user-attachments/assets/b05bdf2a-9342-4dda-b3cd-ed55708ea14d)
1. delete addon files (``addons/diisis``)
    > Watch out you don't delete your script.
1. [reinstall](https://github.com/SnekOfSpice/dialog-editor/wiki/Get-the-plugin)
    - don't forget to enable the plugin again, and reload the editor afterwards

# If you used the visual novel template:
1. Remove all template-specific autoloads (Project Settings -> Globals)
![grafik](https://github.com/user-attachments/assets/76c65067-557b-401b-b538-0d1b5764953a)

2. By downloading the plugin again, you'll have downloaded duplicates of all scenes in the VN template. This will conflict with their ``class_name``s. **Delete the new files in the template in the plugin folder (all contents of ``addons/diisis/templates/visual_novel``).**

3. Run through the [automated setup](https://github.com/SnekOfSpice/dialog-editor/wiki/Setting-up-the-visual-novel-template#automated-setup) again.
    Don't forget to reload the project again.
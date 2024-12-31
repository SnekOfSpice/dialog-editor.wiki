# Files
Move the template files into a separate folder called ``game`` (you have to create this one)

![diisis move files](https://github.com/user-attachments/assets/facaafe3-a937-49dd-b5c6-eefca871f371)

The contents of this folder already contain a minimum project so you can see how a DIISIS file controls the flow of dialogue. This script is located at ``res://game/diisis_integration/demo_script.json``.

# Automated Setup
In the top right corner, you will find a dropdown menu. 

![grafik](https://github.com/user-attachments/assets/4357f4c9-1fc0-4f95-92bd-70418177196a) 
![grafik](https://github.com/user-attachments/assets/a3351c8f-4656-4b66-b7c9-167e44498e0a)

Confirm the dialogue, and **reload the editor.**

# GameStage.tscn
``GameStage.tscn`` requires a bit of manual work if you adapt the template by adding more characters.
- All ``_ready()`` signals from ``Character`` nodes need to connected to ``GameStage.remove_blocker()`` **manually** and in the scene
- ``GameStage.blockers`` needs to be adjusted to be 1 + the number of characters
![grafik](https://github.com/user-attachments/assets/3b30bd68-1295-45c4-a9aa-f2d851422a31)


![grafik](https://github.com/user-attachments/assets/b10b49e9-0033-4f51-88bf-b49831806149)

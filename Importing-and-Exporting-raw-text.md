# Page Exporting Importing

## Ingestion
under file

![grafik](https://github.com/user-attachments/assets/e3e05732-5a07-4db6-8416-f6a24a0c9851)

## syntax
- ``END ACTORS`` to end the actor declaration. 
- ``PAGE`` to separate pages
- ``LINE`` to declare a line
    - Append i/c/f to mark a line as instruction / choice / folder. Appending ``t`` for text lines is optional but possible
## example
```
a: amber
n: narrator
END ACTORS

LINE
a: this first line will be ingested
n: uwu
n: uwuwuwu

LINE
n: This is a second line
h: wow im not defined
a: uuuuuuuuu

LINE i
>function()
<reverse_function()

LINE c
>a choice
>b choice

PAGE

LINE
n: a second page
n: waow

```
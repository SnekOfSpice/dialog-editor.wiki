# Page Exporting Importing

## Ingestion
under file

![grafik](https://github.com/user-attachments/assets/e3e05732-5a07-4db6-8416-f6a24a0c9851)

## syntax
- ``END ACTORS`` to end the actor declaration. 
- ``PAGE`` to separate pages
- ``CONTENT`` to declare a line
## example
```
a: amber
n: narrator
END ACTORS

CONTENT
a: this first line will be ingested
n: uwu
n: uwuwuwu

CONTENT
n: This is a second line
h: wow im not defined
a: uuuuuuuuu

PAGE

CONTENT
n: a second page
n: waow

```
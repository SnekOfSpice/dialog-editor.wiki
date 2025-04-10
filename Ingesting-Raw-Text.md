DIISIS allows you to parse raw text into dialog syntax, either from a file, or your clipboard. To allow this, the text needs to follow certain formatting guidelines. Currently, only text ingestion is supported. (So instructions, choices, and folders need to be created manually)


![ingest](https://github.com/user-attachments/assets/04285161-0126-4de9-b75b-e3b185f90dd0)


# Actor declarations
They are separated with a space `` ``.

The CONTENT section expects actors to be declared with a colon separating them.

Syntax is added as needed so these are all valid actor declarations:

``n narrator``

``n: narrator``

``n []>narrator``

``n: []>narrator:``

etc...


# Lines
## Ingestion
under text actions

![grafik](https://github.com/user-attachments/assets/4750fbcf-3bfe-4915-a451-f9719be00038)

## syntax
- ``CONTENT`` to begin the content
## example
```
a: amber
n: narrator

CONTENT
a: this line will be ingested and inserted into the text box!
n: uwu
n: uwuwuwu

```

# Pages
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
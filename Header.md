# Default header

Open up the default header view under Setup -> Header. It'll be empty when you start a new project.

![grafik](https://github.com/user-attachments/assets/590e0488-c696-49bf-9d91-fa71b1ad7d13)

## Anatomy

The header is a bit of information that gets sent with every Line as it gets read. You can handle this however you like.

In the Header Defaults window, you decide the schema of that data and the default content.

Every entry has a property name, a default value, and a data type. The first default value that gets added is called "property0" and is of type string and contains the value "value 1".

The property name will be a key by which you can access whatever data is stored in the value field of the header per line.

![grafik](https://github.com/user-attachments/assets/62cca5f1-931e-420e-9be9-2d651fd6f49f)

Once the header schema is not empty, all lines will get access to the "header" tab. Through this, you can edit the header contents of each individual line. Notice how you can only edit the value here.

![grafik](https://github.com/user-attachments/assets/d9c15620-99b9-4d9a-b93c-7a003be9b677)



## Data types

Currently, headers support 3 data types.

![grafik](https://github.com/user-attachments/assets/25403fba-0bbc-4e65-9d24-569412de4066)


### String

A string of characters.

### Drop Down

You create a container for [dropdowns](https://github.com/SnekOfSpice/dialog-editor/wiki/Dropdowns) to live in. Then you get to select which dropdown is used for the data and which of its options you send in the header.

### Boolean

Boolean. Basic stuff.

# Transforming headers

lmao
This is how you should structure your input notes folder. By default, `.note` and `.md` files are converted into HTML files, while all other files are copied directly into the output folder 

(Note: some relative paths may change. It's recommended you keep assets like images and iframe pages in a seperate folder at the top level of your input, so you can access from the root directory. See the important note below)

### Notes
Each note should be in a folder like this: `./category/subcategory/file_name.note`, which will allow the compiler to automatically sort and determine categories. The file name of the note will be the file name of the html file, so name it carefully. 

File names are allowed to contain spaces and other characters, although they will be removed. Duplicate file names by default are renamed.

Example layout:
```
input
- physics
   - kinematics
      - intro_to_kinematics.note
      - motion_in_1d.note
      - motion_in_2d.note
      ...
    - forces and newtons laws
      - intro_to_forces.note
      ...
- biology
   - cells
      - cell cycle.note
```

### Other files
Other files are also copied into the web folder, with the same relative path. For example, if I had a file located at `input/images/img.png`, it would be copied to `output/images/img.png`. 

### Output folder format
The output folder differs slightly from the input folder format. The general structure is as follows: (Using example above)

```
output
- a
  - physics
    - kinematics
        - intro_to_kinematics.html
        - motion_in_1d.html
        - motion_in_2d.html
        ...
    - forces_and_newtons_laws
      - intro_to_forces.html
      ...
  - biology
    - cells
      - cell_cycle.html
- css
    ... misc css files
- js
    ... misc js files
- img
    ... misc img files
... misc website files
```

### Important Note
Because the file structure in the output is a bit different, you may find some relative paths not working as you expect. For example, let's say I had an image in `input/biology/cells/` and in `input/biology/cells/cell_cycle.note` I reference it using a relative path `./image.png`. 

When the notes are compiled, `image.png` will end up in `output/biology/cells/image.png`, BUT `cell_cycle.html` will end up in `output/a/biology/cells/cell_cycle.html`, thus the image reference will be invalid. Thus, it's **RECOMMENDED** that you place images and other assets in the ROOT directory of the input folder.

For example, instead we will now place `image.png` in `input/img/biology/image.png` (Good idea to keep folders organized), and in `cell_cycle.note` we reference it with the path `/img/biology/image.png`. 

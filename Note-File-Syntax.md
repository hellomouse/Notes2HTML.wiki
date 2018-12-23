
Below are the things that you will need in your note sheet.

#### Data
Somewhere in your notes (Usually at the top) you need the following lines. The newlines matter; each of the following lines must be on its own line.

```
TITLE Title of your note sheet (Ie Chapter 3: Rotational Kinematics)
NUMBER 1 (Rank of the note, floats and negatives are allowed)
```
For number, if you have many notes in the same folder, you might want to have some order to them, ie the notes for "Introduction to Kinematics" before "Advanced Kinematics". The lower the `NUMBER` property the more front the note gets sorted.

By default, category (ie 'physics') and subcategory (ie 'rotational motion') are determined from the file path, where `/input_directory/category/subcategory/file_name.note` is the format for your file name. You can override this with the following lines in your note file:

```
CATEGORY (Category, ie "physics" or "biology")
SUB (Sub category, ie "kinematics" or "cell structure")
```


#### Markdown Support
Most of the syntax is markdown, so anything from headings to images to links to tables that's supported by markdown should also be supported.

#### Syntax
The rest you can just fill in your notes with.

#### Colored Text blocks
You can create blocks of colored text as follows:
```
[COLOR RED (Give name of HTML color or hex code, ie #FFFFFF)]
...put whatever you want here...
[/COLOR]
```

There are also some special color blocks
```
[DEF]
This will be a blue box for definitions
[/DEF]

[FACT]
This will be a gold block for cool facts
[/FACT]
```

#### Examples
You can create questions with a toggleable "Show answer" as follows
```
Your question goes here
[A]
Your answer goes here
[/A]
```

#### Math
There are 2 ways to render math. The first way (Preferred) is with LaTeX, which is surrounded by $$ 
```
$$\displaystyle{x}=\frac{{-{b}\pm\sqrt{{{b}^{2}-{4}{a}{c}}}}}{{{2}{a}}}$$
```
The second way is ASCIIMath, which is surrounded by %%
```
%%x = (-b+-sqrt(b^2-4ac))/(2a)%%
```
Both (in theory) should render the same thing, although you'll have more control over your math with LaTeX. Also, LaTex is rendered with KaTeX, which should be faster than rendering for ASCIIMath

#### Interactive Examples
You can load interactive examples as follows
```
[INTERACTIVE /path/to/interactive/example.html width height]
[INERACTIVE /examples/demo.html 300 200]
```
This will load the example file as an iframe

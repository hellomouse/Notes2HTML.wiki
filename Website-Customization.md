This is how to customize your website.

### CSS, JS and other includes
See the `/web` directory. Everything within it is copied to the output folder. Customize the css, js, or other files in there and it will be updated when you compile.

### Config customization
In `/src/config.js` you can customize several options:

```
definitionColor: '#d9e6fc'   Color for a definition block
factColor: '#fff7e0'         Color for a fact block
cssPath: '/css'              Folder for css (Modify the /web folder if changed)
jsPath: '/js'                Folder for js (Modify the /web folder if changed)
footerText: 'Your footnote text goes here'
subjectColors: {
    bio: 'green',
    biology: 'green',
    physics: '#4c90ff',
    chemistry: '#ffc04c',
    math: '#b198b7',
    algebra: '#ff7e4c',
    precalc: '#ff4c75',
    geometry: '#c6bda9',
    calc: '#d4d9db',
    calculus: '#d4d9db'
}
fileExt: ['note', 'md']     File extensions to "convert", all others copied
```

Subject colors are included in the header, if they're not present then color is generated via a color hash.

### Customize Output HTML structure
`/src/mdToHTML.js` - Output for a page of single notes
`/src/categoryPage.js` - Output for a specific category
`/src/allCategoryPage.js` - Output for home page listing all notes

Modify the HTML_TEMPLATE variable in any of them to change output.

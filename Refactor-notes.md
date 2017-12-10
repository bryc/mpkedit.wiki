These are notes for the big refactor. In general, I'm going to be reviewing every line of code, checking for any errors, or ways to optimize and improve the code's structure and readability. I need to add comments badly, so I will be commenting the code heavily.

## Pixicon

Pixicon is still technically not finished and the updated version differs from whatever version I committed last. It's also minified. I need to finalize pixicon, optimize it, and implement the final version to MPKEdit.

## Modals

The modals (popup windows) need to be cleaned up visually, and there are additional features planned for these. I had already wanted to refactor MPKEdit before implementing modals, so I may have been careless when adding the code - will need attention. Making it look pretty and adding features should be done later, when its implemented properly. 

## Chrome App

I haven't tested the Chrome App since many updates. I should test and make sure everything's working and visually acceptable. The Chrome App code will eventually need to be ported over to NW.js or something. 

## Make sure MPKEdit doesn't crash when missing non-essential modules.

Such as fsys.js, codedb.js, FileSaver.min.js...

## ES6 Modules

ES6 now has `import` and `export`... I should look into its suitability for updating my current module pattern. Perhaps consider other patterns as well. CommonJS is a big name for this. 
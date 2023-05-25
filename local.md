# Local Dev Environment

## Code Editor
As my code editor, I use Visual Studio Code. I have never used another code editor before. I got to know visual studio code on the CMD course and have never abandoned it. I think it's a well-arranged editor with many options to organize my screen. Because I don't have much experience with code, I probably haven't used all the possibilities of this program yet, but they will come up step by step. Like now that I've become acquainted with different settings, extensions, linters and formatters that make life just that little bit easier.

## Themes and fonts
The theme I have chosen is a colorfull girly theme. Coding is a little bit of a mans world, but females love little colorfull happy things, so it was essential for me to find a theme that suits those aspects. For my font, I have chosen an more rounded font, which makes the coding a little bit easier to read for me, especially with longer pieces. In addition, it also fits in with the aesthetic of the theme, which of course should not be the main reason, but which makes my designer heart happy.

![set-up](https://github.com/Juul03/blok-tech/assets/118166691/34f330ac-b4c5-4150-8c5b-51b30911f673)

While using this theme for a little while, I discovered that the colors of the theme are not really helpfull for coding. The points and quotes are colored light grey and are hardly seen at the dark background. Besides that, when const's are declared and used after, the color of the const is white, which does not really indicate that it has declared properly or that is has matched a const. In the future, I will need to find another color theme that has better color using and contrast.

## Extensions
To fit this girly happy aesthetic, vs-code pets couldn't be missing. I have got  a rubber duck named "Ducky" and a also a nameless cat. They help me through the tough times when coding gets stressful and they help to relax as well.

More usefull extensions for my coding that I use are "Prettier", "GitLens", "CSS Peek" and "Colorize".

Prettier is a formatter to get a consistent coding style. For me personally, I dont feel like I really need a code formatter, because I am really precise and love my clean, consistent coding style. Nevertheless, I know it can be useful when working as a team to ensure a consistent coding style across the document. Beforehand, I have used "Beautify". This formatter is no longer in use, or are issues with. That is why I chose another formatter to install on this project.

Also when I used prettier to format my document, it did not make it that much prettier. For example, the tabs at the beginning of the coding lines were made much smaller then they were. When writing new code lines, they did not align with the already formatted code and that was really confusing to me. I know there is probably a way to fully customize prettier in a way that aligns with my preferred coding style, but why spending so much time in figuring that out when I already own that style and working individually anyways?

Gitlens is a very usefull tool to quickly see who and when codes has been changed. Especially in a group project, this will be perfect to see who changed what when problems occure. Besides that, for working on my own, it is usefull to see which codelines are pushed in which commit to restore errors later on.

CSS peek is not necessarily usefull for our course, because we are not allowed to use a lot of classes or id's when not needed, but when I do, I can use CSS peek in my html document to quickly see which CSS styling elements are used for this element.

Colorize makes my life in the stylesheets a little bit easier. This extensions colors the background of a RGB/HEX-code (and any other coloring format) into that specific color. This makes it easier to see if I used the right color-code and which color I defined in my variable.

<img src="https://github.com/Juul03/blok-tech/assets/118166691/c88cec30-5fc2-4c44-918d-21b0515828a3" width="25%">


## Sass
During this project, I learned about using Sass. I knew it existed, because one of my classmates showed me that he was using it and I thought it looked cool but never took the step to try it. When the name Sass came up during this project, it reminded me that this amazing thing existed and that I had to try it out.

I think the advantages of Scss files are that they are clearer, because selectors that follow each other are nested. This makes it easy to find a child-element by looking for the parent element. Another advantage is that nesting saves the length of selectors and also offers the option of not typing the same selector ten times if you just need to have the element nested a little deeper.

To compile the Scss files to css, I added a rule in my "package.json" file. I added the ``` --watch ``` command so that I do not have to run the compile script manually after each edit. Besides that, I choose to add ``` --no-source-map ``` command, because the source map is not really necessary and only takes up space. Source maps help to locate bugs or other problems from the css file to the original Scss file. With a bit of logic I can also quickly see from the css file what goes wrong in the scss file.

``` json
"scripts": {
    "test": "We are alive, breath air",
    "compile": "sass --watch --no-source-map static/css/styles.scss static/css/styles.css"
  }
```

Normally, Scss files can use variables to make it easier to use one color at mulitple places, or fonts, margins, etc. When these variables are compiled to css, the variables dissappear and on all places it is used, it gets replaced by it is value. This is a disadvantage, because the color can no longer be adjusted in 1 place and when inspecting the page, it is not possible to look in the root to see which colors are used. Programs that adjust colors for certain types of blindness also have disadvantages because they can change the colors from the root at once. Therefore I choose to keep my colors and other adjusted stuff in my root in the Sccs file.

```css 
:root {
    --base-color:#F9F1E7;
    --brand-color:#54AE78;
    --secundary-color:#6874E8;
    --secundary-color-transparent:#6874E815;
    --tertiary-color:#fff;

    --standard-radius:15px;
    --standard-radius-input:5px;
    --standard-margin-sections:30px;

}
```

## Gitignore
To keep my github repository clean, I added some files to my ".gitignore" file. Those are the following:
```
# My adds
/node_modules
/eslintrc.json
.env
```
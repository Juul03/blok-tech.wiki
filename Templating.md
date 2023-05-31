# Templating
Templating engines make the world of coding easier. There is no need to code every single page, developers can just reuse a template over and over again and generate different content outputs requested from the database.

## Research
To find out which template engines there are and which one is the most functional, two are compared: Pug and ejs

### Pug
``` doctype html
html(lang="en")
  head
    title= pageTitle
    script(type='text/javascript').
      if (foo) bar(1 + 5);
  body
    h1 Pug - node template engine
    #container.col
      if youAreUsingPug
        p You are amazing
      else
        p Get on it!
      p.
        Pug is a terse and simple templating language with a
        strong focus on performance and powerful features.
```

At first, I thought it looked very recognizable. Just html tags are used and because I have little experience with back-end coding, this seemed like a good option to start with. Still, I took a closer look at ejs.

### ejs
```
<%- include('header') -%>
<h1>
  Title
</h1>
<p>
  My page
</p>
<%- include('footer') -%>
```
ejs looked a little overwhelming to me at first. Then, when I got a closer look, I found it much clearer than Pug. With pug, no distinction is made with a character between the html tags and the typed content, which will be very confusion and not scannable when coding a longer or complexer file. With ejs, there is much more distinction because of the "<%>" tags used for templating. This is the reason why I choose ejs as my templating engine.

## ejs in use
I have use ejs for multiple purposes. Those are the following:
* Creating **views** to make dynamic pages
* **Including** header and footer on every page
* Using different stylesheets **if** a pagetitle is active
* **Insert** data from the database to create dynamic pages
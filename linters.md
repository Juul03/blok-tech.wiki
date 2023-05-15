# Linters

## eslint
For my linter, I have chosen "eslint". I saw on their site that it was really easy to add custom rules. I have taken a look at styleLint as well, but I didn't really understand how I could customize the rules. I have seen that there is a lot to customize, but how exactly this worked was not immediately clear to me. I had this with eslint. That's why I immediately choose this linter.

eslint is installed as through NPM run script, which made it possible for me to add rules. I have added te following rules:

``` javascript
"rules": {
    "no-duplicate-imports": ["warn", "always"], 
    "no-use-before-define": ["error", "always"],
    "arrow-body-style": ["error", "always"],
    "camelcase": ["warn", "always"],
    "curly":["warn", "all"],
    "func-name-matching": ["warn", "allways"],
    "no-empty-function": ["warn", "always"],
    "no-var":["warn", "allways"],
    "prefer-const": ["warn", "all"],
    "vars-on-top": ["warn", "all"],
    "array-bracket-spacing": ["warn", "all"],
    "arrow-spacing": ["warn", "all"],
    "comma-spacing": ["warn", "all"],
    "max-len": ["warn", "all"],
    "no-multi-spaces": ["warn", "all"],
    "no-trailing-spaces": ["warn", "all"],
    "quotes":["error", "single"]
}

```

Write about how you implemented linters and how you researched them.

* What linters did you research and why did you chose a specific linter to install into your project?
* What formatters did you research and why did you chose a specific linter to install into your project?
* How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?
* How did you configure the linters and what rules are you using?

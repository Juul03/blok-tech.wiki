# Linters

## eslint
For my linter, I have chosen "eslint". I saw on their site that it was really easy to add custom rules. I have taken a look at styleLint as well, but I didn't really understand how I could customize the rules. I have seen that there is a lot to customize, but how exactly this worked was not immediately clear to me. I had this with eslint. That's why I immediately choose this linter.

eslint is installed as through NPM run script, which made it possible for me to add rules. I have added te following rules:

``` json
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

To be honest, I just used it once or twice in the beginning of the project and did not really use it much later on. But again, with a group project, this would really come in hand.

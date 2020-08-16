To use browse with the Web API, simply pass the `--web` argument to `browse`

```bash
# for an interactive repl
browse --web    

# to run a browse script    
browse --web ./script.browse
```

## Rules

The following Rules are available inside the web scope

#### `visit <string: url>`

Visit the given `url`. This opens a new headless browser when evaluated the very first time.

If any handlers have been setup (using `page`), then that RuleSet is evaluated before `visit` completes

> Note: When used inside a script (not the `repl`), you must have a handler defined to do anything useful
> with the browser window. If no handlers match, visit will throw an error.
> However, when used inside the repl, we setup a special page that's available throughout the repl context
> and visit calls this lets you easily prototype actions using the repl before porting it over to a script

> Additionally, when run inside a repl, the browser doesn't use headless mode to make it easier to prototype

#### `page <string: pattern> <RuleSet: body> [...Ruleset: body]`



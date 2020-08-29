> This was generated using BrowseDoc which is still very much a work in progress

# Table of Contents

- [Scope: std](#std)
  - [Rule: help](#help)
  - [Rule: scope](#scope)
  - [Rule: id](#id)
  - [Rule: get](#get)
  - [Rule: arr_get](#arr_get)
  - [Rule: dict_get](#dict_get)
  - [Rule: set](#set)
  - [Rule: arr_set](#arr_set)
  - [Rule: dict_set](#dict_set)
  - [Rule: unset](#unset)
  - [Rule: dict_unset](#dict_unset)
  - [Rule: update](#update)
  - [Rule: push](#push)
  - [Rule: pop](#pop)
  - [Rule: rule](#rule)
  - [Rule: sleep](#sleep)
  - [Rule: print](#print)
  - [Rule: if](#if)
  - [Rule: for](#for)
  - [Rule: eval](#eval)
  - [Rule: arr](#arr)
  - [Rule: dict](#dict)
  - [Rule: import](#import)
  - [Rule: string](#string)
  - [Rule: len](#len)
- [Scope: Browser](#Browser)
  - [Rule: Page](#Page)
  - [Rule: Visit](#Visit)
- [Scope: page](#page)
  - [Config: output](#output)
  - [Config: writeStream](#writeStream)
## std
The root scope that contains all the basic/standard rules and variables
### Rules
- ### help:
  - Run `help` in a repl, or add it to your code during debugging, to learn about all the rules you can use in a scope
- ### scope:
  - Internal: this dumps the current JS scope to stdout for debugging
- ### id:
  - Returns whatever value is passed in. This is the _identity_ rule
  - #### Parameters:
    - **value** ( *T* )  Any value
  - #### Returns
      - ( *T* ) The value passed in
- ### get:
  - Resolves to the value of the variable `key`
  - #### Parameters:
    - **key** ( *string* )  An identifer
  - #### Returns
      - ( *any* ) The value of
  - #### Additional Notes
      > The shorthand for this rule is `$<key>`. So, `$someVar` is the same as `(get someVar)`. The shorthand syntax is the preferred way to read a value.
- ### arr_get:
  - Get the element at `index` in the `array`
  - #### Parameters:
    - **index** ( *number* )  A valid 0-indexed position in the `array` 
    - **array** ( *arr<T>* )  The array to lookup
  - #### Returns
      - ( *T* ) The element at
- ### dict_get:
  - Get the value of `key` in the `dict` dictionary
  - #### Parameters:
    - **key** ( *K* )  A valid key in the dictionary 
  - #### Returns
      - ( *V* ) The value of
- ### set:
  - sets to the value of the variable `key` to `value`
  - #### Parameters:
    - **key** ( *string* )  An identifer (a.k.a variable name) 
    - **value** ( *T* )  The value to set the variable to
  - #### Returns
      - ( *T* ) value
  - #### Additional Notes
      > 'set' always creates/updates the variable in the immediate/local scope. If a variable with the same name exists in a higher scope, it will be 'shadowed', not updated. To update a variable instead of creating a new one, use the {@link update
- ### arr_set:
  - Set the element at `index` in the `array` to `value`
  - #### Parameters:
    - **index** ( *number* )  A valid 0-indexed position in the `array` 
    - **value** ( *T* )  The value to set in the array 
    - **array** ( *arr<T>* )  The array to write to
  - #### Returns
      - ( *T* ) The value
  - #### Additional Notes
      > To increase the size of the array, see {@link push
- ### dict_set:
  - Set the value of `key` in the `dict` dictionary
  - #### Parameters:
    - **key** ( *K* )  The key in the dictionary to set 
    - **value** ( *V* )  The value to set `key` to in the dictionary 
  - #### Returns
      - ( *V* ) The value
- ### unset:
  - Unset the variable 'key'
  - #### Parameters:
    - **key** ( *string* )  An identifer
  - #### Returns
      - ( *any* ) The value stored in the variable key
- ### dict_unset:
  - Delete the key-value record matching `key` from the dictionary `dict`
  - #### Parameters:
    - **key** ( *K* )  A valid key in dict 
  - #### Returns
      - ( *V* ) The value from the deleted pair
- ### update:
  - Updates the variable 'key' to the value 'value'
  - #### Parameters:
    - **key** ( *string* )  An identifer (a.k.a variable name) 
    - **value** ( *V* )  The value to set the variable to
  - #### Returns
      - ( *V* ) value
  - #### Additional Notes
      > 'update' updates the value for the variable `key` in the closest ancestor scope. If a variable with the name `key` already exists in the current scope, then `update` throws an error. You should use {@link set
- ### push:
  - Push an element to the back of an array
  - #### Parameters:
    - **value** ( *T* )  The value to push 
    - **dest** ( *arr<T>* )  The array to push to
  - #### Returns
      - ( *number* ) The number of elements in the array after pushing to it
- ### pop:
  - Remove the element at the back of the array and return it
  - #### Parameters:
    - **dest** ( *arr<T>* )  The array to remove an element from
  - #### Returns
      - ( *T* ) The value of the element removed
- ### rule:
  - Define a new rule 'name'. The 'body' has access to two additional rules, {@link bind
  - #### Parameters:
    - **name** ( *string* )  An identifer to name the rule 
    - **body** ( *RuleSet* )  The behavior that should be executed when rule is called with arguments
  - #### Returns
      - ( *Rule* ) TODO
- ### sleep:
  - Sleep for 'ms' milliseconds
  - #### Parameters:
    - **ms** ( *number* )  The number of milliseconds to sleep for
  - #### Returns
      - ( *number* ) ms
  - #### Additional Notes
      > This is a blocking rule
- ### print:
  - Print values to stdout
  - #### Parameters:

  - #### Returns
      - ( *any* ) The value of the last argument passed to print
  - #### example
      ```
      # Hello World print Hello World # Since 'print' evaluates to the last argument passed in, it makes # it easy to compose `print` when debuggin complicated expressions rule fact { bind x if $x <= 1 then { return $x```
- ### if:
  - If 'condition' is truthy, evaluate the 'then' RuleSet, else evaluate the 'else' rule set
  - #### Parameters:
    - **condition** ( *any* )  The condition to test 
    - **thenRuleSet** ( *RuleSet* )  The ruleset that will be executed if condition evaluates to true ?
    - **elseRuleSet** ( *RuleSet* )  The ruleset that will be executed if condition evaluates to false
  - #### Returns
      - ( *any* ) The result of the RuleSet that was evaluated code
  - #### Additional Notes
      > If `else` and `elseRuleSet` are not provided, then nothing is evaluated if the `condition` is falsy. The entire `if` rule will evaluate to `nil` in this case
- ### for:
  - Execute the `body` while the `test` expressions in the `interator` do not fail
  - #### Parameters:
    - **iterator** ( *RuleSet* )  The iteration criteria 
    - **body** ( *RuleSet* )  The body of the loop
  - #### Returns
      - ( *nil* ) nil
  - #### example
      ```
      for { set i 2; test $i < 5; set i $i + 1```
  - #### Additional Notes
      > The contents of the iterator is split into multiple parts: The very first rule is evaluated once, at the beginning, to setup the loop. Usually used to set a iteration variable The remaining rules, except the last rule, are evaulated at the start of each rule. A `test` rule is available here that causes the loop to end if the first argument passed to `test` is falsy The last rule is run at the end of each loop, i.e. affter the `body` is evaluated, but before the `test` rules (previous point) are evaluated again. Usually use to increment the iteration variable defined in point 1
- ### eval:
  - Evaluate a RuleSet. Optionally, inject variables and additional rules into the evaluation context/scope
  - #### Parameters:
    - **ruleset** ( *RuleSet* )  The RuleSet to evaluate ?
    - **inject** ( *RuleSet* )  A RuleSet that is evaluated in the scope before the ruleset is evaluated
  - #### Returns
      - ( *any* ) The result of evaluating the ruleset
  - #### example
      ```
      # See https://github.com/windsorio/browse/blob/master/examples/advanced/custom_rules.browse```
  - #### Additional Notes
      > inject is used to add additional variables and rules that can be used by the Ruleset This is the "explicit" form of scope injection that's used to make a pleasant experience for someone using a given library. See `examples/advanced/custom_rules.browse` in the browse repo to see some good examples for this
- ### arr:
  - Create an Array from a RuleSet
  - #### Parameters:
    - **ruleset** ( *RuleSet* )  The RuleSet used to instantiate the array
  - #### Returns
      - ( *any* ) arr
  - #### example
      ```
      set a1 (arr { _ 1; _ 2; _ 3```
  - #### Additional Notes
      > `arr` creates a new array, and then evaluates the RuleSet A rule called `el` is available inside this RuleSet. It takes one argument Each `el` call adds that element to the array before returning the final array. `e` and `_` are aliases for `el`
- ### dict:
  - Create a Dictionary from a RuleSet
  - #### Parameters:
    - **ruleset** ( *RuleSet* )  The RuleSet used to instantiate the dictionary
  - #### Returns
      - ( *any* ) dict
  - #### example
      ```
      set o1 (dict { _ k1 v1; _ k2 v2```
  - #### Additional Notes
      > `dict` creates a new dictionary, and then evaluates the RuleSet A rule called `record` is available inside this RuleSet. It takes two arguments, a `key` and `value`. Each `record` call adds a new record to the dictionary mapping the `key` to the `value`. The final dictionary is `returned`. `r` and `_` are aliases for `record`
- ### import:
  - Import a module. Read the [Browse Modules](#) guide for more info (TODO)
- ### string:
  - Serialize any value as a string
  - #### Parameters:
    - **value** ( *any* )  Any value
- ### len:
  - Get the length of the string or number of elements in an array
  - #### Parameters:

## Browser
A scope containing all the web-scraping rules and variables
### Rules
- ### Page:
  - Instantiates a page definition which matches on the url-pattern passed in as the first argument, and which executes the rule set passed in as the second argument on every matching page
- ### Visit:
  - Open a new tab/page with the given url and checks for matches on that URL. If there are matches the corresponding ruleSets will be run. If there is no match The new tab/page is opened in the browser scope and no actions will be taken
## page
A scope accessible within a `page` RuleSet
### Config
- #### output
( *string* ) The file to output to
- #### writeStream
( *WriteStream* ) A stream whose output is the file named by output

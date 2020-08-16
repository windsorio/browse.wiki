Let's jump right into some examples, and then begin to dissect them. This roughly follows the "learnxinyminutes" style:

> Note: Since github markdown doesn't have support for browse just yet, we're using the bash syntax highlighter below 
> which works pretty well for the comments but does cause a bunch of other issues, so don't get confused by the coloring below

```bash
# There's only one type of comment, and that's single line comments that start with '#'
# you can just add multiple of these
# if you want
# multiline comments

# Browse doesn't have statements. Instead, it has what we call a "Rule". They work very
# much like statements, except that
#  1. There's only one type of rule, and it's very similar to a function call
#  2. However, while a function call causes the program to pass control to the function body,
#     in browse, the context in which the rule is evaluated actually controls what the rule does
#     
#     A simple way to think about this is, whenever a rule is evaluated, it sends an "intent" 
#     consisting of the rule name and arguments to the "runtime" (i.e. the context in which the 
#     function is evaluated which can then do whatever it likes with that information
# We'll come back to this later, but for now, just think of them as function calls

# Rules are separated by newlines (or ;)
# To split a rule into multiple lines, you can end a line with \\
# You'll see that used later in this document. For now:

# A very simple built-in rule is called print, and it just prints its arguments to stdout

print hello world  # prints "hello world" to the console

# You may be wondering why "hello world" isn't wrapped in quotes
# That's because browse supports implicit strings, just like bash.
# The very first word in a rule is always the rule name
# and all arguments after that are expressions. So, in the example
# above, "hello" and "world" are two strings passed as arguments to "print"

# There are 4 ways to represent strings in browse

print "double quotes, " \\
      'single quotes, ' \\
      `back ticks, (which are treated as css selectors for syntax highlighting) ,` \\
       implicit strings and \\
       |
         multi 
         line
         strings
       |

# In addition to strings, there's also a few other literals like booleans, nil (like null in Java) and 
# numbers (which are treated as IEEE double precision floating points and support scientific notation)

print true false nil 12 3.4 5e6 7.8e-9 

# Here are some basic operators supported by browse

print 1 + 1 # = 2
print 0.1 + 0.2 # = 0.30000000000000004
print 8 - 1 # = 7
print 10 * 2 # = 20
print 35 / 5 # = 7

# Including uneven division.
print 5 / 2 # = 2.5

# And modulo division.
print 10 % 2 # = 0
print 30 % 4 # = 2
print 18.5 % 7 # = 4.5

# Precedence is enforced with parentheses.
print 1 + 3 * 2 # = 7
print (1 + 3) * 2 # = 8

# Negation uses the ! symbol
print !true # = false
print !false # = true

# Equality is ==
print 1 == 1 # = true
print 2 == 1 # = false

# Inequality is !=
print 1 != 1 # = false
print 2 != 1 # = true

# More comparisons
print 1 < 10 # = true
print 1 > 10 # = false
print 2 <= 2 # = true
print 2 >= 2 # = true

# Strings are concatenated with +
print "Hello " + "world!" # = "Hello world!"

# That's all the language fundamentals, but there are a few more things to note before diving into Rules and RuleSets

# While parentheses is used to control precedence in expressions,
# It has a special meaning when the first value between the parentheses is a rule name.
# In that case, it actually evaluates to the value of evaluating the rule.
# i.e. every rule in browse is not just a statement, but also an expression that can evaluate
# to a value

print (print 12) # will print "12" followed by "nil" (which is the return value of print)

# To define variables in browse, simply use the "set" rule
set x 12

# And to get the value, use get
get x # => 12

# that sets the value of "x" to 12. `set` takes a string and a value as arguments, and creates the variable
# 'x' in the previous example is just an implicit string. you can use any string as the variable name
set "hello world" "foo"

# and can even use expressions that evaluate to a string
set (get "hello world") "bar" # sets the variable "foo" to equal "bar"
print (get foo) # prints "bar" to the console

# There's also a shorter syntax to reference variables 
print $foo # = "bar"

# Finally, let's talk more about Rules and RuleSets

# A RuleSet is just a list of rules separated by semicolons and enclosed in braces

print { set x hi ; print $x }
# This simply prints the RuleSet "object" to the console. None of the nested rules are actually going to be evaluated

# Rules can also be separated by newlines instead of ';'

print { 
  set x hi
  print $x
} 

# Fun fact: this entire file is a valid RuleSet if you just surroundeded it with braces


# The RuleSet is a first class "object" that can be passed around as values and just encapsulates rules
# You can even refer to functions that don't exist inside a ruleset. This will only cause an error if and
# when that RuleSet is evaluated by something. So we could say
print {
  non_existent_function "some text" "and event another nested ruleset ->" {
    hello world
  }
}

# This will evaluate just find since the ruleset is never being evaluated
# It's not a very useful RuleSet. Let's talk about some useful ones

# In browse, there is no special syntax to define a function. Instead, there's a built in Rule
# called `fun` that takes a string (name) and a RuleSet (body) as arguments. It then defines a new rule 
# using the name you passed in which evaluates the ruleset when executed
fun sayHello {
  print hello world
}

sayHello # prints hello world to the terminal

# Internally, `fun` is a rule that just stores a mapping of the name "sayHello" to the provided RuleSet
# When `sayHello` is evaluated, the runtime finds that mapping, and evaluates the RuleSet

# There are two special rules that are available within a the body of a function - `bind` and `return`
#   bind takes a list of strings as arguments, and for each string, it will create a variable
#        with that string as the name, bound to the corresponding argument passed to the rule call
#        in other words, this is how your function can receive parameters
#   return just takes one argument and evaluates to that value. this is basically the same thing as the "identity" rule
#          but it makes for familiar code within the function definition. a function RuleSet always evaluates to whatever the 
#          last Rule in it evaluates to, so in other words, when using `return` as the last Rule in a function definition,
#          it gives you a way for the function to return something

fun double { bind x ; return $x + $x }
print (double 1) # => 2

# If you're wondering why everything seems a lot more complicated than a language that has a native
# function definition syntax, browse chose this because it lets library authors design very
# expressive rules that "feel" like they're a part of the language. The RuleSet pattern is
# really powerful. Let's continue to explore more built in rules

if ((double 1) == 2) then {
  print browse is awesome
} else {
  print browse sucks
}

# "if" is another built in rule that takes 3 or 5 arguments.
#    3 args : if (...) then { ... }
#    5 args : if (...) then { ... } else { ... }
# the "then" and "else" here are not special keywords in browse, these are just strings
# and the "if" rule simply checks for them. This improves code readability and they serve no other purpose
# This code should be fairly self explanatory. However, just note that the second argument to the "if" rule
# i.e. the condition that is tested, does not need to be wrapped in parentheses. It accepts any expression at all
# and we use the parentheses for readability. This is perfectly valid too

if 2 == 2 then { print browse is awesome } else { print browse sucks }

# also, the "if" rule evaluates to the value of whichever RuleSet it ends up evaluating
# this lets you use "if" as a ternary expression

print (if true then { double 1 } else { double 2 }) # => prints 2 to the console

# the "for" loop in browse is also implemented as a rule. This is one of those times where we harness
# the special powers of a RuleSet. let's start with an example

for { set i 2 ; test $i < 5 ; set i $i+1 } {
  print loop $i
}

# for takes 2 arguments, the iterator RuleSet, and the loop body RuleSet
# While the loop body RuleSet works just like the previous RuleSets we've seen
# The iterator is interesting, because "for" doesn't just evaluate the RuleSet sequentially
# Instead, it breaks apart the RuleSet:
#   1. First, the it evaluates the very first rule. This is the loop's initializer
#   2. Then, it runs every rule, (excluding the very last rule). There's a special rule available here called `test`.
#      if the argument passed to test is falsy, the loop ends. You can have non-test rules in here too
#   3. The body of the for loop is evaluated (i.e. the second argument)
#   4. Finally, the iterator rule (i.e. the last Rule in the iterator RuleSet) is evaluated
#   5. Repeat from step 2 

# Since the `for` loop is just an other rule, we can do some neat stuff with it

fun debug {
  if i == 4 then {
    print temporarily debugging the fourth iteration
    test false
  }
}
set firstTenGenerator { set i 1 ; test $i < 10 ; debug ; set i $i+1 }

for firstTenGenerator {
  if $i > 4 then {
    print I done goofed
  }
}

```

This guide just covers the basic language fundamentals some standard rules to help you get started

Check out the other pages of this wiki to learn the more advanced rules, how to write your own custom
rules, and more.

Additionally, check out the `examples` directory in the repo to see some neat examples of using what you've learnt here in real browse programs
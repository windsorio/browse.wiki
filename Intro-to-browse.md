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
#  2. however, while a function call causes the program to pass control to the function body
#     in browse, the context in which the rule is evaluated actually controls what the rule does
#     
#     A simple way to think about this is, whenever a rule is evaluated, it sends an "intent" 
#     consisting of the rule name and arguments to the "runtime" (i.e. the context in which the fn is evaluated
#     which can then do whatever it likes with that information
# We'll come back to this later, but for now, just think of them as function calls

# A very simple built-in rule is called print, and it just prints its arguments to stdout

print hello world  # prints "hello world" to the console

# You may be wondering why "hello world" isn't wrapped in quotes
# That's because browse support implicit strings, just like bash
# the very first word in a rule is always the rule (function) name
# and all arguments after that are expressions. So, in the example
# above, "hello" and "world" are two strings passed as arguments to "print"

# There are 4 ways to represent strings in browse

print "double quotes" ', single quotes' `, back ticks, (which are treated as css selectors for syntax highlighting)` ', ' implicit strings and |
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
print "Hello " + "world!"; # = "Hello world!"

# That's all the language fundamentals, there are a few more things to note before diving into Rules and RuleSets

# While parentheses is used to control precedence in expressions,
# It has a special meaning when the first value in parentheses is a rule name.
# In that case, it actually evaluates to the value of evaluating the rule.
# i.e. every rule in browse is not just a statement, but also an expression that can evaluate
# to a value

print (print 12) # will print "12" followed by "nil" (which is the return value of print)

# To define variables in browse, simply use the "set" rule
set x 12

# that sets the value of "x" to 12. `set` takes a string and a value as arguments, and creates the variable
# 'x' in the previous example is just an implicit string. you can use any string as the variable name
set "hello world" "foo"

# and can even use expressions that evaluate to a string
set (get "hello world") "bar"
print (get foo) # = "bar"

# Since referencing variables is really common in any language, there's a shorthand for it
print $foo # = "bar"

# TODO: talk about rulesets, fun, if, for, and other stdlib functions etc.

```



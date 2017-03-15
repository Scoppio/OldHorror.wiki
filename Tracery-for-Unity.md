I need to test some of its functionalities, like capitalizing words or just the first letter.

Some things need to be taken into consideration, first the way that "PushRules" works in "Grammar" object.
## PushRules
It is interesting that the "PushRules" allow you to create an *origin* that has all the necessary placeholders, but when you are creating rules other than origin, you must not declare a rule that makes use of another rule before declaring this other one.
Say you want to create a rule with the name of a few animals:

    { "animal" : ["lion","tiger","#color# bird"] }

You must first create the rule color that is referenced inside animals:

    {
        { "color" : ["blue","red","purple"] },
        { "animal" : ["lion","tiger","#color# bird"] }
    }

A roster configuration file is a JSON (JavaScript Object Notation) file provided to SparkBot during war creation. It outlines the criteria for each available slot in the war and provides descriptions to the player about what their role will be once selected. To someone who doesn't have experience with JSON, it may appear daunting. Rest assured, it is very easy to create and modify to fit your needs.

## Basic Structure
For starters, just create a new file and name it something like `rosterConfig.json`. We then want to open that file in your text editor of choice. Notepad is a good fallback if you don't have something like Atom or Visual Studio Code.

The root of the configuration file is a list, so we'll start off by simply denoting an array (a techy term for a list) with a pair of square brackets, like so:
```
[]
```

Now, each item in this list needs to be an object, since we want to store a list of criteria as well as a name and description. We can denote an object using curly braces. Let's go ahead and bulk out our first group object in the file:
```
[
    {
        "name": "Group 1",
        "description": "Alpha Point Defense",
        "member_criteria": []
    }
]
```

Alright, we just did a lot there. We named our first group "Group 1", which makes a lot of sense hopefully. We also gave it a description of "Alpha Point Defense". You can change these two values to whatever makes sense to you, but I'd recommend keeping the names the same so that it's obvious to the players what group number they are. 

You'll also notice that we created a "member_criteria" attribute in the object that is an array! This array is going to contain five criteria strings--one for each member that we'll fill into Group 1. We'll talk about criteria strings more in the following section, so for now let's just add a basic one: 
```
[
    {
        "name": "Group 1",
        "description": "Alpha Point Defense",
        "member_criteria": [
            "level.equals.60",
            "level.equals.60",
            "level.equals.60",
            "level.equals.60",
            "level.equals.60"
        ]
    }
]
```

Just like that, we've set up our configuration so that SparkBot will only fill Group 1 with level 60 players. To complete the roster, we just need to do what we just did again for the remaining nine groups, separating each object with a comma. I'll go ahead and add Group 2 just so you see what I mean.
```
[
    {
        "name": "Group 1",
        "description": "Alpha Point Defense",
        "member_criteria": [
            "level.equals.60",
            "level.equals.60",
            "level.equals.60",
            "level.equals.60",
            "level.equals.60"
        ]
    },
    {
        "name": "Group 2",
        "description": "Bravo Point Defense",
        "member_criteria": [
            "level.equals.60",
            "level.equals.60",
            "level.equals.60",
            "level.equals.60",
            "level.equals.60"
        ]
    }
]
```

## Criteria Strings
The criteria string language that SparkBot supports is really the glory of the whole system. It allows us to specify exactly what we're looking for in each member so that SparkBot builds our groups with a viable composition. Imagine if we just let it pick from random players--we'd get players of all levels, and might even get a group of only healers in light armor! Yikes.

A criteria string consists of three parts, each separated by a period. The first part denotes the attributes we want to evaluate. The second part is the operation that we want to perform on those attributes. The third are the values we're evaluating for. This will make more sense as we keep going.

## Multiple Attributes and Values
Let's say you want to slot someone with a Life Staff, but you don't care whether it's their primary or secondary weapon. We can use commas in the first part of our criteria string to denote that we're okay with either primaryWeapon or secondaryWeapon being a Life Staff, like this:
```
primaryWeapon,secondaryWeapon.equals.Life Staff
```

You can also do this with the values in the third part of the string. Let's say we want someone who uses either Heavy or Medium armor. We can denote something like this:
```
weight.equals.Heavy,Medium
```

## The Equals Operator
The `equals` operator checks if the given attributes are exactly equal to given values. This comparison is **case-sensitive**, so make sure to double check the roster for any capitalization. There are already a ton of examples above of the equality operator in use, so scroll back up and check 'em out!

## The NotEquals Operator
In contrast to the equals operator, the `notequals` operator checks if the given attributes are NOT equal to the given values. This can be useful if we want to make sure we don't have too many healers, like so:
```
primaryWeapon.notequals.Life Staff
```

## The GT and LT Operator
The `gt` operator stands for Greater-Than and checks if the given attributes are greater than the given value. Note that this will cause an error if you try to use it on text values, so be careful! Similarly, the `lt` operator stands for Less-Than and checks if the given attributes are less than the given values. Let's say we want a really strong group full of high-geared players:
```
gearscore.gt.560
```

## Multiple Criteria
We talked above about having multiple attributes or values, but that will select anyone who fits any of the combination of attributes and values. If we want to enforce multiple criteria, we can join multiple criteria strings together with an ampersand (&). For example, if we want someone who is level 60 and using Heavy armor, we can do something like this:
```
level.equals.60&weight.equals.Heavy
```

## Attribute Reference
The names of the attributes displayed on SparkBot's roster are slightly different so that they're pretty to look at. See the list below for the names of the attributes as you should enter them in the query. Note that the values in the spreadsheet are completely unmodified.
* name
* company
* level
* gearscore
* primaryWeapon
* secondaryWeapon
* weight
* notes

## Roster Samples
Some of the other pages in this wiki contain roster samples. Take a look if you're stuck or just looking for ideas on how to spice up your next war!
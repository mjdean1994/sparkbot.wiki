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
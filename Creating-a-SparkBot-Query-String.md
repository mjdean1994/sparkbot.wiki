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
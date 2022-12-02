# Day 1: Calorie Counting

[https://adventofcode.com/2022/day/1](official challenge)

You're in the deep dark jungle with some of Santa's Elves and each one has some food tucked into their pockets (insert gollum noise here).  Santa is a big list builder, and they follow suite building a list of the calories they are each carrying, item by item.  There is blank line between each elf's stash.  The challenge is to find which elf is carrying the most calories.  (hint: it's probably the fat one.)

![hqdefault](https://user-images.githubusercontent.com/41270935/205206461-57322e6b-16cb-4af4-8483-46291d735730.jpg)

First, we need to think about our API.  A function which takes a String and returns an Int should work:

```
fun findElfWIthMostCalories(String) : Int
```

The String will be the multi-line block of text provided in the web page.

First, we'll need to turn this into something we can more easily iterate over.....  needle drop.  We to write a TEST first.

```



```



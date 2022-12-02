[official write up](https://adventofcode.com/2022/day/1)

You're in the deep dark jungle with some of Santa's Elves and each one has some food tucked into their pockets (insert gollum noise here).  Santa is a big list builder, and they follow suite building a list of the calories they are each carrying, item by item.  There is blank line between each elf's stash.  The challenge is to find which elf is carrying the most calories.  (hint: it's probably the fat one.)

![hqdefault](https://user-images.githubusercontent.com/41270935/205206461-57322e6b-16cb-4af4-8483-46291d735730.jpg)

First, we need to think about our API.  A function which takes a String and returns an Int should work:

```
fun findElfWIthMostCalories(String) : Elf
```

The String input will be the multi-line block of text provided in the web page.

"What's an `Elf`?" you ask....

```
data class Elf (val number : Int, val calories : Int)
```

A very simple data class, just to work with.  I don't know that I'll need it, I probably won't.  But I prefer to model my applications based on the domain, not on efficiency of the code.

First, we'll need to turn this into something we can more easily iterate over.....  needle drop.  We to write a TEST first.

```kotlin
    @Test
    fun example() {

        val payload = """
            1000
            2000
            3000

            4000

            5000
            6000

            7000
            8000
            9000

            10000
        """.trimIndent()

        val elf = findElfWIthMostCalories(payload)

        assertThat(elf.number).isEqualTo(4)
        assertThat(elf.calories).isEqualTo(24000)

    }
```

To be continued, because I should have turned back into a pumpkin 30 minutes ago.

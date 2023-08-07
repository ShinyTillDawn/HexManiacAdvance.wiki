# Introduction
This scripting tutorial will hone in on individual commands that are commonly used when configuring NPCs and map scripts in the overworld, as well as how scripts are divided up in Hex Maniac Advance (HMA) and what the `<auto>` argument does. Having the information on what these commands do will allow ROM hack developers to get the most out of this API; in other words, they can create characters and overworld events that work exactly how they want them to work.


# Sections
Many preexisting and user-created scripts have branching code so that different things can happen when running a single script. These variations could be attributed to the player's progression in the game, random chance, or whether or not the player has room for more Pokémon/items. Regardless of the reasoning, HMA divides code segments into sections to make the whole script easier to follow, and they're labeled by numbers (`section0`, `section1`, and so on) instead of locations in the ROM.

For example, this vanilla, Pacifidlog Town NPC script has two different sections — each section corresponds to a different message that the player sees, depending on whether or not the player can Surf to Mirage Island. The top section, `section0`, would run all the way to its `end` command if the Island was not present, resulting in the player seeing the top message (indicated by the content inside the curly braces). If it was present, then the `if.yes.goto <section1>` command would run, followed by all of the commands underneath `section1`. As a result, the player sees the bottom message instead.
```
section0: # 204111
  lock
  faceplayer
  special2 0x800D IsMirageIslandPresent
  if.yes.goto <section1>
  msgbox.default <204140>
{
I can't see MIRAGE ISLAND today\.
}
  release
  end

section1: # 20412D
  msgbox.default <204161>
{
Oh! Oh my!
I can see MIRAGE ISLAND today!
}
  release
  end
```

When creating a script from scratch, you can use names like `<section1>`, `<section2>`, `<fullBag>`, or practically anything each time you need to use a command that can disjoint code (such as `goto` or `call`).
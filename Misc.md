# Misc Functions
- `Stacked.round(number, digit_position)` -> num
  + Rounds up a number to a certain digit.
- `Stacked.isxmult/ismult/isxchips/ischips(str)` -> bool
  + Returns `true` if the string is a return key that gives the respective mult/chips.
- `Stacked.is_mult_or_chips(str)` -> bool
  + Returns `true` if the string is a return key that gives either mult or chips.
- `Stacked.is_food_joker(key)` -> bool
  + Returns `true` if the joker is a Food joker. Relies on whether the mod adds the joker to the Food pool or not.
- `Stacked.t_contains(table, check)` -> bool
  + Returns `true` if `table` contains `check`. `check` can be a table.
- `Stacked.equal(t1, t2)` -> bool
  + Returns `true` if `t1` and `t2` are identical.
- `Stacked.get_similar_pool(pool, args)` -> table
  + Used to filter out centers with specific arguments. Used in `joker_curse8`'s code:
```lua
card:set_ability(pseudorandom_element(Stacked.get_similar_pool(G.P_CENTER_POOLS.Joker,{rarity = card.config.center.rarity}), pseudoseed(card.config.center.key.."_jc8_roll")).key) --Turns the Joker into a random Joker of the same rarity.
```
- `string.split(string, separator)` -> table
  + Used to split a string. Returns a table of different parts of that string.
- `Stacked.stylize_text(str, args)` -> str
  + Used to stylize the text faster.
  + EX:
```lua
local string = "{C:attention}this is{C:green} something{C:blue} that i shouldve{C:gold} probably{C:red} changed the size earlier"
print(Stacked.stylize_text(string, {s = 0.5}))
-- -> {C:attention,s:0.5}this is{C:green,s:0.5} something{C:blue,s:0.5} that i shouldve{C:gold,s:0.5} probably{C:red,s:0.5} changed the size earlier
```

- `Stacked.manual_parse(text, args)` -> table
  + Used to automate the process of parsing a table of strings.
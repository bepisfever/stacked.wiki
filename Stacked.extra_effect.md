# API Documentation: `Stacked.extra_effect`
- Required parameters:
  + `key` (str): Self-explanatory. (doesn't add a mod prefix!)
  + `type` (str/table): Used to determine the type of the effect. Basic ones include: `"passive"`, `"attack"`, `"cursed"`. This can be a table for it to count as two or more types at the same time. The effect's UI also uses this to auto-add types under the effect's name.
- Optional parameters:
  + `ability` (table): Used to add this table to the Joker's extra effect when created. This can be accessed by `card.ability.hsr_extra_effects[i].ability`.
  + `no_potency` (bool): If the effect doesn't use potency, this should be set to `true`. Else, it can be ignored.
  + `prevent_sold` (bool): If set to `true`, disable the ability to sell the Joker.

## Notes
- The localization of extra effects is stored in `G.localization.ExtraEffects`.
- The localization of extra effect types is stored in `G.localization.ExtraEffectTypes`.

## API Methods
- Commonly used arguments:
  + `ability_table` (table): Refer to the extra effect's ability table.
  + `ability_index` (num): Refer to the position of the extra effect within the Joker's extra effect table.
- `in_pool(card) -> bool`
  + Used to determine should the extra effect be able to spawn.
- `loc_vars(info_queue, card, ability_table)`
  + Accepts `background_colour`, `main_name_colour` and `name_background_colour` as parameters alongside `vars`.
- `calculate(card, context, ability_table, ability_index)`
  + Used similarly like SMODS.Joker's calculate.
- `randomize_values(card, ability_table, ability_index)`
  + Used to randomize the extra effect's ability table whenever it's created.
- `update_values(card, ability_table, ability_index)` 
  + Used to update the extra effect's ability table. Important for effects that scale on potency.
- `on_apply(card, ability_table, ability_index)`
  + Used for functions relating to when the effect is applied on the Joker. Only run when the Joker is in `G.jokers.cards`.
- `on_remove(card, ability_table, card_destroyed, ability_index)`
  + Used for when the effect is removed from the Joker. Also run when the Joker is removed from `G.jokers.cards`.
  + `card_destroyed` is `true` when `on_remove` is run due to the Joker being destroyed.
- `prevent_destruction(card, ability_table, ability_index)`
  + Used to prevent the Joker from being destroyed.
  + Example:
```lua
prevent_destruction = function(card, ability_table, ability_index)
    if ability_table.remaining > 0 then
        ability_table.remaining = ability_table.remaining - 1
        if ability_table.remaining <= 0 then
            table.remove(card.ability.hsr_extra_effects, ability_index)
        end
        SMODS.calculate_effect({message = "Blocked!"}, card)
        return{
            block = true --Returning block will prevent the Joker from being destroyed.
        }
    end
end,
```
- `prevent_other_destruction(card, ability_table, other_card, ability_index)`
  + Used to prevent other cards from being destroyed.
  + Example:
```lua
prevent_other_destruction = function(card, ability_table, other_card, ability_index)
    if ability_table.remaining > 0 and other_card.playing_card then
        ability_table.remaining = ability_table.remaining - 1
        if ability_table.remaining <= 0 then
            table.remove(card.ability.hsr_extra_effects, ability_index)
        end
        SMODS.calculate_effect({message = "Blocked!"}, other_card)
        return{
            block = true
        }
    end
end,
```
- `modify_scale(card, ability_table, ability_index)`
  + Used to change the Joker's scaling.
  + Example:
```lua
modify_scale = function(card, ability_table, ability_index)
    return{
        scale = ability_table.buff
    }
end,
```
- `on_destroy(card, ability_table, ability_index)`
  + Run when the Joker is destroyed.
- `probability_vars(card, ability_table, probvars, ability_index)`
  + Used to change the Joker's numerator/denominator.
  + Example:
```lua
probability_vars = function(card, ability_table, probvars, ability_index)
    probvars = probvars or {}
    probvars[1] = probvars[1] or 0
    probvars[1] = probvars[1] + ability_table.buff

    return probvars
end,
```
- `modify_calculate(card, context, other_card, ability_table, ret, ability_index)`
  + Used to change any Joker's calculate returns.
  + Example:
```lua
modify_calculate = function(card, context, other_card, ability_table, ret, ability_index)
   ret.message = ":3"
end,
```
- `change_calc_type (card, context, other_card, ability_table, ret, ability_index)`
  + Works pretty much identically the same as `modify_calculate` with the only difference being in the timing (runs first). 
- `check_showman(card, ability_table, card_key, abiltiy_index)`
  + Used to enable a card to appear multiple times.
  + Example:
```lua
check_showman = function(card, ability_table, card_key, abiltiy_index)
    if card_key == card.config.center.key then
        return true
    end
end,
```
- `probability_reroll(card, obj, res, ability_table, ability_index, numerator, denominator)`
  + Used to change the result of a probability through rerolling/setting it.
  + `obj`: The object that's running the probability check.
  + Example:
```lua
probability_reroll = function(card, obj, res, ability_table, ability_index, numerator, denominator)
    if card == obj and not res then
        return{
            to_true = math.ceil(ability_table.buff),
            func = function()
                SMODS.calculate_effect({message = "Rerolled!", colour = G.C.GREEN}, card)
            end,
        }
    end
end,
```

## New contexts
This context is used for changing the Joker's Chips/Mult return.
```lua
calculate = function(card, context, ability_table, ability_index)
    if context.joker_buff then
        return{
            buff = 1.5
        }
    end
end,
```
These contexts are used for changing the Joker's Chips/XChips/Mult/XMult return.

```lua
calculate = function(card, context, ability_table, ability_index)
    if context.chips_buff then
        return{
            buff = 1.5
        }
    end
end,
```
```lua
calculate = function(card, context, ability_table, ability_index)
    if context.xchips_buff then
        return{
            buff = 1.5
        }
    end
end,
```
```lua
calculate = function(card, context, ability_table, ability_index)
    if context.mult_buff then
        return{
            buff = 1.5
        }
    end
end,
```
```lua
calculate = function(card, context, ability_table, ability_index)
    if context.xmult_buff then
        return{
            buff = 1.5
        }
    end
end,
```
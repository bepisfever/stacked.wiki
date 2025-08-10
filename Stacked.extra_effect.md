# API Documentation: `Stacked.extra_effect`
- Required parameters:
  + `key` (str): Self-explanatory. (doesn't add a mod prefix!)
  + `type` (str/table): Used to determine the type of the effect. Basic ones include: `"passive"`, `"attack"`, `"cursed"`. This can be a table for it to count as two or more types at the same time. 
- Optional parameters:
  + `ability` (table): Used to add this table to the Joker's extra effect when created. This can be accessed by `card.ability.hsr_extra_effects[i].ability`.
  + `no_potency` (bool): If the effect doesn't use potency, this should be set to `true`. Else, it can be ignored.

## API Methods
- Commonly used arguments:
  + `ability_table` (table): Refer to the extra effect's ability table.
  + `ability_index` (num): Refer to the position of the extra effect within the Joker's extra effect table.
- `loc_vars(info_queue, card, ability_table)`
  + *(info_queue doesn't work for now.)*
- `calculate(card, context, ability_table, ability_index)`:
  + Used similarly like SMODS.Joker's calculate.
- `randomize_values(card, ability_table, ability_index)`
  + Used to randomize the extra effect's ability table whenever it's created.
- `update_values(card, ability_table, ability_index)`: 
  + Used to update the extra efect's ability table. Important for effects that scale on potency.
- `on_apply(card, ability_table, ability_index)`:
  + Used for functions relating to when the effect is applied on the Joker. Only run when the Joker is in `G.jokers.cards`

By modifying the effects section, you can control how potion effects behave in the plugin.
By default, you can modify the effect duration, the maximum level, and whether particles are hidden.

```yaml
  default:
    # How long the effects will last when applied, in ticks
    duration: 280
    # The maximum amplifier allowed in recipes
    # To apply this change retroactively, see beacon-item.nerfs.force-downgrade
    max-amplifier: 3
    # Set to true to hide particles for the effect, false to use beacon ambient effect
    hide-particles: false
```

You can also choose to override specific potion effects.
Specified properties override values from the default section.
For example, to prevent the night vision effect from flickering:
```yaml
  night_vision: # must match vanilla names
    duration: 400
```
There are also options not available in the default section:
### `name-override` and `format-override`
You can override how potion names and levels appear to players.
By default, players will see the potion names in their client language, 
and Roman numerals are used for levels 1 to 10.
```yaml
night_vision:
  # (Note that you don't need to supply a color, the text will have the potion color by default.)
  name-override: Really Good Eyesight
  format-override: number # number is currently the only valid option
```
### `exp-cost`
You can also override the experience cost of this potion effect.
Constants and placeholders are supported.
`beacon-item.nerfs.exp-levels-per-minute` still needs to be non-zero for any exp to be consumed.
When you supply a single value, the final cost will be `exp-cost * level`.
```yaml
hero_of_the_village:
  # default max-amplifier = 3
  exp-cost: 10
  # At level 1, costs 10 levels per minute
  # At level 2, costs 20 levels per minute
  # At level 3 or above, costs 30 levels per minute
```
When you supply a list of values, the final cost will be the corresponding entry.
```yaml
hero_of_the_village:
  # default max-amplifier = 3
  exp-cost:
  - 5 # At level 1, costs 5 levels per minute
  - 25 # At level 2, costs 25 levels per minute
  - 125 # At level 3 or above, costs 125 levels per minute
```
#### Discrepancy between `exp-levels-per-minute` and `exp-cost`
When using `exp-cost`, overpowered effects (i.e. effects that exceed max-amplifier) will instead use the exp-cost of highest level possible, whereas previously it would've been calculated using `exp-levels-per-minute * level`.

In the example above, if you have a `hero_of_the_village=9` beacon, it will only cost 125 levels per minute.
  
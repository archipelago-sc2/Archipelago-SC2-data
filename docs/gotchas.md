# Gotchas
Writing down pitfalls encountered over time spent working on the project to hopefully not fall into them again.

## Data
### Magazines
A unit can have multiple Magazine abilities with different ammo. However, a `CEffectUseMagazine` needs to specify which magazine Abil it is using, or it will use all and will ignore current ammo count and maximums for the later ones.

### X.5 Supply Display on Build Button
SC2 normally rounds fractional supply costs up to the nearest integer when displaying them on build buttons. It is possible to do fractional supply costs, but two changes are required per-button:

1. Add a TooltipVitalOverrideText entry to the relevant build button, using the Life index.

2. Define the corresponding string, prefixed with an empty FEFEFE color tag.

See the Scout and Swarmling build buttons for reference.

## Triggers
### Cutscenes
Most cutscenes disable all units / factions not part of the cutscene. This means conditions checking the presence of enemies in a trigger like a victory trigger may behave unexpectedly around cutscenes.

For example, there was a bug in The Dig where the "kill the bases" locations would send when triggering the cutscene on reaching the base.


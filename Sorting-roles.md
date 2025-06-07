By default, scenario roles are ordered by whenever they were added. Individual roles can be reordered by clicking and dragging them, but reordering the entire scenario is done by clicking the `Sort roles` button in the upper right corner of the scenario. When sorting, [alignment roles](https://github.com/BizzarBlitz/MassacardsScenarioEditor/wiki/Roles#alignments) are always placed after all other roles.
## Sort options
When hovering over the `Sort roles` button, multiple options to configure how roles are sorted become visible:
### Autosort
When enabled, scenario roles will automatically sort themselves.
### Sort criteria
- Alignment (default): Sorts roles by intuitive alignment order, grouping similar alignments together
  - Alignment order: Murderous, Dark Innocent, Innocent, Neutral, True Neutral, None, Undead, Hungry, Unknown
- Lights out phase: Sorts roles by their lights out phase order, with roles that have no lights out phase being sorted last
  - Lights out order: [Private Eye](https://massacards.miraheze.org/wiki/Private_Eye), Murderous, Dark Innocent, Neutral, Undead, Hungry, None, Innocent, True Neutral, Unknown
- Name: Sorts roles by alphabetical order. [Alignment roles](https://github.com/BizzarBlitz/MassacardsScenarioEditor/wiki/Roles#alignments) are sorted based on their alignment names
### Isolate required roles
When enabled, required roles will be placed before all other roles regardless of sort order.
### Prioritize super roles
When enabled, super roles will be sorted before other roles. Unless roles are sorted by name, super roles will still be grouped with the other roles in their alignment.
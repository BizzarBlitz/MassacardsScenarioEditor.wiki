## Adding roles
Roles can be added by either clicking the `Add role` (+) button to the right of the scenario name or by clicking anywhere inside the scenario. By default, new roles will be Bystanders, but hovering over the `Add role` button brings up settings that allow you to configure what role gets added:
- Bystander (default): Inserts a Bystander
- Any role: Inserts an Unknown Alignment role
- Random role: Inserts a random role (abiding by [randomization settings](https://github.com/BizzarBlitz/MassacardsScenarioEditor/wiki/Randomizing-roles#randomization-options))
- Last role duplicate: Inserts a duplicate of the last role in the scenario

There is also the `Fill required roles` option, which inserts the default required roles (Killer, Private Eye, Witness) if they are not present.
## Editing roles
Any role can be edited by clicking on its name and editing the text. Role names have a case-insensitive autocomplete, which shows up as gray text. Pressing enter will autofill the role name with the displayed autocomplete option. You may also type out the role name manually and it will autofill the name with proper casing.
### Alignments
Role alignments sync with the role name whenever it changes, but the option to change the alignment (for something like randomization) is still available by clicking the alignment name and editing it as you would the role name. Clicking the alignment icon turns the role into an **alignment role**, which represents a placeholder for any role of that alignment. Alignment roles can be made regular roles by clicking the alignment icon again or by changing the role's name.
## Removing roles
Roles can be removed by either clicking the `Delete` (X) button by middle clicking the role itself. Similarly to adding roles, middle clicking an empty space in the scenario will delete the last role. To delete all roles, you can click the `Delete all roles` (trash bin) button in the lower right corner of the scenario.
## Other role controls
- Randomize (die) button: Randomizes the role (abiding by [randomization settings](https://github.com/BizzarBlitz/MassacardsScenarioEditor/wiki/Randomizing-roles#randomization-options))
- Duplicate button: Creates a new role with all the same data (including mismatched alignments)
- Read wiki entry (book) button: Opens the role's [Massacards Wiki](https://massacards.miraheze.org) entry in a separate tab
  - For alignment roles, this opens the wiki page for the alignment
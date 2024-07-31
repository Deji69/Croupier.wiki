# JSON Rulesets

In order to allow comprehensive configuration of roulette rulesets, as well as the potential for users to create and share their own rulesets, Croupier now has a JSON ruleset format which will be loaded from files present in the `rulesets` subdirectory in Croupier's installation folder, for example you may have the following:

```
./rulesets
    Custom.json
    RR14.json
    RR15.json
    RRWC2023.json
```

Croupier will detect and parse these files. Each valid configuration file will then be listed as an option in Croupier's ruleset window, allowing you to specify which ruleset to use. This choice is saved and will be the ruleset used until you change it again.

The provided rulesets will have comments explaining what various properties do.

## Format

[JSON](https://en.wikipedia.org/wiki/JSON) is a configuration format. It is somewhat simple and friendly in syntax, but a file with invalid syntax cannot be used by Croupier, so it's advised to be comfortable editing JSON configuration files. The following will assume basic knowledge. Any text editor can be used for editing JSON files, but VS Code is recommended for reliable syntax highlighting and error detection (set the language to "JSON With Comments").

Each JSON Ruleset file has the following structure (let's pretend we're opening `RR15.json` from above):
```json
{
    "Name": "RR15",
    "Rules": {
        // ...
    },
    "Tags": {
        // ...
    }
}
```

On the shallowest level, we have 3 properties: `Name`, `Rules`, `Tags`

`Name` is how the Croupier app will refer to the ruleset. Do not set this value to `"Custom"` as that is reserved by Croupier.
`Rules` will contain the basic rules for spin generation, which will apply to every spin made under this ruleset.
`Tags` will contain rules for tagging certain kinds of conditions on specific targets. It will be possible to ban conditions using this to tag a condition, then adding that tag to the `Banned` list under `Rules`.

### Rules

Within `Rules` you have various settings you can change:
![image](https://github.com/user-attachments/assets/8cefee48-cf46-4ed9-bcdb-c93f4ea97e49)

Most of these are boolean values, so change them to `true` or `false` to enable or disable the setting respectively.

The `LiveComplicationChance` setting is an integer, use a value between 0 and 100.

The `Banned` setting is a bit different, as it is a list of strings referring to tags (which we create within `Tags`).

```json
/**
 * The per-target tags that Croupier should avoid generating in spins.
 * Default: ["Slow", "Hard", "Extreme", "Impossible", "Buggy", "EasterEgg"]
 * Special values:
 *   "EasterEgg" - Croupier only adds easter egg methods (e.g. Sacrificial Knife in SF/Sgail, Letter Opener in Mendoza, Battle Axe in WC) if this is not present.
 */
"Banned": ["Extreme", "Impossible", "Buggy", "EasterEgg"]
```

In this example, we've set up the ruleset to tell Croupier to not give us any target conditions that are tagged as "Extreme", "Impossible", "Buggy" or "EasterEgg", but in this instance we've allowed "Slow" and "Hard" conditions by not including them in the list. This is ultimately meaningless unless a condition has one of these tags...

### Tags

The `Tags` section allows you to specify how Croupier will detect and associate specific conditions with the tags that you have the option to ban, which will look like this...

```json
"Tags": {
	/** Kalvin Ritter **/
	"KR": {
		"Impossible": ["Electrocution", "Fire", "InjectedPoison", "SMG", "Sniper", "ImpactExplosive"],
		"OnlyLoud": ["AssaultRifle", "Shotgun"]
	},
	/** Jasper Knight **/
	"JK": {
		"Impossible": ["Electrocution", "Fire", "InjectedPoison", "SMG", "Sniper", "Explosive"],
		"OnlyLoud": ["AssaultRifle", "Shotgun"]
	},
        // ...
}
```

Each entry under `Tags` is a key-value pair with the key being a target's designated initials (KR for Kalvin Ritter, etc.) and a subsection on the value side.

The subsection for each target is another set of key-value entries with the values being lists of conditions and the key being a tag you wish to assign to them. The condition strings can be in any format that Croupier recognises, though using the output from copying a spin from Croupier is recommended (in provided files, they're the official kill method names copied from Croupier, with any spaces removed).

The keys representing tag names can be whatever you wish, however `OnlyLoud` is one special value where Croupier will automatically ditch a spun method if it is a silenced variant of a firearm.

So when we use `"OnlyLoud": ["AssaultRifle", "Shotgun"]` for `"JK"`, we're telling Croupier that if a method spun for Jasper Knight is Assault Rifle or Shotgun, it should respin unless the spin can be completed only using loud variants of the weapon. It will therefore never spin "Silenced Shotgun".

Any tag that isn't `"OnlyLoud"` can be banned by adding it to the `"Banned"` list under `"Rules"`, so when we have:
```json
"Impossible": ["Electrocution", "Fire", "InjectedPoison", "SMG", "Sniper", "Explosive"],
```

All of these kill methods are tagged with `"Impossible"`. Bear in mind that this alone does nothing useful. Unlike ``OnlyLoud"`, `"Impossible"` has no meaning to Croupier. However if you add `"Impossible"` to the `"Banned"` list in `"Rules"`, then Croupier will know it should discard spins that have these conditions present for that target.

In addition to all the possible condition strings you can intuit or copy straight from Croupier, the following special values exist for the purpose of targeting specific kill types or disguise combinations:

- `"HostileNonRemote"` - Croupier will tag the method if it can't be done remotely*, but only if the disguise is hostile (or "hostile-like").
- `"LoudLive"` - Croupier will tag the method if it is a loud firearm kill and the 'Live' complication is set.
- `"RemoteExplosive`" - Croupier will tag the method if it is Explosive and the kill type is Loud or Loud Remote.
- `"ImpactExplosive"` - Croupier will tag the method if it is Explosive and the kill type is Impact.

* which kill methods are considered are viable to do remotely is taken from the [F7SC Roulette Rivals rules](https://docs.f7sc.com/en/roulette-rivals/gameplay-specific-rules) and is not configurable at the time of writing.
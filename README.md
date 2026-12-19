# darktide-mods-perfect-thrust
Perfect Thrust adds a small ring around the crosshair that shows when a charged heavy attack has received the full benefit of your charge-dependent effects - the **Thrust** and **Slow and Steady** blessings, the Ogryn talent **Crunch!**, and the built-in windup bonus some weapons have. These effects reach their maximum well before the weapon releases the attack on its own, and the game gives no feedback for that moment. The ring fills while the effects build and turns green once **all** of them are capped, so you can release immediately instead of holding until the forced release.

By default the ring also marks the moment a charge counts as a heavy attack: it turns lime there while the effects keep building, and without any of these effects it simply turns green there (see [Heavy attack threshold](#heavy-attack-threshold)).

After READY, one enlarged white segment travels once around the green ring until the weapon would release the attack on its own if you keep holding - the fully charged attack that blessings such as **Unstoppable Force** need (see [Auto-release marker](#auto-release-marker)).

The same ring also works while you aim down sights with the ranged blessings **Surgical** and **Pinpointing Target**, which build stacks while aiming: it fills as the stacks build and turns green once they are all at their maximum (see [Aiming blessings](#aiming-blessings)). With Surgical, a cyan marker shows the point from which your critical chance is already 100 %, often well before all ten stacks (see [100 % critical chance marker](#100--critical-chance-marker)).

The mod is purely visual. It never releases attacks, changes timings, simulates input or alters buffs.

## Display

The ring sits around the crosshair. With `Follow crosshair` on (the default) it moves with the crosshair when the game's camera sway shifts it while you charge and move; otherwise it stays at the centre of the screen. With `Show heavy attack threshold` on (the default) it is drawn from the moment you start charging an attack; with it off, only while a charge-dependent effect is building and, for the [auto-release marker](#auto-release-marker), after READY (colors shown are the defaults, see [Colors](#colors)):

| State | Ring |
| --- | --- |
| Idle | Hidden |
| Charging | Amber segments fill clockwise from the top |
| Heavy attack available, effects still building | The lit segments turn lime with a brief pulse, and the ring keeps filling |
| READY - every tracked effect is at its maximum, or, without effects, the attack counts as a heavy attack | Fully green, with a brief pulse |
| Holding on after READY | Stays green, with one larger white segment travelling clockwise from the top; it completes one turn when the weapon would release the attack on its own |
| Released, cancelled into a block, weapon switched, downed | Hidden immediately |

With effects, one ring spans the whole expected charge. With Thrust on a combat axe, for example, a release counts as a heavy attack from 0.35 s and Thrust is capped at 0.90 s, so the ring turns lime a little over a third of the way round and green when it is full. Without effects the ring ends at the heavy attack threshold and turns green there. After READY the ring stays full for as long as you keep charging, with the white marker counting down to the weapon's automatic release; holding longer gains nothing for the tracked effects, but fully charged mechanics such as Unstoppable Force need exactly that release.

In `Progress + READY` mode the ring starts filling as soon as you press attack, so a light attack briefly shows a partially filled ring until it is released. With `Show heavy attack threshold` off, the ring only appears once the first stack of an effect has arrived, shortly after the attack has become a heavy attack, so light attacks never make it flicker.

With `Display` set to `READY only` the ring stays hidden while charging, including the lime phase, and only appears at READY. The white marker then runs on it as usual.

The rings only show your own charges and aims; while you spectate a teammate they stay hidden, and they return once you are rescued or respawn.

`Ring style` sets how a ring is drawn, separately for the melee and the aiming ring. `Segmented` (the default) draws the 48 small squares described above. `Smooth` draws a continuous band instead, its filled part anti-aliased, which stays easy to read at low resolutions and on low graphics settings: the filled part reaches exactly as far as the charge, the rest of the circle shows the unfilled color, the READY pulse briefly thickens the band, and the auto-release marker and the [100 % critical chance marker](#100--critical-chance-marker) are short ticks across it. States, colors, sizes, positions and timing are the same in both styles.

## What it tracks

Nothing is hard-coded per weapon. When you start charging, the mod looks through your active buffs once and picks every effect that gains stacks while a heavy attack is charged. Effects tied to the weapon you are *not* holding are ignored. This covers all of today's effects and any future blessing or talent that works the same way:

| Effect | Type | Weapons | Max stacks | Per stack | Counts when |
| --- | --- | --- | --- | --- | --- |
| Thrust | Blessing | Bully Clubs, Chainaxes, Cleavers, Combat Axes, Crushers, Duelling Swords, Heavy Swords, Latrine Shovels, Pickaxes, Power Swords, Sapper Shovels, Shock Mauls, Thunder Hammers | 3 | +5 / 10 / 15 / 20 % Strength by blessing tier (Thunder Hammers: +5 / 7.5 / 10 / 12.5 %) | Always |
| Slow and Steady | Blessing | Cruncher, Mace of the Righteous, Pickaxes | 3 | 5 / 6 / 7 / 8 % of max Toughness by blessing tier, replenished when the attack hits | Always |
| Crunch! | Ogryn talent | Any Ogryn melee weapon | 4 | +7.5 % damage and +7.5 % stagger (impact) | Always |
| Windup bonus | Built into the weapon | Crowbar | 3 | +7.5 % Strength | Always |
| Windup bonus | Built into the weapon | Thunder Hammers | 3 | +12.5 % Strength | Always |
| Windup bonus | Built into the weapon | Cruncher | 4 | +10 % Strength | Always |
| Windup bonus | Built into the weapon | Mechanicus Power Sword | 4 | +12.5 % Strength | Only while the weapon special is active |
| Windup bonus | Built into the weapon | Penitent Eviscerator | 4 | +12.5 % Strength | Only while the weapon special is active, which is when you charge the special attack |
| Windup bonus | Built into the weapon | Relic Blades | 3 | +8 % heavy melee damage | Only on heavy attacks charged while sprinting |

Blessing, talent and weapon names follow kuli's guides (see [Credits & Sources](#credits--sources)); the built-in windup bonuses are taken from the game's weapon templates. Charges that keep blocking while they wind up, as on the shield weapons and the Novitiate Blade, are supported as well.

<details>
<summary>Buff templates (for modders)</summary>

The mod picks every buff whose template procs on `on_windup_trigger` and adds stacks of a child buff with a `max_stacks` limit - either through `child_buff_template` with `add_child_proc_events`, or through the `*_parent` / `*_child` naming convention for proc buffs that add their child themselves.

| Effect | Buff template | Max stacks |
| --- | --- | --- |
| Thrust | `weapon_trait_bespoke_<weapon>_windup_increases_power_parent` | 3 |
| Slow and Steady | `weapon_trait_bespoke_<weapon>_toughness_on_hit_based_on_charge_time` | 3 |
| Crunch! | `ogryn_windup_increases_power_parent` | 4 |
| Windup bonus (Crowbar) | `windup_increases_power_default_parent` | 3 |
| Windup bonus (Thunder Hammers) | `windup_increases_power_default_three_steps_parent` | 3 |
| Windup bonus (Cruncher) | `windup_increases_power_default_four_steps_parent` | 4 |
| Windup bonus (Mechanicus Power Sword) | `windup_increases_special_power_default_parent` | 4 |
| Windup bonus (Penitent Eviscerator) | `chainsword_2h_p2_windup_increases_special_power_default_parent` | 4 |
| Windup bonus (Relic Blades) | `windup_increases_damage_on_sprint_parent` | 3 |

Weapon templates with a built-in windup bonus: `crowbar_p1_m1`, `thunderhammer_2h_p1_m1/m2`, `ogryn_hammer_2h_p1_m1`, `powersword_p3_m1`, `powersword_2h_p1_m1/m2`, `chainsword_2h_p2_m1`. Charging is read from `ActionWindup` and `ActionBlockWindup`.

When a charge starts, each buff's own proc conditions are checked the way `ProcBuff` does for the `on_windup_trigger` event - `conditional_proc_func`, then `specific_check_proc_funcs.on_windup_trigger` or else `check_proc_func`, with the windup's `action_settings` as the event parameter. Of today's effects, only three have a condition beyond the weapon being wielded: the Relic Blades' bonus needs a sprint windup (`is_sprint_windup`) while sprinting, and the bonuses of the Mechanicus Power Sword and the Penitent Eviscerator need the weapon special to be active. The Penitent Eviscerator's special windups switch the special on themselves (`activate_special_during_windup`) before the mod checks the condition, so those charges count and its normal heavy attacks do not.

</details>

Conditional effects are checked when you start charging: an effect whose condition is not met at that moment - the Relic Blades' sprint-only bonus on a heavy attack charged without sprinting, the bonus of the Mechanicus Power Sword or the Penitent Eviscerator with the special off - cannot stack during this charge and is left out. If no other effect is active, the ring follows the [heavy attack threshold](#heavy-attack-threshold) alone. An effect that is kept only counts for READY once it has actually started stacking during the current charge. Stacks left over from the previous attack are ignored until the game has cleared them.

If the weapon special turns off during a charge, the effects are checked again. On the Penitent Eviscerator, chaining into the special charge while holding sprint does this: pressing the special during the previous attack stops the sprint, and the sprint that starts again once the charge has begun switches the special off, so the windup bonus stops stacking. An effect that has already started stacking stays at the stacks it reached, and one that has not is left out, so READY no longer waits for stacks that cannot come. If no effect is left, the ring follows the [heavy attack threshold](#heavy-attack-threshold) alone.

### How the stacks build

The first stack is granted at the charging action's latest chain time - on most weapons the moment the heavy swing can start, shortly after a release already counts as a heavy attack - then one more each interval. According to kuli's guides the interval is 0.25 s on most weapons and 0.2 s on Pickaxes, Thunder Hammers and the Chainaxe Mk IV; attack speed buffs change neither the first stack nor the interval. A 3-stack effect is therefore capped two intervals after its first stack, and a 4-stack effect such as Crunch! three intervals after it. With several effects, READY waits for the slowest one - with Thrust and Crunch! on an Ogryn, READY follows Crunch!.

## Heavy attack threshold

With `Show heavy attack threshold` on (the default), the ring also marks the earliest moment you can let go and still get a heavy attack:

* **Without charge-dependent effects** the ring fills up to that moment and turns green. This also covers flat heavy attack bonuses that do not depend on how long you charge, such as heavy attack damage talents, and the heavy bashes and stabs of ranged weapons. Holding longer than READY adds no damage.
* **With charge-dependent effects** the lit segments turn lime at that moment, with a brief pulse, and the ring keeps filling until every effect is capped and it turns green. Letting go during the lime phase gives a heavy attack without the full bonus.

Turn the setting off to show the ring only while the effects above build, as in earlier versions - except that a charge without effects still shows the [auto-release marker](#auto-release-marker) from the threshold on, unless you turn that off too.

The threshold is read from the game for each charge, never hard-coded. The game decides light or heavy when you let go: once the weapon's heavy attack input has been held for its hold time (0.25 to 0.45 s depending on the weapon), a release is queued as a heavy attack. The charging action then starts the heavy swing at its own `chain_time`, which differs between weapons, marks and combo steps. A queued heavy waits for that moment for up to its buffer time (0.5 s), so:

* The threshold is the end of the heavy attack input's hold. On most weapons this is before the heavy swing can start, so the ring can turn lime or green shortly before the swing begins after you let go - the attack is the same as if you had held on.
* The game starts the hold timer when you press attack. In an attack chain that is often while the previous swing still runs, so part of the hold - or all of it - is done before the new charge even starts. The mod reads that timer from the game's input handling, so the threshold comes correspondingly earlier, or right at the start of the charge.
* Only if the action's `chain_time` (divided by the action's time scale, like the game does) comes more than the buffer time after the end of the hold, the threshold waits until releasing is within the buffer time of it. No current weapon needs this.

Melee attack speed buffs, such as Maniac with Martyrdom stacks, speed up the swings but not the charge. The game applies attack speed to the light and heavy swing actions, while the charging action keeps its normal speed (debug output shows `time scale 1.00`) and the hold is measured in real time. Neither the heavy attack threshold nor the charge-dependent effects move with attack speed; a faster swing only brings you to the next charge sooner.

The threshold runs entirely on your client's own windup timer, as no server stacks are involved, so `READY timing` does not apply to it: the lime phase starts at the same moment in both modes. If no threshold can be resolved for a charge, a charge without effects shows no ring, and a charge with effects shows the ring as with the setting off.

The effects always decide READY. The choice is made when you start charging: if any effect can stack during this charge, READY follows that effect, even while its first stack has not arrived yet - until then the ring waits in lime. Effects whose condition is not met when you start charging do not count, so a Relic Blade heavy attack charged without sprinting, or a Mechanicus Power Sword heavy attack with the special off, shows the heavy attack threshold alone.

With effects, the ring spans the expected charge up to the slowest effect's cap, and the lime phase starts at the threshold's share of it. In `Predicted` mode the ring fills at a steady pace all the way round; in `Server-confirmed` mode the part after the threshold steps as the stacks arrive from the server.

## Auto-release marker

A held heavy attack ends in one of two ways: you let go, or the weapon releases it on its own once you have held it long enough. The game counts an attack as fully charged only in the second case, and some blessings only work then - **Unstoppable Force** (Cleavers, Crowbar, Cruncher, Mace of the Righteous), for example, gives fully charged heavy attacks infinite cleave. With `Show auto-release clock marker` on (the default), the ring shows how long that still takes, without giving up READY:

* **READY** - the ring is fully green, as before, with its brief pulse.
* **Holding on** - all segments stay green except one white segment, drawn larger than the others so it stands out in a fight (twice their size by default, see `Auto-release marker size`), which starts at the top and travels clockwise like the hand of a clock. Each segment it leaves turns green and small again.
* **Automatic release** - the hand completes its turn as the weapon releases the attack, and the ring disappears with the charge.

With Thrust on a combat axe, for example, READY comes at 0.90 s and the weapon releases the attack on its own at 1.35 s, so the hand takes 0.45 s for its turn.

The time is read from the game for each charge, never hard-coded. After its hold time (see [Heavy attack threshold](#heavy-attack-threshold)) the weapon's heavy attack input waits for you to let go - for 1 s on most weapons and for longer on a few, such as 1.6 s on the Cruncher and on the Penitent Eviscerator's special attack, or 2.5 s on the Novitiate Blade - and once that window has passed, the game completes the input on its own. The mod reads when the game's input handling started that window, so a hold that began during the previous swing counts too. The hand moves with the game's own fixed-step clock rather than with your frame rate: at short intervals it can skip a segment between steps, but it always arrives on time.

* **Letting go ends it.** The marker disappears the moment you release. The green ring stays until the swing begins, as before, unless it was only shown for the marker.
* **READY timing.** In `Server-confirmed` mode READY can come about one ping later. The marker then starts there and still ends at the automatic release, so it moves a little faster instead of giving you extra time.
* **Late READY.** If less than 0.1 s is left at READY, for example with an effect that caps just before the automatic release, there is no marker.
* **Without charge-dependent effects** the marker starts at READY, the heavy attack threshold. This also works with `Show heavy attack threshold` off: the ring then stays hidden while you charge and only appears at the threshold, green with the marker.
* **`READY only`** shows the green ring and its marker as usual; only the charging before READY stays hidden.
* **Melee only.** The aiming ring has no auto-release marker; with Surgical it shows the [100 % critical chance marker](#100--critical-chance-marker) instead.
* **The charge's own time limit.** Every charge also has a time limit of its own, at least 2 s and always after the automatic release. It only matters if another input ended the heavy attack input during the charge without ending the charge itself. Since Darktide 1.14.0 the weapon then swings at that time limit, but the attack does not count as fully charged; before, the charge was cancelled. The marker has already ended in that case, because it follows the heavy attack input.

Turn `Show auto-release clock marker` off to keep the ring fully green after READY, exactly as in earlier versions.

## READY timing

All of these effects are granted by the server. A multiplayer client only sees each new stack after a network round trip, so reading the stacks alone would always show READY about one ping late. The `READY timing` setting chooses the source:

* **Predicted** (default) - READY follows your client's own windup timer, the same timer the server uses to grant the stacks. The mod reads the game's trigger counter rather than re-deriving the formula, so READY appears on the frame the stacks are capped. Releasing from that frame on gets the full bonus, because the server applies your release at the same point in the windup. Which effects count is still decided by the real stacks arriving from the server.
* **Server-confirmed** - READY waits until the stacks reported by the server reach their maximum. It is never early, but it is about one ping late and the fill steps as stacks arrive.

In solo play the server runs locally, so there is no network delay and both modes behave practically the same.

## Aiming blessings

With `Show aiming blessings` on (the default), the ring is also shown while you aim down sights with a ranged weapon that carries one of these blessings. The stacks build while you keep aiming and are lost when you fire or stop aiming, so the ring answers the same question as for melee: when has holding on paid off completely?

| Blessing | Weapons | Max stacks | Per stack | Interval T1 / T2 / T3 / T4 | Full after (T4) |
| --- | --- | --- | --- | --- | --- |
| Surgical | Boltguns, Heavy Stubbers (not the Twin-Linked Heavy Stubber), Kickback, Thugshot, Vigilant Autoguns | 10 | +10 % Critical Chance | 0.35 / 0.3 / 0.25 / 0.2 s | 2.0 s |
| Surgical | Bolt Pistols, Helbore Lasguns, Stakethrower, Stub Revolvers | 10 | +10 % Critical Chance | 0.45 / 0.4 / 0.35 / 0.3 s | 3.0 s |
| Surgical | Phosphor Blast Pistol | 10 | +10 % Critical Chance | 0.45 / 0.4 / 0.35 / 0.325 s | 3.25 s |
| Pinpointing Target | Galvanic Rifle | 5 | +1 / 1.5 / 2 / 2.5 % Strength | 0.4 s | 2.0 s |
| Pinpointing Target | Phosphor Blast Pistol | 5 | +1 / 2 / 3 / 4 % Strength | 0.4 s | 2.0 s |
| Pinpointing Target | Grenadier Gauntlet, Shotpistol & Shield | 5 | +5 / 6 / 7 / 8 % Strength | 0.4 s | 2.0 s |

Values are taken from the game's blessing definitions and kuli's guides; the mod itself reads the interval and the number of stacks of your blessing's tier from the game for each aim, so nothing is hard-coded per weapon.

| State | Ring |
| --- | --- |
| Aiming, stacks building | Amber segments fill clockwise from the top, reaching each stack exactly when the game grants it |
| With Surgical, before and at READY | One larger cyan segment marks the stack from which your next aimed shot is a certain critical hit (see [100 % critical chance marker](#100--critical-chance-marker)) |
| READY - every aiming blessing on the weapon is at its maximum | Fully green, with a brief pulse; it stays green while you keep aiming |
| Shot fired while still aiming | The ring starts over from empty, as the stacks do, and pulses again at the next READY |
| Stopped aiming, reloaded, switched weapons, staggered, pushed with the Shotpistol & Shield, downed | Hidden immediately |

* **Both blessings on one weapon** (Phosphor Blast Pistol): READY waits for the slower one. With a T4 Surgical and Pinpointing Target on the Phosphor Blast Pistol, Pinpointing Target is full after 2.0 s, but READY comes at 3.25 s.
* **Only the weapon in your hands counts.** Blessings of a holstered weapon are ignored, as the game ignores them too.
* **Melee charges come first.** If you start a melee charge while aiming, such as the Shotpistol & Shield's bash from a raised shield, the ring shows that charge until it ends. The push itself ends the aim and removes the stacks, so a new aim starts from empty.
* **Its own look.** The aiming ring has its own display mode, size, thickness, position, READY pulse and colors in the `Aiming indicator` settings group, so it can differ from the melee ring - for example larger, or in `READY only` mode while the melee ring shows its progress. By default it looks exactly like the melee ring. It has no heavy attack available or auto-release marker color, as aiming shows neither, but its own [critical chance marker](#100--critical-chance-marker) color and size.

`READY timing` does not apply to aiming. Unlike the melee effects, these blessings have no stack count that the server sends to your client: the game computes their stacks from how long you have been aiming since you started or last fired, using the same aim timer on your client and on the server. The ring follows that timer directly, so it is on time in both solo and multiplayer, with no network delay to wait for.

<details>
<summary>Buff templates (for modders)</summary>

Every weapon's blessing is a clone of one of two base buff templates in `base_weapon_trait_buff_templates.lua` and keeps its `start_func`, which the mod uses to recognise it:

| Blessing | Base template | Buff class | Steps |
| --- | --- | --- | --- |
| Surgical (`weapon_trait_bespoke_<weapon>_crit_chance_based_on_aim_time`) | `chance_based_on_aim_time` | `stepped_stat_buff` | `floor(time_lapsed / duration_per_stack)`, limited by `min_max_step_func` (0-10) |
| Pinpointing Target (`weapon_trait_bespoke_<weapon>_increases_power_while_aiming`) | `power_level_on_aim_time` | `proc_buff` with a lerped stat | `min(floor(time_lapsed / duration_per_step), num_steps_for_max_stat)` |
| Pinpointing Target, Grenadier Gauntlet (`weapon_trait_bespoke_ogryn_gauntlet_p1_windup_increases_power`) | clone of `chance_based_on_aim_time` with its own step functions | `stepped_stat_buff` | as Surgical, limited to 0-5 |

`time_lapsed` is `FixedFrame.get_latest_fixed_time()` minus the later of `alternate_fire_component.start_t` and `action_shoot_component.fire_last_t`, and only counts while `alternate_fire_component.is_active`. The interval and step count come from the blessing tier's trait override (`duration_per_stack`, or `duration_per_step` and `num_steps_for_max_stat`) and otherwise from the template. The mod scans your buffs once when an aim starts and then evaluates that formula on your own components each frame; it never calls a buff's step function or writes to a buff.

</details>

### 100 % critical chance marker

Surgical adds critical chance with every stack, but most builds already have some critical chance from their class, weapon, talents and curios, so they reach a guaranteed critical hit before all ten stacks. Stacks after that add nothing. With `Show 100% critical chance marker` on (the default), the aiming ring marks that point. Firing from the marker on gives the same certain critical hit as waiting for READY.

For example, with 40 % critical chance before Surgical, +10 % per stack and a 0.2 s interval:

| Surgical stacks | Aiming time | Critical chance |
| --- | ---: | ---: |
| 0/10 | 0.0 s | 40 % |
| 3/10 | 0.6 s | 70 % |
| 5/10 | 1.0 s | 90 % |
| 6/10 | 1.2 s | 100 % |
| 10/10 | 2.0 s | 100 % |

The marker sits 60 % of the way round the ring, so you can fire 0.8 s before READY without giving up any critical chance. READY itself does not change: it still waits for all blessings, including every Surgical stack.

* **How it looks.** On the segmented ring it is one larger segment (1.5 times the others by default, see `Critical chance marker size`) in the critical chance marker color, cyan by default. The fill has reached it when the segment just before it lights up. That never happens before the critical chance is 100 %, and at most one segment later. On the smooth ring it is a short tick across the band at its exact position. The marker stays on the green READY ring.
* **At the start of the ring** when you already have 100 % without any Surgical stack, or a buff guarantees your next ranged critical hit.
* **No marker before READY** means 100 % is not reached earlier: it is only reached with the last stack, or not at all. The marker is also hidden when a buff prevents critical hits, or when critical chance is converted into damage.
* **It moves with your buffs.** When a buff that adds critical chance starts, ends or changes its stacks while you aim, the marker moves earlier or later, or disappears.
* **Both blessings on one weapon:** the marker sits on the shared ring, which runs until the slower blessing is full.
* **`READY only`** keeps the ring hidden until READY, as before; the marker then shows on the READY ring.

What counts is the game's own critical chance for your next aimed shot:

* your class's base critical chance,
* all critical chance and ranged critical chance from talents, blessings, perks, curios and active buffs, as the game adds them up,
* and the critical chance modifier of the weapon's aimed shot, which differs between weapons. For example, it is +5 % on Bolters and +5 % to +25 % on Stub Revolvers, depending on the weapon's stats.

The total is capped at 100 % and reduced by critical chance converted into damage. The game then rounds it to whole percent, so a shot from 99.5 % on is always a critical hit. A total of exactly 99.5 % is counted as not reached: whether the game rounds it up depends on the order in which it adds your buffs.

The critical hit of an aimed shot is decided when the shot starts: when you click, or when you release the charge of a Helbore. Like the ring, the marker follows your client's own aim timer.

<details>
<summary>Calculation (for modders)</summary>

`ActionShoot.start` rolls the critical strike of every aimed shot that is not automatic fire, through `ActionWeaponBase._check_for_critical_strike`. It runs in the same fixed step after `PlayerUnitBuffExtension.fixed_update` has rebuilt the stat buffs, and before the shot writes `fire_last_t`, so Surgical counts with the formula above.

The chance is `CriticalStrike.chance`:

* `clamp(archetype.base_critical_strike_chance + critical_strike_chance + ranged_critical_strike_chance + chance_modifier, 0, 1)`,
* times `1 - critical_strike_chance_to_damage_convert`.

`CriticalStrike.is_critical_strike` rounds it with `math.round_with_precision(chance, 2)`, and `PseudoRandomDistribution.flip_coin` succeeds without a roll from 1 on. `prevent_critical_strike` gives 0, and `guaranteed_critical_strike` or `guaranteed_ranged_critical_strike` gives 1, in that order.

**Surgical's share.** Each fixed step, the mod reads `stat_buffs()` and takes out Surgical's share: its steps times its value per step. The value per step is read from the buff the way `Buff._calculate_stat_buffs` applies it, as the trait tier's `stat_buffs` value for each crit key of the template's conditional stats, 0.1 on every tier today. That leaves the uncapped chance without Surgical, so a total above 100 % is never distorted. The mod then tries each step from 0 to 10 with the formula above, and the first one from 0.995 + 1e-9 on is the marker's.

**The shot's modifier.** It comes from the built weapon handling template of the aimed shot action (`weapon_extension:_weapon_tweak_template("weapon_handling", ...)`), not from the template active while you idle in ADS. The aimed shot is found from the chain actions of the weapon's `aim` or `block_aiming` actions:

* an action of a `shoot*` kind,
* or the shot a `charge_ammo` action chains to (Helbore).

If several shots are found, the lowest modifier counts.

**One fixed step late.** In the fixed step in which you start aiming or fire, the aggregate still holds Surgical's steps from before. The marker keeps its position for that step.

**Hidden.** The marker is hidden when:

* the blessing's critical chance can vary per step,
* its own stack adds a step,
* a second blessing adds critical chance,
* or the shot or base chance cannot be read.

</details>

## Settings

`Charge indicator` group:

| Setting | Default | Range / options |
| --- | --- | --- |
| Display | Progress + READY | Progress + READY / READY only |
| READY timing | Predicted | Predicted / Server-confirmed |
| Show heavy attack threshold | On | Shows the ring from the start of every charge and marks the heavy attack threshold |
| Show auto-release clock marker | On | After READY, one segment travels around the green ring until the weapon would release the attack on its own (see [Auto-release marker](#auto-release-marker)) |
| Ring style | Segmented | Segmented / Smooth (see [Display](#display)) |
| Follow crosshair | On | Moves the ring with the crosshair as the game's camera sway shifts it while you charge and move; the offsets then count from the crosshair. With the game's `Camera Sway Intensity` at 0 % the crosshair, and so the ring, stays centred. Off keeps the ring at the screen centre |
| Ring size | 32 | 12-150 px radius at 1080p |
| Ring thickness | 3 | 1-10 px at 1080p: the size of each segment, or the width of the smooth ring |
| Horizontal offset | 0 | -960 to 960 px from the screen centre, or from the crosshair with `Follow crosshair` on |
| Vertical offset | 0 | -540 to 540 px from the screen centre, or from the crosshair with `Follow crosshair` on |
| READY pulse | On | Briefly enlarges the ring segments, or thickens the smooth ring, at READY and when the lime phase starts |
| Unfilled segment color | RGB `70, 82, 86`, alpha `80` (faint grey) | Any color and opacity |
| Charging progress color | RGB `240, 190, 90`, alpha `235` (amber) | Any color and opacity |
| Heavy attack available color | RGB `233, 255, 90`, alpha `229` (lime) | Any color and opacity, shown while the effects build after the heavy attack threshold |
| READY color | RGB `120, 225, 140`, alpha `255` (green) | Any color and opacity |
| READY pulse color | RGB `120, 225, 140`, alpha `255` (same as READY) | Any color and opacity, shown only during the READY pulse |
| Auto-release marker color | RGB `255, 255, 255`, alpha `255` (white) | Any color and opacity, used for the one segment, or the smooth ring's tick, of the auto-release marker |
| Auto-release marker size | 2.0 | 1.0-4.0 times the ring thickness; 1 draws the marker as large as the other segments, or as long as the smooth ring is wide |

`Aiming indicator` group, for the ring shown while aiming down sights (see [Aiming blessings](#aiming-blessings)):

| Setting | Default | Range / options |
| --- | --- | --- |
| Show aiming blessings | On | Shows the ring while aiming with Surgical or Pinpointing Target |
| Display | Progress + READY | Progress + READY / READY only |
| Show 100% critical chance marker | On | While aiming with Surgical, marks the point from which your critical chance is 100 % (see [100 % critical chance marker](#100--critical-chance-marker)) |
| Ring style | Segmented | Segmented / Smooth, as for the melee ring |
| Follow crosshair | On | Moves the ring with the crosshair - the point your shots go to - as weapon sway, recoil and camera sway move it; the offsets then count from the crosshair. Like the game's crosshair, it does not follow the weapon model's own bobbing and kick animations, so the sights can drift slightly around it. Off keeps it at the screen centre |
| Ring size, Ring thickness, Horizontal offset, Vertical offset | 32, 3, 0, 0 | As for the melee ring |
| READY pulse | On | Briefly enlarges the ring segments, or thickens the smooth ring, at READY |
| Unfilled segment color, Aiming progress color, READY color, READY pulse color | As for the melee ring | Any color and opacity |
| Critical chance marker color | RGB `64, 224, 255`, alpha `255` (cyan) | Any color and opacity, used for the marker's segment, or the smooth ring's tick |
| Critical chance marker size | 1.5 | 1.0-4.0 times the ring thickness; 1 draws the marker as large as the other segments, or as long as the smooth ring is wide |

The two rings are set independently; changing one never changes the other.

`Miscellaneous` group (`Sonstiges` in German), for settings that apply to both rings:

| Setting | Default | Range / options |
| --- | --- | --- |
| Debug output | Off | Writes charge and aim state transitions, and with the critical chance marker the game's own critical chance at each aimed shot, to the game's log file (see [Debug output](#debug-output)) |

The ring scales with your resolution like the game's own crosshair and ignores the HUD scale option. Disabling the mod through the standard mod toggle hides the ring and stops all tracking.

### Colors

Each ring state has its own color picker with an alpha channel, so color and opacity are set per state, separately for the melee and the aiming ring. Alpha runs from 0 (invisible) to 255 (fully opaque); by default the unfilled segments are faint (80), the charging (235) and heavy attack available (229) segments nearly opaque, and READY and both markers fully opaque (255).

`READY pulse color` is used only while the existing READY pulse runs, the 0.25-second enlargement of the segments when READY is first reached; the ring then switches to `READY color` for as long as you keep charging. With `READY pulse` off, the ring turns to `READY color` immediately and the pulse color is never shown. Because the pulse color defaults to the READY color, the pulse only changes the segment size unless you pick a different color. The pulse at the start of the lime phase keeps `Heavy attack available color`.

`Auto-release marker color` paints the single segment of the [auto-release marker](#auto-release-marker) that travels around the READY ring, also while the READY pulse runs. Its size is `Auto-release marker size` times `Ring thickness`, twice the other segments by default. With `Show auto-release clock marker` off it is never shown.

`Critical chance marker color` paints the one segment of the [100 % critical chance marker](#100--critical-chance-marker) on the aiming ring, before READY and on the READY ring, also while the READY pulse runs. Its size is `Critical chance marker size` times `Ring thickness`, 1.5 times the other segments by default. With `Show 100% critical chance marker` off it is never shown.

With `Ring style` set to `Smooth` the same colors fill the band instead of the segments: the filled part in the charging, heavy attack available, READY or READY pulse color, the rest of the circle in the unfilled color, and each marker's tick, as wide as the band and its marker size times as long, in its marker color.

Color changes apply immediately, without reloading. Resetting a color setting restores the default listed above.

**Updating from 1.0.0:** the separate `Opacity` setting has been replaced by the alpha of the colors. On the first start after the update, your old `Opacity` value is applied once to the alpha of every color - at 50 %, for example, the defaults become 40, 117, 114, 127 and 127 - so the ring looks exactly as before. After that the old setting is removed, and you adjust each color's alpha directly.

### Debug output

With `Debug output` enabled, every windup writes its transitions to the game's log file, which makes it easy to check what the mod detects for a given weapon and build without filling your chat. The log files are in `%APPDATA%\Fatshark\Darktide\console_logs`; the lines are written as DMF info messages, `[MOD][PerfectThrust][INFO] [Perfect Thrust] ...`, so they also follow DMF's own logging settings:

```text
[Perfect Thrust] windup action_melee_start_left: first trigger 0.40s, step 0.25s, effects: <child buff> 0/3
[Perfect Thrust] heavy threshold 0.35s (heavy_attack hold 0.35s, held 0.00s, chain 0.40s, time scale 1.00, buffer 0.50s), expected READY 0.90s
[Perfect Thrust] heavy attack available after 0.35s
[Perfect Thrust] <child buff> confirmed at 1/3 after 0.47s (1 triggers)
[Perfect Thrust] READY after 0.90s (3 triggers, predicted): <child buff> 2/3
[Perfect Thrust] end (released) after 1.20s, 4 triggers, ready=true: <child buff> 3/3
```

With `Show heavy attack threshold` off, the `heavy threshold` and `heavy attack available` lines are missing. A windup without any relevant effect logs a single `no charge-dependent effect` line, or, with the setting on, tracks the heavy attack threshold alone:

```text
[Perfect Thrust] windup action_melee_start_left: regular heavy, threshold 0.35s (heavy_attack hold 0.35s, held 0.00s, chain 0.40s, time scale 1.00, buffer 0.50s)
[Perfect Thrust] READY after 0.35s (regular heavy)
[Perfect Thrust] end (new_interrupting_action) after 0.55s, ready=true (regular heavy)
```

`held` is how much of the heavy attack input's hold was already done when the charge started - above 0 in attack chains where you pressed during the previous swing. It shows `released` when you had already let go before the charge started, typically a quick tap during the previous swing that turns into a light attack right away, and `?` when the game's input handling could not be read; in both cases the hold is counted from the start of the charge. If no heavy attack threshold can be resolved for a windup, it logs `no charge-dependent effect, no heavy attack threshold`. An effect left out because its condition is not met logs `<child buff> skipped: its condition is not met in this windup` before the windup line. In the first example above, the predicted READY lands before the third stack has arrived from the server - that gap is the network delay Predicted mode removes.

With `Show auto-release clock marker` on, a charge also logs when the game is expected to release it on its own, counted from the start of the charge, and what the game actually did:

```text
[Perfect Thrust] heavy_attack auto-completes at 1.35s (window 1.00s)
[Perfect Thrust] READY after 0.90s (3 triggers, predicted): <child buff> 2/3
[Perfect Thrust] auto-release marker from 0.90s to 1.37s (0.46s)
[Perfect Thrust] end (new_interrupting_action) after 1.37s, 4 triggers, ready=true: <child buff> 3/3
[Perfect Thrust] input auto-completed=true at 1.38s, predicted 1.37s (+0.02s), next sweep
```

The first line is predicted at the start of the charge from the hold time. From READY on, the marker uses the moment the hold actually ended, which the game rounds up to its next fixed step of about 0.02 s, here 1.37 s instead of 1.35 s. `input auto-completed` is the flag the game hands to the following action, `next`; a swing with `true` counts as fully charged, and a release before the automatic one shows `false` with a negative offset. The game completes the input on the first fixed step after the window, so `true` is expected within a fixed step or two (about 0.02 to 0.04 s) of the prediction. A charge whose heavy attack input does not complete on its own, or was already released when the charge started, logs `auto-complete not predicted for <input>` instead. At READY the marker logs `skipped` with the time left when less than 0.1 s remains, and `auto-release marker ended after ...` when you let go before the automatic release. Charges that keep blocking while they wind up - the shield weapons and the Novitiate Blade - write no `input auto-completed` line, as the mod does not hook their end; their end is logged as `action ended`.

Aiming with `Show aiming blessings` on writes `ADS` lines. The times count from the start of the aim or the last shot, whichever is later; `10 x 0.2s` is the step count and interval of your blessing's tier:

```text
[Perfect Thrust] ADS slot_secondary: expected READY 2.00s, blessings: weapon_trait_bespoke_bolter_p1_crit_chance_based_on_aim_time 10 x 0.2s
[Perfect Thrust] READY after 2.00s (ADS): weapon_trait_bespoke_bolter_p1_crit_chance_based_on_aim_time 10/10
[Perfect Thrust] ADS shot after 2.63s, ready=true: weapon_trait_bespoke_bolter_p1_crit_chance_based_on_aim_time 10/10
[Perfect Thrust] ADS end (left ADS) after 0.87s, 1 shots, ready=false: weapon_trait_bespoke_bolter_p1_crit_chance_based_on_aim_time 4/10
```

With Surgical and `Show 100% critical chance marker` on, `ADS crit` lines add the marker. The first line shows what the aim resolved: Surgical's critical chance per stack, the aimed shot action and its modifier, and your class's base chance. The next line appears whenever the marker's stack changes, with the stats behind it. `crit` is the total critical chance stat, including Surgical's share at the current stacks, which the mod takes out. Then, at every aimed shot, the game's own chance at the moment it rolls:

```text
[Perfect Thrust] ADS crit: weapon_trait_bespoke_bolter_p1_crit_chance_based_on_aim_time +0.100 per step, shot action_shoot_zoomed handling +0.050, base 0.100
[Perfect Thrust] ADS 100% crit reached from 6/10 steps (1.20s): base 0.100, crit 0.250 (Surgical 0.000 at 0/10), ranged 0.000, handling +0.050, convert 0.00
[Perfect Thrust] ADS crit roll (action_shoot_zoomed) at 7/10 steps: game chance 1.0000, rounded 1.00, crit=true; marker from 6/10 (reached)
```

The roll line is written only with `Debug output` on. The first time it is turned on, the mod starts observing the game's shot actions, and it keeps doing so until the game restarts. Fire one stack before the marker and the rounded chance stays below 1.00; from the marker on it is 1.00. Instead of `reached`, the marker line can say:

* `only at READY from 10/10 steps` (100 % comes with the last stack; the stats follow),
* `unreachable, 0.950 at 10/10 steps` (the highest chance it reaches; the stats follow),
* `guaranteed by a keyword`, `prevented by a keyword` or `stats unavailable`, with no stack or stats.

`ADS 100% crit marker unavailable` means the aim shows no marker, followed by the reason.

An aim with a weapon that has no aiming blessing logs a single `ADS slot_secondary: no aiming blessing` line. The end reason is `left ADS`, `ADS restarted` (a new aim began before the previous end was seen, for example while a Shotpistol & Shield bash held the ring), `weapon switched`, `player unit changed`, `spectating` (the aim, or a melee charge, was still open when you started watching a teammate after dying) or `timing unavailable` (the aim's start or last shot time could not be read; not expected with the current game). A blessing whose interval or step count cannot be read logs `<buff> skipped: its interval or step count could not be resolved`.

## Limitations

* **Predicted mode assumes every trigger after the first stack grants another one.** That holds for all effects listed above while their condition stays true. The mod notices only when the weapon special turns off; if another condition is lost mid-charge - for example you stop sprinting during a sprint heavy - Predicted mode can show READY before that effect is actually capped. Use `Server-confirmed` if this matters to you.
* **Conditions are checked when you start charging, and again only when the weapon special turns off.** If another condition is lost before the effect's first stack - for example you stop sprinting right after starting a Relic Blade sprint heavy - READY does not come for that charge: the ring waits in lime (or stays hidden with `Show heavy attack threshold` off) instead of turning green at the heavy attack threshold.
* **Very high ping.** Effects are counted once their first stack has arrived. Above roughly 250-500 ms, a second effect's first stack may not have arrived yet when another effect is capped, which can make a predicted READY early.
* **With `Show heavy attack threshold` off, the ring of a charge with effects appears about one ping after the heavy threshold**, in both modes, because an effect is only shown once its first stack has arrived from the server. Its fill is already correct when it appears.
* **The hold timer comes from game internals.** The mod reads the heavy attack input's hold timer from the game's input handling. If a game update changes it, the mod counts the hold from the start of the charge instead, which is never early but can make the threshold late in attack chains; debug output then shows `held ?`. The auto-release marker reads the same input handling; if it cannot, there is simply no marker. Conditions the game checks for a few heavy attacks themselves, such as the weapon special still being active or not aiming with the shield shotpistol, are not evaluated.
* **The rings follow the crosshair, not the weapon model.** With `Follow crosshair` on, each ring follows the game's crosshair - your aim point, which camera sway, weapon sway and recoil move on screen - not the bobbing and kick animations of the weapon model, so the sights can drift slightly around the aiming ring.
* **"Fully charged" effects are shown by the marker, not by READY.** Effects that need an attack held until the weapon releases it on its own, such as the Unstoppable Force blessing, do not build stacks, so READY does not mean the attack counts as fully charged for them. The [auto-release marker](#auto-release-marker) shows when that release comes.
* **Only effects that stack from the windup trigger are detected.** An effect that builds while charging in some other way, or has no child buff with a stack limit, is not recognised. At most four effects are tracked per charge.
* **Ranged charging is not covered.** Plasma guns, force staves and other charged ranged weapons use a separate charge mechanic that the game's own crosshair already displays. Of the ranged blessings, only Surgical and Pinpointing Target, which build stacks over aim time, are tracked.
* **The Grenadier Gauntlet keeps its stacks briefly after a shot.** Its Pinpointing Target holds the stacks from before the shot for 0.8 s, so the grenade in flight keeps them, and then continues as if it had restarted at the shot. The ring restarts at the shot, which is when the stacks for the next shot start building; READY comes at the same moment as the game's maximum.
* **The 100 % critical chance marker is a prediction from your client.** It uses the buffs your client knows about at that moment. Buffs that the server grants or removes reach your client about one ping later, and a timed buff that has run out keeps counting until its removal arrives, so after such a change the marker can be briefly early or late. In solo play there is no such delay.
    * **Weapons Specialist** (Veteran): once you fire, the server drops the ranged critical chance bonus, but your client keeps counting it. So the marker can be early after the first shot.
    * **True Aim** (Psyker): the guaranteed critical hit is used up by a shot, but the client only learns of that late. After an aimed shot uses it, the marker therefore stops trusting the guarantee until it has gone, even if you stop aiming and aim again. A shot fired without aiming is not seen. If you aim right after such a shot, the marker can stay at the start of the ring for about one ping.
    * **Not shown:** random critical hits, such as Leadbelcher procs with **Good Shootin'** (Ogryn). Neither are effects the game decides only while the shot is fired.
* **The critical chance marker updates once per game step** (about every 19 ms). In the step in which you start aiming or fire, it keeps its previous position, as the game's buff totals for that step were added up before.
* **Pinpointing Target pauses during a shot's own start.** On the server its stacks freeze from the start of a shot until the shot fires, which on most weapons is the same moment. The ring keeps counting during that short gap and restarts when the shot fires.
* **The smooth style borrows a game resource.** The filled part of a smooth ring is drawn with the game's own radial bar material, the one the weapon charge counters use, through the HUD's drawing mask, so it keeps your exact colors. The first time a ring is set to `Smooth`, the mod loads that material's small HUD package and keeps it loaded; until it has loaded, and if a game update ever removes the material, the ring is drawn segmented. The drawing mask is shared by everything on screen: another mod drawing masked text where the band is could show through it, and another mod writing to the mask close around the ring could make the ring's fill color appear there.
* **No Custom HUD integration.** Position the ring with the offset settings.
* The mod reads a few internal fields of the game's weapon actions and buffs. A game update that renames them disables the ring until the mod is updated; it does not affect gameplay.

## Credits & Sources

Blessing, talent and weapon names and values are taken from the excellent guides by [kuli](https://steamcommunity.com/id/kulii):

* [\[1.14.x\] Melee Weapon Blessings & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3286161222)
* [\[1.14.x\] Ogryn Talents & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3094034467)
* [\[1.14.x\] Ranged Weapon Blessings & Mechanics](https://steamcommunity.com/sharedfiles/filedetails/?id=3293278399)

Tracking of the aiming blessings was requested by [Rymdkapsel](https://next.nexusmods.com/profile/Rymdkapsel) on [Nexus Mods](https://www.nexusmods.com/warhammer40kdarktide/mods/1402?tab=posts), and the 100 % critical chance marker by [BallisticBullet](https://next.nexusmods.com/profile/BallisticBullet).

In this section the variables of the enemies are explained. In [this section](Controls#inserting-and-modifying-enemies) is explained, how you can spawn enemies and how you get to the dialog to edit the variables.

# Gear, Spiker, Jumper and Tutorial Ball

All three enemies and the inoensive Tutorial Ball have the same variables:

### Movement

The Movement string determines, how the enemy moves around. It simply consists of a sequence of concatenated letters, whereby each letter represents a movement step of the enemy.

Following table command letters are valid:

| Letter | Action |
|--------|--------|
| `f` | The enemy moves one step forward |
| `l` | Rotate left by 90° |
| `r` | Rotate right by 90° |
| `j` | Causes a normal forward jump (two blocks long) |
| `u` | A jump without moving forward |
| `d` | The enemy will perform a long jump (three blocks long) |
| `h` | A high jump |
| `w` | Stop for a small period of time |

All letters in the Movement strings are sequentially executed _(make auto evolution for them…)_. Whenever the Movement string is completely processed, the whole procedure starts over again beginning with the first letter in the string. To give an example: a simple Movement string reads

```
ffrjr
```

An enemy with this movement string will firstly move two block forward continued by a rotation to the right. It is followed by a normal jump and another right rotation. After that, the enemy will move two steps forward again, and so on. Note that this movement will take place on a square with an edge length of three blocks.

### Move index

The Move index indicates the letter of the Movement string, which is first to be executed when the level starts. The first letter is indexed by `0`, the second by `1` and so on. In the aforementioned example Movement string `ffrjr` a Move index of `2` e.g. causes, that the enemy starts with the rotation to the right, followed by a jump, another rotation to the right and two steps forward.

### Speed

The Speed variable determines the velocity of the enemy. You can set it to any value between 0 and infinity, but we recommend not to exaggerate with the values of the Speed variable.

### Interaction

Sometimes in _Cubosphere_ it is necessary, to kill an enemy with a laser, while it is sometimes important, that an enemy is not vulnerable to lasers. In order to give the level designer the control over the interaction between enemy and hazards initiated by special blocks, we have introduced the Interaction string. Similar to the Movement string, the interaction with the environment is deffned by the letters the Interaction string. You can concatenate the letters listed below. Hereby, the order of appearance is not important. When one of the following letters is not a part of the Interaction string, the enemy can pass the hazard without interacting.

| Letter | Property |
|--------|----------|
| `b` | The enemy cracks breaking blocks, when moving over them |
| `p` | Static and piercing spikes can do harm to the enemy |
| `i` | The enemy slides on icy surfaces |
| `l` | Lasers can kill the enemy |
| `s` | When moving over a switch, the enemy toggles it |
| `t` | The enemy if catapulted by trampolines |

For example the Interaction string

```
pst
```

causes following behavior:

* The enemy can cross breaking blocks and lasers.
* It is able to turn around on an icy surface.
* However, when colliding with a spike, the enemy is killed.
* Furthermore, it will use trampolines and is able to toggle switches.

# Hunter and Random Walker

These enemies do not have a Movement string, since their movement is au-
tomatically determined. You can change the following settings:

### Speed

Same as [other one](#speed).

### Interaction

See [other one](#interaction). However, these enemies avoid danger. When the interaction is set to `l` for instance, neither the Hunter nor the Random Walker will move through the deadly laser rays.

### Tied to Plane

By setting this flag, you can ensure that the enemy will stay on its current plane. Thus, it is impossible for the Hunter/Random Walker to roll upwards or downwards around free edges.
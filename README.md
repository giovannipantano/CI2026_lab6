# Wumpus World with z3: logic finds the danger, an LCS learns the strategy

Computational Intelligence · Politecnico di Torino · Giovanni Pantano

## 🎥 Video presentation

**[Watch the video on Google Drive](https://drive.google.com/file/d/1L5PbWMpfrGEx-3cxJUaKHXupKozeLToI/view?usp=sharing)**

The video presents the solution and how it differs from lab 5.

## The problem

Same game as lab 5: an agent in a 4×4 cave must grab the gold and climb out from square (1,1). It only perceives its own square (`breeze` next to a pit, `stench` next to the Wumpus, `glitter` on the gold, plus `bump` and `scream`).

| Event | Reward |
|---|---|
| climb out with the gold | +1000 |
| die (pit or Wumpus) | −1000 |
| every action | −1 |
| shoot the arrow | −10 |

The difference: **every game is played on a new random cave** (Wumpus and gold on random squares, a pit on each square with probability 0.2). The cave of lab 5 (Wumpus at (1,3), gold at (2,3), pits at (3,1), (3,3), (4,4)) is used only as a test.

## From lab 5 to this lab

In lab 5 the LCS learned a route through **one** cave: its rules were tied to positions (`IF x2 y1 facing_north breeze no_gold THEN fwd`), so moving the gold meant training again. Here the goal is an agent that plays **any** cave.

| | Lab 5 | This lab |
|---|---|---|
| Caves | always the lab 5 cave | a new random cave every game |
| Dangers | learned by dying there | proven by z3 from breezes and stenches |
| Messages | sensors + position (`x2`, `y1`, `facing_north`) | the situation (`can_explore`, `can_shoot`, …) |
| Rules choose | one action (`fwd`, `turn_l`, `grab`) | a goal (`explore`, `home`, `risk`, `shoot`, `grab`, `climb`) |
| Exploration | random rules + optimism | optimism only |
| What is learned | a route through one cave | a strategy for any cave |

Unchanged from lab 5: the game and its score, covering, the auction and the bucket brigade.

## The solution

[`wumpus_z3_lcs.ipynb`](wumpus_z3_lcs.ipynb): the agent has two parts with two different jobs.

```
sensors ──tell──▶ z3 knowledge base ──ask──▶ messages ──▶ LCS auction ──▶ goal ──▶ actions
```

### 1. The z3 knowledge base: what is true

Two Boolean variables per square: `P[c]` (a pit in c) and `W[c]` (the Wumpus in c). Each new square adds its facts:

```python
Not(P[c]), Not(W[c])                               # I am alive here
Or([P[n] for n in neighbours(c)]) == breeze        # breeze <=> a pit next to me
Or([W[n] for n in neighbours(c)]) == stench        # stench <=> the Wumpus next to me
PbEq([(w, 1) for w in W.values()], 1)              # exactly one Wumpus (added once)
```

A missed shot adds `Not(W)` along the arrow's line; a scream drops the Wumpus facts. Questions use `push`/`pop`, as in the professor's `z3-wumpus_test.py`:

- **possible** X: add `X` → `sat`
- **proven** X: add `Not(X)` → `unsat`

A square is **safe** if a pit and the Wumpus are both impossible, **deadly** if one of them is proven, **unknown** otherwise. The same facts always give the same answer, so answers are cached across games.

### 2. Messages and goals

z3's answer becomes 7 messages, exactly one per feature: `has_gold`/`no_gold`, `glitter`/`no_glitter`, `at_start`/`away`, `can_explore`/`no_explore`, `can_risk`/`no_risk`, `can_shoot`/`no_shot`, `explored_half`/`explored_little`.

A rule chooses a **goal**, which is carried out to the end with a BFS over known squares:

| Goal | Carried out until… |
|---|---|
| `explore` | a new safe square |
| `risk` | a new unknown square |
| `home` | back in (1,1) |
| `shoot` | the arrow is fired at the proven Wumpus (same row or column) |
| `grab`, `climb` | one action |

### 3. The LCS: what to do

| Component | Here |
|---|---|
| Performance | rules whose condition is in the messages **and whose goal is possible now** bid `c · specificity · strength` (c = 0.2); the highest bid wins |
| Reinforcement | Holland's **bucket brigade**: the winner pays its bid to the previous winner, pays a 5% tax, then receives the reward of its goal; bids are never negative |
| Discovery | **covering**: a possible goal with no rule gets a new one, with an optimistic strength of 1000 |

### Why these changes

My first attempt was lab 5's system on random caves. Each change comes from a failure:

- **Goals, not single actions:** with single actions the agent learned to bump into walls, since a bump costs only 1 point.
- **Only possible goals:** otherwise a rule that does nothing wins, and the game never ends.
- **Bids never negative:** a rule that leads to death would pass its debt back to the good rules.
- **No random rules:** random exploration made the agent learn "climb out at once"; the optimistic initial strength explores enough.
- **Tax 0.05:** slightly better than no tax; with 0.1 training sometimes collapses to "climb out at once".

## Results

Trained for 3000 games on random caves, then tested with learning off on 500 new random caves. The baseline is 6 hand-written rules that use the same messages and goals, tested on the same 500 caves.

| | Lab 5 LCS | Hand-written rules | This lab's LCS |
|---|---|---|---|
| Lab 5 cave | 986 (trained there) | 977 | **938** (never seen in training) |
| 500 new caves, mean score | cannot play them | 251 | **260** |
| Gold found | – | 131 / 500 | **142 / 500** |
| Deaths | – | 0 | 0 |

- It learned to **shoot** the Wumpus when z3 has proven its position, to open new safe squares, and when a risk is worth taking.
- **No deaths:** z3 never lets it walk into a proven hazard.
- Many random caves **cannot be solved safely** (gold in a pit, or walled in by pits): climbing out without the gold is then the right choice, for both agents.
- **Limit:** it often goes back home after every new square. Each detour costs a few points, too small for the bucket brigade to tell apart from rewards of ±1000. That's why it scores 938 in the lab 5 cave, against 986 for lab 5's route.
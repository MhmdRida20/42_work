_This project has been created as part of the 42 curriculum by mrida._

# Fly-in

## Description

Fly-in routes a fleet of drones through a network of zones, from a
start zone to an end zone, in as few simulation turns as possible.

The map describes the zones, their coordinates and their types, and
the connections between them. Each zone holds a limited number of
drones (`max_drones`), each connection lets a limited number of drones
through per turn (`max_link_capacity`), and the zone type sets the cost
of entering it:

| Type | Cost to enter | Notes |
|---|---|---|
| `normal` | 1 turn | the default |
| `priority` | 1 turn | preferred when two routes arrive at the same time |
| `restricted` | 2 turns | the drone spends the first turn on the connection |
| `blocked` | never entered | |

The start and end zones hold any number of drones.

The program reads the map, plans one route per drone, plays the routes
turn by turn under the movement rules, and prints one line per turn
with every move of that turn:

```
D1-corridorA D3-hub-roof1
D1-tunnelB D2-corridorA D3-roof1
...
```

`D<id>-<zone>` means the drone entered that zone; `D<id>-<connection>`
means it is flying along that connection toward a restricted zone.
Drones that don't move are not listed.

The real goal is the number of turns, not the length of one path:
with many drones and small capacities, the shortest path is a queue.
The planner has to spread the drones over several routes and make
some of them wait at the right moment.

## Instructions

Requires **Python 3.10 or later**.

```sh
make install                    # install flake8, mypy and pygame-ce
make run                        # solve maps/example.map
make run MAP=maps/hard/03_ultimate_challenge.txt
make visual MAP=maps/example.map    # the same run, then a replay window
make debug MAP=maps/example.map     # run it under pdb
make lint                       # flake8 + mypy with the subject's flags
make lint-strict                # flake8 + mypy --strict
make clean                      # remove caches and __pycache__
```

Without make: `python3 main.py <map> [--visual]`.

If `make install` stops with *externally-managed-environment* (recent
Debian and Ubuntu), install in a virtual environment first:

```sh
python3 -m venv .venv && . .venv/bin/activate && make install
```

**Output.** On a terminal, the run is shown with colors and the state
of every busy zone after each turn, then a summary. When the output is
piped or redirected (`python3 main.py map.txt > out.txt`), only the
movement lines are printed, exactly in the format above.

**Errors.** A wrong map stops the program with one line that gives the
line number and the cause, and the exit code 1, for example
`error: line 4: connection references unknown zone: 'z'`. The same goes
for a missing file, a map with no path from the start to the end, or
`--visual` without a screen or without pygame-ce. Ctrl+C stops with
exit code 130.

### Map format

```
# a comment
nb_drones: 5
start_hub: hub 0 0 [color=green]
end_hub: goal 10 10 [color=yellow]
hub: roof1 3 4 [zone=restricted color=red]
hub: corridorA 4 3 [zone=priority max_drones=2]
connection: hub-roof1
connection: roof1-goal
connection: hub-corridorA [max_link_capacity=2]
connection: corridorA-goal
```

`nb_drones` comes first. Zone tags (`zone`, `color`, `max_drones`) and
the connection tag (`max_link_capacity`) are optional, in any order;
capacities default to 1. Zone names can't contain dashes, and `a-b`
and `b-a` are the same connection.

## Algorithm choices and implementation strategy

### Space-time planning

The planner (`pathfinding/space_time.py`) searches over **states**
`(zone, turn)`, not just zones. A drone in zone Z at turn t can:

- **wait**: go to `(Z, t + 1)`, if Z still has room at turn t + 1;
- **move** to a neighbour N: go to `(N, t + cost of N)`, if the
  connection and N have room on every turn of the move.

Drones are planned one at a time, in id order. Each drone searches for
its earliest arrival around what the earlier drones have already
booked, then books its own route in a **reservation table**: how many
drones use each zone and each connection on each turn. The next drone
plans around those bookings.

This one mechanism covers what the subject asks for:

- **Several paths:** a drone takes another route as soon as that route
  arrives sooner.
- **Strategic waiting:** waiting is a move like any other.
- **No conflicts:** no drone books a place that is already taken.
- **No deadlock:** each route is complete before the next drone
  plans, and waiting in the start zone (no capacity limit) is always
  possible.
- **Turn costs:** a restricted zone advances the clock by 2.

### The search

- **Distances.** One backward Dijkstra from the end zone gives the
  fewest turns from every zone to the end, ignoring the other drones.
  It also finds the zones that can't reach the end at all; the
  search never enters them.
- **Order.** The search is an A\*: a binary heap (`heapq`) ordered by
  `turn + distance to the end`, the best arrival a state can still
  reach. The first time the end zone is taken from the heap, that is
  the drone's earliest arrival.
- **Ties.** Among routes arriving on the same turn, the planner prefers
  the least crowded one (see the second pass), then the least effort:
  waiting costs 0, entering a priority zone 1, any other zone 2. So
  priority zones win ties, and a drone never moves without a reason.
- **Second pass.** The first plan shows where the drones crowded. The
  whole plan is made again, this time avoiding those zones when that
  costs no time, and the better of the two plans is kept.
- **Window.** A drone can't arrive sooner than the drone planned before
  it, so the search doesn't start from departure turns that are too
  early to matter.

### Simulation

The simulator (`simulation/simulator.py`) plays the routes and enforces
every rule again on its own:

- drones leaving a zone free their place in the same turn;
- a drone flying into a restricted zone holds its place there from
  take-off and must land on the next turn;
- ties are broken by drone id.

It never trusts the plan: a move that would break a rule is not made,
and the drone stays where it is; if even that is impossible, the run
stops with an error. It never prints an illegal turn.

### Results

| Map | Target | Turns |
|---|---:|---:|
| easy 1 / 2 / 3 | 6 / 8 / 6 | 4 / 4 / 4 |
| medium 1 / 2 / 3 | 12 / 15 / 12 | 8 / 15 / 7 |
| hard 1 / 2 / 3 | 30 / 35 / 45 | 13 / 16 / 26 |
| Challenger | 45 | **43** |

Each official map is planned in under half a second. The planner is a
heuristic, not a proof of optimality. On 1331 random solvable maps,
compared with an exact solver, it found the optimal number of turns on
1327 (99.7 %) and was never more than one turn off.

### Complexity

With V zones, E connections, n drones, T turns in total and W the
search window:

- one drone's search: at most W·V states and W·(V + E) heap pushes,
  so O(W·(V + E)·log(W·(V + E)));
- planning: n searches, twice (two passes);
- simulation: O(n·T), each turn looks at every drone;
- memory: O(n·T) for the routes, a waiting turn being one entry.

Routes are planned once, before the run; nothing is recalculated
during the simulation. The map `maps/edge_1000_drones.map` (1000
drones) runs in about 3.5 s.

### Object-oriented design

- `Zone` is an abstract class with one subclass per zone type, built by
  a `ZoneFactory` from the map's `zone=` tag.
- `PathFinder` is an abstract strategy. `SpaceTimeFinder` is the
  planner used. `BFSFlowFinder`, the project's first strategy, finds
  one shortest path by number of connections and sends every drone
  along it; it ignores turn costs and capacity over time, which is why
  it was replaced.
- `Visualizer` is an abstract class for anything that shows a run;
  `VisualizerGroup` (Composite) lets the terminal view and the window
  follow the same run while the simulator talks to only one visualizer.
- `FlyIn` (`main.py`) is the program: it reads the command line and
  runs parse → plan → simulate → show.
- No graph library is used: BFS, Dijkstra and the space-time search are
  written by hand.

```
main.py            the FlyIn program
models/            Zone types, Connection, Network, Drone
parsing/           the map parser and the error classes
pathfinding/       PathFinder, SpaceTimeFinder, BFSFlowFinder
simulation/        Scheduler (hands out routes), Simulator (turn engine)
visualization/     terminal view, replay window and their helpers
maps/              the official maps and edge-case maps
```

## Visual representation

### Terminal

Before the run, the terminal lists the zones (type, capacity, cost) and
the connections. After each movement line comes one line of **zone
states**:

```
D1-corridorA D3-hub-roof1
    turn 1 | hub 3 waiting | corridorA 1/2: D1 | D3 to roof1 via hub-roof1 | goal 0/5 delivered
```

Zone names are printed in their map color. The movement lines show what
moved; the state lines show what didn't and why: a full zone (`1/1`),
a drone halfway to a restricted zone, the queue still in the start. At
the end, a summary gives the secondary metrics: turns, drones moved per
turn, average turns per drone and total path cost.

### Replay window (`--visual`)

`make visual` (or `python3 main.py <map> --visual`) prints the same
output, then opens a pygame-ce window that replays the run:

- each **zone** is a ring in its map color; its outline shows the type
  (double with a `P` for priority, dashed with a `2` for restricted,
  crossed out for blocked), and grey dots show its places;
- each **drone** is a small quadcopter with its id; it glides from zone
  to zone, stops halfway along the connection on the first turn of a
  restricted move, and is dimmed with still blades when it waits;
- a **connection** used during a turn glows and shows `load/capacity`,
  and a white ring marks a place reserved by a drone still flying in;
- the **top bar** shows the turn, the speed and a progress line; the
  **bottom bar** shows the turn's movement line and the keys;
- hovering over a zone or a drone shows its details, and the end of the
  replay shows the summary.

| Key | Action |
|---|---|
| Space | play / pause |
| Left / Right | previous / next turn |
| Up / Down | faster / slower (×0.25 to ×8) |
| Home / End | first / last turn |
| R | restart |
| N | show / hide zone names |
| L | show / hide the legend |
| Q or Esc | quit |

The window makes visible what the lines only imply: drones spreading
over several routes, a drone waiting because the next zone is full, the
two-turn flight into a restricted zone, and the connections working at
full capacity. Pausing and stepping turn by turn lets you check any
line of the output against the picture.

## Resources

- E. W. Dijkstra, *A note on two problems in connexion with graphs*,
  Numerische Mathematik 1, 1959.
- P. E. Hart, N. J. Nilsson, B. Raphael, *A Formal Basis for the
  Heuristic Determination of Minimum Cost Paths*, IEEE Transactions on
  Systems Science and Cybernetics, 1968 (A\*).
- M. Erdmann, T. Lozano-Pérez, *On Multiple Moving Objects*,
  Algorithmica, 1987 (prioritized planning: one agent at a time).
- D. Silver, *Cooperative Pathfinding*, AIIDE 2005 (space-time A\* and
  reservation tables).
- R. Stern et al., *Multi-Agent Pathfinding: Definitions, Variants,
  and Benchmarks*, SoCS 2019.
- L. McMurchie, C. Ebeling, *PathFinder: A Negotiation-Based
  Performance-Driven Router for FPGAs*, 1995 (the idea behind the
  second pass: re-plan away from congestion).
- Python documentation: [`heapq`](https://docs.python.org/3/library/heapq.html),
  [`abc`](https://docs.python.org/3/library/abc.html),
  [`argparse`](https://docs.python.org/3/library/argparse.html).
- [pygame-ce documentation](https://pyga.me/docs/),
  [mypy documentation](https://mypy.readthedocs.io/),
  [PEP 257](https://peps.python.org/pep-0257/) (docstrings).

### AI usage

AI was used throughout the project as a
programming assistant:

- **Design and research:** comparing approaches (shortest paths shared
  by all drones, min-cost flow, space-time planning) on the official
  maps and on random maps, which led to the space-time planner, and
  explaining the algorithms and the theory behind them.
- **Code:** AI wrote the first version of the models, the parser and
  the simulator, and most of the replay window at my request.
  I typed other parts myself from its explanations and made
  the design decisions.
- **Checking:** AI wrote a local test suite (not submitted, as the
  subject asks) and checked changes against the subject's rules.

I reviewed the AI-written code so that I can explain and modify every
part of it.

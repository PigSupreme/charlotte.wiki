## Board Lattice Coordinates
Nodes/spaces labels are (i,j), with the following conventions:
* Top-left node is (0,0); an EXIT node.
* The (0,1) direction is straight down.
* The (1,0) direction is down-right; (0,0), (1,0), (2,0), ..., (11,0) are on a straight line.
* Bottom-left = (0,7), Top-right = (12,-6), Bottom-right = (12,1)
* This makes the vector maths much easier; trust @PigSupreme on this.

## Board space types/tags: FLOOR, EXIT, PASSAGE, WALL [these are graph nodes]
- FLOOR: Ordinary space; walkable by CHARACTER tokens
- EXIT: For GATE tokens; masked Princess wins by ending on an EXIT with an open GATE
- PASSAGE: For DOOR tokens; adjacent to other PASSAGE spaces if the DOOR is open
-- Walkable by character tokens even if DOOR is closed
- WALL: Impassible (with exceptions); tokens may not end a MOVE here

## Token types: GATE, DOOR, LIGHT, CHARACTER
- Usually attached to (occupying) a single board space
- Tokens of the same type generally cannot occupy the same space
- Have at least one of these actions: MOVE, SWAP
-- SWAP: exchanges spaces with a token of the same type
-- MOVE: travels along edges (with possible restrictions)
- Other actions dependent on type

### GATE token
- Two states: open/closed
- May occupy EXIT spaces only (unblocked exits have open GATE)
- May SWAP with a GATE of opposite state (open/closed)

### DOOR token
- Two states: open/closed
- May occupy PASSAGE spaces only ("empty" spaces have open DOOR)
- May SWAP with a DOOR of opposite state (open/closed)

### LIGHT token
- Two states: on/off
- State is a function of turn number (lights eventually turn off)
- May occupy WALL spaces only
- May SWAP with a LIGHT of opposite state (on/off)
- If on, reveals any CHARACTER in an adjacent FLOOR or PASSAGE space

### CHARACTER token
- Two states: masked/revealed
- Can have the Princess flag
- May occupy FLOOR or PASSAGE spaces without another CHARACTER token
- May MOVE between adjacent FLOOR and/or PASSAGE spaces, up to 3 nodes by default
- By default, may not SWAP
- If Princess and masked, may also MOVE to an EXIT with an open GATE
- If it is not the Princess turn, may occupy another CHARACTER space [game ends]
- Reveals any CHARACTER in an adjacent FLOOR or PASSAGE space

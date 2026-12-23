# RoboGomoku

**Two simulated robot arms play gomoku with real-size Go stones. Each side has its own language model, which chooses the move and says a line about it.**

![Two robot arms take turns placing Go stones until black has five in a row](media/match_preview.webp)

Black is Qwen3.8 27B, white is Qwen3 4B. Black wins on move 9. The preview shows moves 1–2 and 7–9; [download the whole game (720p MP4, 3 MB)](media/match.mp4?raw=true).

**[GR00T N1.7](https://github.com/NVIDIA/Isaac-GR00T) is now trained to move the arms.** It has placed all 17 stones of a full game without a retry, with a program helping over the last 3 cm. Without that help it placed 3 of 16 stones in a test. The film shows an earlier game, from before GR00T was trained, when a program still moved the arms.

The film runs at 2× simulation time. The simulation is paused while a model thinks, and those pauses are not shown. The arm maker's marks are painted over.

This repository holds the design and the film. The source code is not included.

<details>
<summary>What the on-screen text says</summary>

| On screen | Meaning |
|---|---|
| 小黑 / 小白 | Black / White |
| 手臂：程式控制 | Arms: program-controlled |
| 相機讀到的棋盤 | The board as the camera reads it |
| 可以選的 5 格 | The 5 cells on offer (yellow dots) |
| 預定落點（還沒放） | Chosen cell, stone not placed yet (red ring) |
| 小黑 連成五顆，獲勝！ | Black has five in a row and wins! |

What the models say, in the box of each side:

| Move | Line | Meaning |
|---|---|---|
| 1, black | 我直接佔中，這盤我贏定了！ | Straight to the centre. This game is mine! |
| 2, white | 我佔中央，穩住陣腳 | I take the centre and hold steady |
| 7, black | 我衝到底，你擋不住！ | I'm going all the way, you can't stop me! |
| 8, white | 我穩住中線，防對方擴張 | I hold the middle line and keep you from spreading |
| 9, black | 我這下五連直接贏，爽！ | Five in a row, I win. Sweet! |

The caption at the bottom ("第 7 手 小黑：連成四顆，兩頭都空": move 7, black, four in a row with both ends open) is written by the program after the move. It is not the model's reason.

</details>

## Architecture

```mermaid
flowchart TB
    cam["Top camera<br/>finds the stones"] --> ref["Referee program<br/>rules, 5 cells, winner"]
    ref -->|board and 5 cells| llm["Language model<br/>one per side"]
    llm -->|one cell, one line| arm["GR00T N1.7<br/>picks and places"]
    arm --> sim["Isaac Sim"]
    sim --> cam
```

One move goes like this:

1. **Look.** A camera above the table finds the stones with plain image processing. One camera is enough to locate them, because the height of the board and the thickness of a stone are known.
2. **Offer.** The program lists 5 empty cells: the one or two it rates best, mixed with weaker ones, in random order. The model gets no ranking and no reasons.
3. **Choose.** The model whose turn it is reads the board as text, picks one of the 5 cells and writes one short line.
4. **Move.** GR00T picks up the next stone from the tray and places it. A program helps over the last 3 cm, and inverse kinematics turns the hand positions into joint motion.
5. **Check.** The camera reads the whole board again. If it does not match the expected position, the arm tries again, up to 5 times in total: GR00T gets the first 3 tries, then a program takes over. Then the referee looks for five in a row.

| Part | Done by | Approach |
|---|---|---|
| Finding stones, reading the board | Program | Colour and size of each blob in one overhead image |
| Listing the 5 cells | Program | A small gomoku scorer |
| Choosing the cell, writing the line | Language model | [Qwen](https://github.com/QwenLM) and Nemotron, self-hosted; Claude Opus and Gemini as cloud services |
| Picking up and placing the stone | GR00T N1.7 | Fine-tuned on demonstrations, see below |
| Centring the hand at the end, closing the fingers | Program | Uses the stone's position from the top camera |
| Joint motion | Program | Damped least squares inverse kinematics, 120 times a second |
| Rules, checking each move, retries | Program | Plain rules, compared with what the camera reads |
| Captions in the film | Program | Drawn afterwards from the game's event log |
| Physics and images | Simulator | [NVIDIA Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/6.0.1/index.html) 6.0.1 |

The referee keeps the rules and refuses any cell that is not on the list, so the language model cannot make an illegal move. If a model gives no usable answer twice in a row, the program picks one of the 5 cells at random and the caption says so.

## GR00T: how it learned to place the stones

GR00T only moves the arms. The camera, the referee and the language models work the same with or without it.

```mermaid
flowchart TB
    rec["Program-controlled arm<br/>random boards"] --> filt["Filter<br/>keeps clean placements"]
    filt --> data["608 demonstrations<br/>two views, hand, commands"]
    data --> ft["Fine-tuning<br/>GR00T N1.7"]
    ft --> test["Test in Isaac Sim<br/>16 of 16, with help"]
```

1. **Record.** A program-controlled arm places stones on random boards. Ten times a second, a front view, a wrist view, the hand position, the finger opening and the command are saved.
2. **Filter.** A demonstration is kept only if the stone lands flat within 5 mm of its cell and no other stone moves more than 2 mm.
3. **Mark.** Both views get a green circle around the stone to pick up and a red circle on the target cell, so GR00T only has to learn the movement, not the game. The top camera supplies the stone's position.
4. **Fine-tune.** Only the action part of GR00T is trained; its vision and language parts stay unchanged. The training runs for 6000 steps.

### How GR00T and the program share one move

```mermaid
sequenceDiagram
    participant G as GR00T N1.7
    participant P as Program
    Note over P: Finds the stone, circles it<br/>and the target cell
    P->>G: two camera views
    Note over G: Moves the hand<br/>to the stone
    Note over P: At the same time:<br/>helps centre on the stone
    Note over G: Decides when to grip
    G->>P: grip now
    Note over P: Lowers the hand, closes<br/>the fingers (about 0.8 s)
    P->>G: hands back control
    Note over G: Lifts the stone, moves it<br/>to the cell, lowers it
    Note over P: At the same time:<br/>helps centre on the cell
    Note over G: Decides when to let go
    Note over P: Moves the hand away,<br/>checks the board
```

The program's two centring steps happen while GR00T is moving the arm. They start once the hand is low and within 3 cm of the stone or the cell, and the pull towards the centre gets stronger the lower the hand is.

GR00T and the program work in a loop of 0.4 seconds. GR00T gets the two views, the hand position, the finger opening and the distance to both circles, and predicts the next 16 hand positions, 1.6 seconds of motion. The arm follows the first 4, corrected if the hand is close, and then GR00T looks again. It is not told about the corrections; it carries on from what it sees. The program also keeps the wrist pointing down.

### Tests

A test counts a stone as placed if it lands flat within 10 mm of its cell without pushing another stone 5 mm or more.

| Version | Demonstrations | Program's help | Placed |
|---|---|---|---|
| First | 221 | No | 0 of 16 |
| Second | 608 | No | 3 of 16, 5.2 to 7.7 mm off |
| Second | 608 | Yes | 16 of 16, at most 2.1 mm off |

The last two rows use the same model on the same 16 boards, so the difference between them is the program's help. Without it, 8 stones were never picked up, 4 landed more than 10 mm off and 1 did not lie flat. The help had already been tuned on 8 of these 16 boards.

The first version is not a like-for-like comparison: it was tested on other boards and did not get the distance to both circles.

## Results

| Game | Black | White | Moves | Winner | Largest placement error | Retries |
|---|---|---|---|---|---|---|
| 1 | Qwen3.8 27B | Qwen3.8 27B | 35 | Black | 3.8 mm | 0 |
| 2 | Qwen3.8 27B, thinking | Qwen3 4B | 11 | Black | 2.1 mm | 0 |
| 3 (film above) | Qwen3.8 27B, thinking | Qwen3 4B | 9 | Black | 2.7 mm | 0 |
| 4 | Qwen3.8 27B, thinking | Nemotron 3.5 Lightning 30B, thinking | 23 | Black | 2.2 mm | 0 |
| 5 | Claude Opus 5.6, thinking | Gemini 4 Neon, thinking | 54 | Draw | not measured | 0 |
| 6 (GR00T) | Qwen3.8 27B, thinking | Nemotron 3.5 Lightning 30B, thinking | 17 | Black | 8.8 mm | 0 |

A program moved the arms in games 1 to 5, before GR00T was trained. GR00T moved them in game 6, with the program's help.

The grid lines are 40 mm apart and a stone is 22 mm across. Errors are measured against the simulator after the game; game 5 stopped before that step.

Game 1 used an easier setup: the program ranked its best cells and gave its reasons, and the model picked from those. Games 2 to 6 use the 5 mixed cells described above.

One or two games are too few to say that one model plays better than another. The conditions were not equal either: black always moves first, Qwen3.8 27B could think for up to 1500 tokens a move, Nemotron for up to 4000, and Qwen3 4B did not think at all. In game 5 both models ran at high thinking effort.

In game 4, white overlooked a cell it had to block on move 22, and black won on the next move.

Game 5 ended when the stones ran out: each side has 27. By then neither side had more than two stones in any line that could still become five. Neither missed a win or a cell it had to block. White's moves 50 and 54 were not its own: the model ran past its 140-second limit twice in a row, so the program picked one of the 5 cells at random.

In game 6 GR00T placed every stone, and the program never had to take over a whole move. The largest error was on move 11: the right cell, but 8.8 mm off, more than in the 16-board test. The program lowered the hand before every grip, by 9.5 mm on average and 14.0 mm at most. Its centring corrections averaged 3.9 mm and reached 19.7 mm. This was the second start: in the first, GR00T's first 5 tries failed, so the run was stopped and the step that lowers the hand before gripping was added.

## Limits

- Simulation only.
- GR00T needs the program's help over the last 3 cm, and it has played only one full game.
- The positions of the board, the camera and the arm bases are given.
- The simulator's true stone positions are used for two things: scoring afterwards and filtering the training demonstrations. They never steer the arms.
- The 5 cells always include the program's best one or two, so the model chooses a move but does not search for one.
- A model's line does not always match its move. On move 2 white says it takes the centre, but it plays two cells to the side.

## Next

- A film of the game GR00T played
- GR00T places the stones without the program's help

## Credits

Built by Jordan Tseng, after [RoboPoly](https://github.com/JORDAN0615/robopoly), where two mobile robots play Monopoly.

Isaac Sim, GR00T and Nemotron are NVIDIA technologies; Qwen is an open-weight model family. Other third-party components belong to their respective owners.

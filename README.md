# RoboGomoku

**Two simulated robot arms play gomoku with real-size Go stones. Each side has its own language model, which chooses the move and says a line about it. You can also [take black yourself](#play-against-it) and play against one.**

![Two robot arms take turns placing Go stones until white has five in a row](media/match_preview.webp)

Black is Qwen3.8 27B, white is DeepSeek V4.1 Flash, and both think before they choose. White wins on move 10, after black overlooks the cell it had to block. The preview shows moves 1–2 and 8–10; [download the whole game (720p MP4, 3 MB)](media/match.mp4?raw=true).

**[GR00T N1.7](https://github.com/NVIDIA/Isaac-GR00T) moves the arms in this film, with a program helping over the last 3 cm.** Together they have placed all 48 stones of three full games without a retry. Without that help GR00T placed 3 of 16 stones in a test.

The film runs at 2× simulation time. The simulation is paused while a language model thinks or GR00T works out its next motion, and those pauses are not shown. The arm maker's marks are painted over.

This repository holds the design and the films. The source code is not included.

<details>
<summary>What the on-screen text says</summary>

| On screen | Meaning |
|---|---|
| 小黑 / 小白 | Black / White |
| 手臂：GR00T N1.7（最後幾公分由程式幫忙對準） | Arms: GR00T N1.7 (a program helps with alignment over the last few centimetres) |
| 相機讀到的棋盤 | The board as the camera reads it |
| 可以選的 5 格 | The 5 cells on offer (yellow dots) |
| 預定落點（還沒放） | Chosen cell, stone not placed yet (red ring) |
| 漏看了關鍵的一格 | Overlooked the key cell |
| 小白 連成五顆，獲勝！ | White has five in a row and wins! |

What the models say, in the box of each side:

| Move | Line | Meaning |
|---|---|---|
| 1, black | 我就是要佔中心，誰擋誰死！ | I'm taking the centre, and nobody gets in my way! |
| 2, white | 我先佔斜線要衝，穩住中路再伺機反制。 | I take the key diagonal, hold the middle and wait to strike back |
| 8, white | 我先逼你擋一手，順便搶回節奏。 | I force you to block and take back the initiative |
| 9, black | 我擋你斜線，順便逼你分心！ | I block your diagonal and distract you too! |
| 10, white | 我直接連成五子，先贏下這局。 | Five in a row, this game is mine |

The caption at the bottom ("第 8 手 小白：連成四顆": move 8, white, four in a row) is written by the program after the move. It is not the model's reason.

</details>

## Play against it

![A person clicks cells on a web page, two robot arms place the stones, and black gets five in a row](media/human_preview.webp)

A person plays black against DeepSeek V4.1 Flash. Click an empty cell on the web page and one arm places your black stone; DeepSeek answers and the other arm places a white one. The person won this game on move 35. The preview shows moves 1–2 and 33–35; [download the whole game (MP4, 6 MB)](media/human_vs_deepseek.mp4?raw=true).

- **The person may click any empty cell.** DeepSeek picks from 5 cells, as in the other games, and thinks before it answers. It starts thinking while the arm is still placing the black stone.
- **A program moved both arms in this game, not GR00T.** The arms carry a different gripper from the one GR00T was trained with. Every stone after the first was placed on the first try.
- **The first stone took three tries.** The game started in an experimental mode in which another robot model moves the arm part of the way. That failed twice on move 1, a program placed the stone on the third try, and the mode was switched off after move 2. The film starts at the third try. The coloured mats under the stones belong to that mode.

The film runs at 4× simulation time, and waiting for the person or for DeepSeek is cut out. The board and text on the right are redrawn from the game's log to look like the web page; the mouse pointer is drawn too, at the cell that was clicked. The makers' marks on the arms and grippers are painted over.

<details>
<summary>What the on-screen text says</summary>

| On screen | Meaning |
|---|---|
| 跟 DeepSeek 下五子棋 | Play gomoku against DeepSeek |
| 黑棋是人，在網頁上點一格就下。 | Black is a person, who clicks a cell on the web page to play. |
| 輪到你，點一格 | Your turn, click a cell |
| 手臂正在幫你放棋子 | The arm is placing your stone |
| 手臂正在放 DeepSeek 的棋子 | The arm is placing DeepSeek's stone |
| 你贏了！ | You win! |
| 4 倍速，等待的時間已剪掉 | 4× speed, waiting time cut out |

The lines under the board are DeepSeek's own, one per move. Three of them:

| Move | Line | Meaning |
|---|---|---|
| 2 | 我先貼住對方，穩住中路。 | I'll stay close to you and hold the middle |
| 24 | 我先堵住對方的四連，別讓他成五。 | I block the four in a row so it can't become five |
| 34 | 先堵一端，順手連我的棋子，冷靜撐住。 | I block one end, link up my own stones and stay calm |

</details>

## Architecture

```mermaid
flowchart TB
    cam["Top camera<br/>finds the stones"] --> ref["Referee program<br/>rules, 5 cells, winner"]
    ref -->|board and 5 cells| llm["Language model<br/>one per side"]
    llm -->|one cell, one line| arm["GR00T N1.7<br/>10 hand positions a second"]
    arm -->|where the hand should go| prog["Program<br/>corrects them near the stone,<br/>turns them into joint motion"]
    prog -->|one target at a time| sim["Isaac Sim<br/>two arms, board, stones"]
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
| Choosing the cell, writing the line | Language model | [Qwen](https://github.com/QwenLM), Nemotron and DeepSeek, self-hosted; Claude Opus and Gemini as cloud services |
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
3. **Mark.** Both views get a green circle around the stone to pick up and a red circle on the target cell, so GR00T only has to learn the movement, not the game. The top camera supplies the stone's position. The written instruction is the same every time: "Pick up the stone in the green circle and place it on the red circle."
4. **Fine-tune.** Only the action part of GR00T is trained; its vision and language parts stay unchanged. The training runs for 6000 steps.

### How GR00T and the program share one move

GR00T never drives the joints itself. It proposes hand positions, the program corrects them, and the arm only ever receives one target. That is why the two do not pull against each other.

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

GR00T and the program work in a loop of 0.4 seconds. GR00T gets the two views, the hand position, the finger opening and the distance to both circles, and predicts the next 16 hand positions, 1.6 seconds of motion. The arm follows the first 4, corrected if the hand is close, and then GR00T looks again. While the program closes the fingers, GR00T is not asked, and the rest of its last plan is dropped. It is not told about the corrections; it carries on from what it sees. The program also keeps the wrist pointing down.

An answer from GR00T takes about 0.3 seconds: 0.29 at the median and 0.45 at most over the 261 requests of game 7. The simulation stands still during that time, so the arm continues from exactly where it was.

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
| 3 | Qwen3.8 27B, thinking | Qwen3 4B | 9 | Black | 2.7 mm | 0 |
| 4 | Qwen3.8 27B, thinking | Nemotron 3.5 Lightning 30B, thinking | 23 | Black | 2.2 mm | 0 |
| 5 | Claude Opus 5.6, thinking | Gemini 4 Neon, thinking | 54 | Draw | not measured | 0 |
| 6 (GR00T) | Qwen3.8 27B, thinking | Nemotron 3.5 Lightning 30B, thinking | 17 | Black | 8.8 mm | 0 |
| 7 (GR00T) | Qwen3.8 27B, thinking | Nemotron 3.5 Lightning 30B, thinking | 21 | Black | 6.1 mm | 0 |
| 8 (GR00T, first film) | Qwen3.8 27B, thinking | DeepSeek V4.1 Flash, thinking | 10 | White | 8.9 mm | 0 |
| 9 (second film) | A person | DeepSeek V4.1 Flash, thinking | 35 | Black | not measured | 2 |

A program moved the arms in games 1 to 5, before GR00T was trained. GR00T moved them in games 6 to 8, with the program's help. In game 9 a program moved them again, apart from the experimental mode in its first two moves.

The grid lines are 40 mm apart and a stone is 22 mm across. Errors are measured against the simulator after the game; game 5 stopped before that step, and game 9 did not include it.

Game 1 used an easier setup: the program ranked its best cells and gave its reasons, and the model picked from those. Games 2 to 9 use the 5 mixed cells described above, except that the person in game 9 could play anywhere.

So few games are not enough to say that one model plays better than another. The conditions were not equal either: black always moves first, Qwen3.8 27B could think for up to 1500 tokens a move (750 in game 8), Nemotron for up to 4000, DeepSeek had 6000 for thinking and answer together, and Qwen3 4B did not think at all. In game 5 both models ran at high thinking effort.

In game 4, white overlooked a cell it had to block on move 22, and black won on the next move.

Game 5 ended when the stones ran out: each side has 27. By then neither side had more than two stones in any line that could still become five. Neither missed a win or a cell it had to block. White's moves 50 and 54 were not its own: the model ran past its 140-second limit twice in a row, so the program picked one of the 5 cells at random.

In game 8, white's move 8 made four in a row that black could still stop at G1. G1 was one of black's 5 cells, but black played G6 and white won. Black's thinking limit had been halved for this game, which may have played a part: asked about the same position 8 more times with each limit, Qwen blocked 5 times with the halved one and 7 times with the full one.

In games 6 to 8 GR00T placed all 48 stones, and the program never had to take over a whole move. Every stone landed on the right cell, but up to 8.9 mm off centre, more than in the 16-board test. The program lowered the hand before every grip, by 9 to 10 mm on average and 15.7 mm at most. Its centring corrections averaged about 4 mm and reached 21.5 mm. Game 6 was the second start: in the first, GR00T's first 5 tries failed, so the run was stopped and the step that lowers the hand before gripping was added.

Two more games were stopped by hand between games 7 and 8, after 6 and 13 stones, and are not in the table. GR00T placed those 19 stones without a retry too. In the second one neither model was allowed to think: black gave no usable answer on move 5, so the program picked a cell at random, and white overlooked a key cell on move 10.

## Limits

- Simulation only.
- GR00T needs the program's help over the last 3 cm, and it has played only three full games.
- The simulation waits about 0.3 seconds for GR00T after every 0.4 seconds of motion. A real arm would have to stop each time, or GR00T would have to plan while the arm moves. That is not built yet.
- The positions of the board, the camera and the arm bases are given.
- The simulator's true stone positions are used for two things: scoring afterwards and filtering the training demonstrations. They never steer the arms.
- The 5 cells always include the program's best one or two, so the model chooses a move but does not search for one.
- A model's line does not always match its move. On move 9 of the first film black says it blocks the diagonal, but its stone is not on that diagonal.

## Next

- GR00T places the stones without the program's help
- GR00T plans while the arm is moving

## Credits

Built by Jordan Tseng, after [RoboPoly](https://github.com/JORDAN0615/robopoly), where two mobile robots play Monopoly.

Isaac Sim, GR00T and Nemotron are NVIDIA technologies; Qwen and DeepSeek are open-weight model families. Other third-party components belong to their respective owners.

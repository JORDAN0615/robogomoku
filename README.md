# RoboGomoku

**Two simulated robot arms play gomoku with real-size Go stones. Each side has its own language model, which chooses the move and says a line about it.**

![Two robot arms take turns placing Go stones until black has five in a row](media/match_preview.webp)

Black is Qwen3.8 27B, white is Qwen3 4B. Black wins on move 9. The preview shows moves 1–2 and 7–9; [download the whole game (720p MP4, 3 MB)](media/match.mp4?raw=true).

**The arms in this film are driven by a program, not by a learned model.** Teaching [GR00T N1.7](https://github.com/NVIDIA/Isaac-GR00T) to place the stones is still in progress, and it has not placed one successfully yet.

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
    llm -->|one cell, one line| arm["Arm controller<br/>pick and place"]
    arm --> sim["Isaac Sim"]
    sim --> cam
```

One move goes like this:

1. **Look.** A camera above the table finds the stones with plain image processing. One camera is enough to locate them, because the height of the board and the thickness of a stone are known.
2. **Offer.** The program lists 5 empty cells: the one or two it rates best, mixed with weaker ones, in random order. The model gets no ranking and no reasons.
3. **Choose.** The model whose turn it is reads the board as text, picks one of the 5 cells and writes one short line.
4. **Move.** The arm picks up the next stone from its tray and places it. A fixed routine sets the path, and inverse kinematics turns it into joint motion.
5. **Check.** The camera reads the whole board again. If it does not match the expected position, the arm tries again, up to 5 times in total. Then the referee looks for five in a row.

| Part | Done by | Approach |
|---|---|---|
| Finding stones, reading the board | Program | Colour and size of each blob in one overhead image |
| Listing the 5 cells | Program | A small gomoku scorer |
| Choosing the cell, writing the line | Language model | [Qwen](https://github.com/QwenLM) and Nemotron, self-hosted; Claude Opus and Gemini as cloud services |
| Moving the arm | Program | Damped least squares inverse kinematics, 120 times a second |
| Rules, checking each move, retries | Program | Plain rules, compared with what the camera reads |
| Captions in the film | Program | Drawn afterwards from the game's event log |
| Physics and images | Simulator | [NVIDIA Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/6.0.1/index.html) 6.0.1 |

The referee keeps the rules and refuses any cell that is not on the list, so the language model cannot make an illegal move. If a model gives no usable answer twice in a row, the program picks one of the 5 cells at random and the caption says so.

## GR00T: learning to place the stones (in progress)

GR00T is meant to replace the arm controller only. The camera, the referee and the language models stay as they are.

```mermaid
flowchart TB
    rec["Program-controlled arm<br/>random boards"] --> filt["Filter<br/>keeps clean placements"]
    filt --> data["221 demonstrations<br/>two views, hand, commands"]
    data --> ft["Fine-tuning<br/>GR00T N1.7"]
    ft --> test["Test in Isaac Sim<br/>0 of 16 so far"]
```

1. **Record.** The program-controlled arm places stones on random boards. Ten times a second, a front view, a wrist view, the hand position, the finger opening and the command are saved.
2. **Filter.** A demonstration is kept only if the stone lands flat within 5 mm of its cell and no other stone moves more than 2 mm.
3. **Mark.** Both views get a green circle around the stone to pick up and a red circle on the target cell, so GR00T only has to learn the movement, not the game. The top camera supplies the stone's position.
4. **Fine-tune.** Only the action part of GR00T is trained; its vision and language parts stay unchanged. The first run used 221 demonstrations and 6000 steps.
5. **Run.** From the two views, the hand position and the finger opening, the model predicts the next 16 hand positions, 1.6 seconds of motion. The arm follows the first few, then the model looks again. A program keeps the wrist pointing down and smooths the path.
6. **Test.** A stone counts if it lands flat within 10 mm of its cell without pushing another stone 5 mm or more. The first version has placed 0 of 16 in three tests (10, 2 and 4 tries). In the first test it moved one stone, which ended up 105 mm from its cell, and never picked up the other nine.

## Results

| Game | Black | White | Moves | Winner | Largest placement error | Retries |
|---|---|---|---|---|---|---|
| 1 | Qwen3.8 27B | Qwen3.8 27B | 35 | Black | 3.8 mm | 0 |
| 2 | Qwen3.8 27B, thinking | Qwen3 4B | 11 | Black | 2.1 mm | 0 |
| 3 (film above) | Qwen3.8 27B, thinking | Qwen3 4B | 9 | Black | 2.7 mm | 0 |
| 4 | Qwen3.8 27B, thinking | Nemotron 3.5 Lightning 30B, thinking | 23 | Black | 2.2 mm | 0 |
| 5 | Claude Opus 5.6, thinking | Gemini 4 Neon, thinking | 54 | Draw | not measured | 0 |

The grid lines are 40 mm apart and a stone is 22 mm across. Errors are measured against the simulator after the game; game 5 stopped before that step.

Game 1 used an easier setup: the program ranked its best cells and gave its reasons, and the model picked from those. Games 2 to 5 use the 5 mixed cells described above.

One or two games are too few to say that one model plays better than another. The conditions were not equal either: black always moves first, Qwen3.8 27B could think for up to 1500 tokens a move, Nemotron for up to 4000, and Qwen3 4B did not think at all. In game 5 both models ran at high thinking effort.

In game 4, white overlooked a cell it had to block on move 22, and black won on the next move.

Game 5 ended when the stones ran out: each side has 27. By then neither side had more than two stones in any line that could still become five. Neither missed a win or a cell it had to block. White's moves 50 and 54 were not its own: the model ran past its 140-second limit twice in a row, so the program picked one of the 5 cells at random.

## Limits

- Simulation only.
- The arms are program-controlled in every game so far.
- The positions of the board, the camera and the arm bases are given.
- The simulator's true stone positions are used for two things: scoring afterwards and filtering the training demonstrations. They never steer the arms.
- The 5 cells always include the program's best one or two, so the model chooses a move but does not search for one.
- A model's line does not always match its move. On move 2 white says it takes the centre, but it plays two cells to the side.

## Next

- GR00T places a single stone reliably
- GR00T places the stones in a full game

## Credits

Built by Jordan Tseng, after [RoboPoly](https://github.com/JORDAN0615/robopoly), where two mobile robots play Monopoly.

Isaac Sim, GR00T and Nemotron are NVIDIA technologies; Qwen is an open-weight model family. Other third-party components belong to their respective owners.

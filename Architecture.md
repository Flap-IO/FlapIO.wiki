# Architecture

```
Bird + Pipe  ->  FlappyBirdGame  ->  FlappyBirdEnv (Gymnasium)  ->  PPO agent
                                                                 ->  Supervised agent
```

## Game (`game/`)

- `bird.py`: gravity, flap impulse, collision rectangle, floor/ceiling check.
- `pipe.py`: a top and bottom pipe with a random gap, moves left, collision, off-screen check.
- `flappy_game.py`: `FlappyBirdGame` with `reset(seed)`, `update()` (one frame), `render()`, `close()`. Exposes `bird`, `pipes`, `score`, `game_over`. Headless by default; the window is created lazily on the first `render()`.

## Environment (`env/flappy_env.py`)

`FlappyBirdEnv` follows the Gymnasium API:

- `reset(seed) -> (obs, info)`
- `step(action) -> (obs, reward, terminated, truncated, info)`

**Observation** (4 floats, scaled to -1..1):

1. bird height
2. bird velocity
3. horizontal distance to the next pipe
4. height of the gap centre

**Actions**: `0` do nothing, `1` flap.

**Reward**: `+0.1` per surviving frame, `+5` for passing a pipe, `-10` on crash. Episodes are truncated at 5000 steps.

All constants come from `settings.py`, so the game and environment cannot disagree.

## Agents

- **PPO**: `agent/` package, `train.py`, `predict.py`.
- **Supervised**: `supervised_learning.py`. See [[Supervised Learning]].
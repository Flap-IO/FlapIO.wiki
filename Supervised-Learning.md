# Supervised Learning (Behaviour Cloning)

A baseline to compare against PPO. File: `supervised_learning.py`.

## Idea

Instead of learning from rewards, the model learns from **labelled examples**: for each game state, what would a good player do?

## Pipeline

1. **Teacher**: a simple rule flaps when the bird is below the gap centre (plus a margin) and not already rising.
2. **Data collection**: the teacher plays; we store `(observation, teacher action)`. 3% random actions are mixed in while playing so the data includes recovery situations. Labels always stay the teacher's choice.
3. **Training**: an MLP classifier (scikit-learn, hidden layers 32 x 32). Flap frames are rare, so they are oversampled to balance the classes. An 80/20 split reports validation accuracy and flap recall.
4. **DAgger rounds**: the trained model plays, the teacher relabels the visited states, the data is merged and the model is retrained. This fights *compounding error*, the main weakness of plain behaviour cloning.

## Commands

```bash
python supervised_learning.py train --samples 60000 --dagger 3
python supervised_learning.py evaluate --episodes 10
python supervised_learning.py play
```

Options: `--samples`, `--dagger`, `--noise`, `--episodes`, `--model`.

Outputs: `models/supervised_flapio.joblib` and `data/expert_data.npz` (both git-ignored).

## Smoke test

In a headless test, the trained model reached the evaluation step limit (about 32 pipes) on every one of 8 seeded episodes. Treat this as a sanity check, not a final result: the teacher is simple and the limit is short.

## Limits and honesty

- The agent can never be better than its teacher, unlike PPO, which can discover strategies on its own.
- It needs a working teacher rule, i.e. hand-coded knowledge. PPO needs none. This contrast is the point of the comparison.
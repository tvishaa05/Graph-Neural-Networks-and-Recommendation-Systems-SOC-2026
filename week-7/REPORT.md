# Week 7 — GNN-Based Recommendation System: Report

## Model

`backend/model.py` implements a **2-layer bipartite GraphSAGE** model over the
MovieLens user–movie interaction graph:

- Users and movies each get a trainable ID embedding (dim 64).
- Movie embeddings are additionally combined with a projected genre multi-hot
  vector, so cold-start-ish movies still get informative initial features.
- `BipartiteSAGEConv` alternately aggregates movie→user and user→movie
  neighbor embeddings (mean aggregation) across two message-passing layers,
  each followed by L2 normalization.
- The final user/movie embeddings, plus their elementwise interaction
  (`u * m`), are concatenated and passed through a small MLP that outputs a
  rating prediction squashed into `[1, 5]` via a scaled sigmoid.
- Trained with MSE loss (Adam, lr=0.01, weight decay 1e-4).

This is a rating-regression formulation rather than pure link prediction —
it directly predicts a 1–5 score for a (user, movie) pair, and the same
learned embeddings are reused at inference time for top-K recommendation via
cosine similarity between a user's "liked movie" profile and all movie
embeddings (see `main.py` → `/api/movies/recommend`).

## What was missing / what I changed

The starter `train.py` trained on **100% of the ratings** with no held-out
set, so there was no way to actually measure the model — objective 2 of the
assignment specifically asks for RMSE / Precision@K / Recall@K, and none of
that existed. I added:

1. **A 90/10 train/test split** (`sklearn.model_selection.train_test_split`,
   fixed seed) over all rating interactions.
2. **Message-passing edges built only from the train split** — the GNN never
   sees test edges during training, so evaluation isn't leaking test
   information into the node embeddings.
3. **`compute_rmse`** — plain RMSE between predicted and true ratings on the
   held-out test interactions.
4. **`compute_ranking_metrics`** — per-user Precision@10 / Recall@10 over
   each user's held-out test movies, ranked by predicted score, with
   "relevant" defined as true rating ≥ 4.0.
5. Metrics are logged into `training_logs` (visible on the admin dashboard)
   and printed to stdout after training.

I also had to fix the **frontend**, which could not actually run as handed
out: `package.json` declared only `vite` as a dependency, but `App.jsx`
imports `react`, `react-dom`, and `lucide-react`, none of which were
installed, and there was no `index.html` or `vite.config.js` for Vite to
bootstrap from (the `/api` proxy to the backend that `App.jsx` expects didn't
exist either). Added:
- `index.html` (Vite entrypoint)
- `vite.config.js` (`@vitejs/plugin-react` + `/api` → `http://127.0.0.1:8000` proxy)
- `react`, `react-dom`, `lucide-react` as dependencies, `@vitejs/plugin-react`
  (v6, the version compatible with the pre-installed Vite 8) as a dev dependency

## Results (MovieLens-100K, 943 users, 1682 movies, 100,005 ratings)

Trained for 15 epochs, batch size 512, embedding dim 64, on CPU:

| Metric | Value |
|---|---|
| Final train MSE loss | 0.802 |
| Test RMSE | **0.912** |
| Precision@10 | **0.679** |
| Recall@10 | **0.882** |

Loss was still trending down at epoch 15 (0.803 → 0.802 in the last epoch),
so a few more epochs or a lower learning rate with a scheduler would likely
shave a bit more off RMSE — didn't chase that further since the two-layer
GraphSAGE + genre features already lands at a respectable RMSE for this
dataset (naive global-mean-rating baseline is typically ~1.05 RMSE on
ml-100k, so this is a clear improvement).

Recall@10 looks high mostly because each user's held-out test set is small
(90/10 split ⇒ ~10 ratings per user in test), so hitting most of the
"relevant" ones in a top-10 ranked-by-predicted-score list is easier than it
would be against the full 1682-movie catalog — that full-catalog ranking is
exactly what the live `/api/movies/recommend` endpoint does, this offline
number is just for gauging whether the embeddings the GNN was learning are
even in the right neighborhood.

## How to run it

### Backend
```bash
cd week-7/website/backend
source venv/bin/activate        # venv already set up with all deps
python verify_setup.py          # sanity check
python train.py                 # retrains (5 epochs) and reports RMSE/Precision@10/Recall@10
uvicorn main:app --reload --port 8000
```
API docs: http://127.0.0.1:8000/docs

### Frontend
```bash
cd week-7/website/frontend
npm install                     # already done; re-run if node_modules is wiped
npm run dev
```
App: http://localhost:5173 (proxies `/api/*` to the backend on :8000)

Login as `admin` / `admin123` to see the admin dashboard (user outlier
detection, ban/unban, and a "Trigger Training" button that re-runs
`train_model` with 12 epochs in the background). Or use the sign-up flow to
create a normal user, rate a few movies, and hit "Get Recommendations".

To retrain with more epochs directly:
```bash
python -c "
from database import init_db
from train import train_model
init_db()
print(train_model(epochs=15, batch_size=512, lr=0.01, embedding_dim=64))
"
```

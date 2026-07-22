# Video Script — GNN-Based Movie Recommendation System (Week 7)

Total runtime target: ~10 minutes. Timestamps are guides, not hard cuts —
talk naturally, don't race the clock.

Before recording: have the backend running (`uvicorn main:app --reload
--port 8000`) and the frontend running (`npm run dev`) in two terminals, and
a terminal window ready to show `python train.py` output. Keep the admin
credentials (`admin` / `admin123`) and one throwaway test account ready.

---

## 0:00–0:45 — Intro

**[ON SCREEN: your face / title slide]**

**SAY:**
"Hey, this is my Week 7 submission for the Graph Neural Networks and
Recommendation Systems track. This week's project is a movie recommender
built on top of a GraphSAGE Graph Neural Network, trained on the MovieLens
100K dataset, wrapped in a full-stack app — a FastAPI backend serving a
PyTorch model, and a React frontend on top of it. In the next ten minutes
I'll walk through why a GNN makes sense for this problem, how the model is
built, what I had to fix and add to actually make this measurable, and then
I'll give you a live demo of the whole thing running end to end."

---

## 0:45–2:00 — Why a GNN for recommendations

**[ON SCREEN: a simple whiteboard/slide sketch — or just talk to camera — showing users on one side, movies on the other, edges between them]**

**SAY:**
"So the core idea: a recommendation dataset is naturally a graph. You've
got users on one side, movies on the other, and an edge whenever a user
rates a movie. That's a **bipartite graph** — edges only ever go between
the two node types, never user-to-user or movie-to-movie directly.

The reason a GNN is a good fit here is that it doesn't just learn a flat
embedding for each user and each movie — it lets each node's representation
be updated by *aggregating information from its neighbors*. So a user's
embedding gets shaped by the movies they've rated, and in turn a movie's
embedding gets shaped by the users who rated it. Stack a couple of these
layers and you get multi-hop information — a user's taste is influenced by
'users like me who rated similar movies,' which is exactly the collaborative
filtering signal we want, except learned end-to-end instead of hand
engineered."

---

## 2:00–4:00 — Model architecture

**[ON SCREEN: open `backend/model.py` in the editor, scroll as you talk]**

**SAY:**
"The model itself is in `model.py`, and it's a two-layer **bipartite
GraphSAGE** network. Here's the flow:

First, every user and every movie gets a trainable ID embedding — 64
dimensions each. Movies get an extra boost: I combine their ID embedding
with their genre information — a multi-hot vector over 19 genres — projected
into the same embedding space. That means even a movie with very few
ratings still has a meaningful starting representation, since it inherits
signal from its genre.

Then comes the actual GraphSAGE layer — this class here, `BipartiteSAGEConv`.
For every destination node, it gathers all its neighbors' features, mean-aggregates
them using scatter-add, and combines that aggregated neighbor vector with
the node's own current representation through two separate linear layers —
one for 'self', one for 'neighbors' — then a ReLU and an L2 normalize.

I stack two of these: one pass updates movies from their rating users, the
other updates users from their rated movies, and then it happens again for a
second hop. So by the end, a user's final embedding has picked up
information from movies-they-rated, and transitively from *other users who
rated those same movies*.

Finally, for a given user-movie pair, I take the final user embedding, the
final movie embedding, and their elementwise product as an interaction
term, concatenate all three, and pass it through a small MLP that outputs a
rating prediction squashed between 1 and 5 with a scaled sigmoid. That's
trained with MSE loss against the actual star ratings."

---

## 4:00–5:15 — What was actually missing, and what I added

**[ON SCREEN: open `backend/train.py`, scroll to the split + metrics section]**

**SAY:**
"Now, the starter code already had this model built, and a training loop —
but there was a real gap: it trained on 100% of the ratings and never
evaluated anything. No test split, no metrics. So the first thing I did was
add a proper **90/10 train-test split** — and importantly, the graph edges
used for message passing are built *only* from the training split, so the
model never sees test interactions while it's learning — no leakage.

Then I added two evaluation functions: `compute_rmse`, which is just RMSE
between predicted and actual ratings on the held-out test set, and
`compute_ranking_metrics`, which computes **Precision@10** and **Recall@10**
per user — rank each user's held-out movies by predicted score, and check
how many of the top 10 are actually ones they rated 4 or 5 stars.

I also had to fix the frontend, honestly — as handed out, `npm run dev`
would've just failed. `package.json` only listed Vite, but the app imports
React, react-dom, and an icon library, none of which were installed, and
there wasn't even an `index.html` for Vite to boot from. So I added those
dependencies, a `vite.config.js` with the API proxy the frontend code
already expected, and the missing entry point."

---

## 5:15–5:45 — Show the training run & the numbers

**[ON SCREEN: terminal, run or show output of `python train.py`]**

**SAY:**
"Here's an actual training run — 15 epochs, batch size 512, on CPU. You can
see the loss steadily dropping, and at the end it prints out the metrics on
the held-out test set: RMSE of about 0.91, Precision@10 around 0.68, and
Recall@10 around 0.88.

For context, a naive baseline that just predicts the global average rating
for everything usually sits around 1.05 RMSE on MovieLens-100K, so this is a
clear step up — the GNN is actually learning structure, not just memorizing
an average."

---

## 5:45–8:30 — Live demo

**[ON SCREEN: browser, http://localhost:5173]**

**SAY (while navigating):**
"Alright, let's see it running. This is the frontend — proxied through Vite
to the FastAPI backend on port 8000."

**[Sign up a new test account]**
"I'll register a new user... and log in."

**[Browse / search movies]**
"Here's the movie catalog, pulled straight from the SQLite database — you
can search by title or filter by genre."

**[Rate a few movies — pick 3-4 with clear genre, e.g. a couple sci-fi, a couple romance]**
"Let me rate a handful of movies so the model has something to work with —
I'll give a few sci-fi movies high ratings..."

**[Click 'Get Recommendations']**
"...and now if I ask for recommendations, it takes my rating history, finds
the movies I liked, pulls their learned embeddings, averages them into a
'preference profile,' and ranks every other movie in the catalog by cosine
similarity to that profile. You can see the results lean toward similar
genres, which is what we'd hope for."

**[Log out, log in as admin / admin123]**
"Now let's switch over to the admin view."

**[Show outlier/anomaly detection panel]**
"This admin dashboard has a dynamic outlier detector — it's computing things
like rating velocity, rating variance, and genre-contradiction scores per
user, purely from the current database state, to flag potential bots or
low-effort raters."

**[Show ban/unban a user, if demoing]**
"Admins can ban a flagged user, which excludes their ratings from future
training runs."

**[Click 'Trigger Training']**
"And here's the piece that ties back to the model — admins can trigger a
retraining run directly from the UI. It kicks off in the background using
FastAPI's background tasks, so the request returns immediately, and..."

**[Show training status / logs updating]**
"...if I check the training status, you can see the run show up as
'running,' and once it completes, the loss and the RMSE / Precision@10 /
Recall@10 numbers we just talked about get logged right here."

---

## 8:30–9:30 — Recap of results & honest limitations

**[ON SCREEN: back to camera or the metrics table from REPORT.md]**

**SAY:**
"To summarize the numbers: 0.91 RMSE, 0.68 Precision@10, 0.88 Recall@10 on
MovieLens-100K with a two-layer GraphSAGE. One honest caveat on that
Recall@10 number — since each user only has about 10 ratings in the held-out
test split, hitting most of them in a top-10 list is an easier bar than
ranking against the full 1,682-movie catalog, which is what the live
recommend endpoint actually does. So I'm treating that offline number as a
sanity check that the embeddings are in the right neighborhood, not as the
final word on real-world recommendation quality.

Loss was also still trending down at epoch 15, so there's headroom — more
epochs, a learning rate schedule, or negative sampling for a proper link
prediction formulation instead of straight rating regression would probably
push RMSE down further."

---

## 9:30–10:00 — Closing

**[ON SCREEN: back to camera]**

**SAY:**
"So that's the project — a bipartite GraphSAGE model that learns joint user
and movie embeddings from the MovieLens ratings graph, wrapped in a full
FastAPI backend with auth, an admin dashboard, live retraining, and a React
frontend on top. The full write-up with architecture details, what I
changed, and the run instructions is in the repo's REPORT.md if you want to
dig into any of it. Thanks for watching."

**[END]**

---

### Quick cue-card summary (if you want a condensed version to glance at while recording)

1. Intro — what the project is (30s)
2. Why GNN / bipartite graph intuition (1 min)
3. Model architecture walkthrough in `model.py` (2 min)
4. Gap found + fixes made: train/test split, metrics, frontend deps (1.5 min)
5. Show training run output + numbers (30s)
6. Live demo: signup → rate → recommend → admin → trigger training (2.5 min)
7. Recap numbers + limitations (1 min)
8. Close (30s)

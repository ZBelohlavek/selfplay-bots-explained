# Self-play bots explained

A one-page website that explains two home reinforcement-learning projects in
plain language:

- **Rocket League:** a 1v1 car-football bot trained with RLGym and RocketSim,
  learning by playing against older copies of itself.
- **StarCraft II:** a 12-step ladder from one marine walking to a point up to a
  full match, with a hand-written PPO.

The page has animated demos: the behaviours that different rewards produced in
Rocket League, the StarCraft step 1 marine scrubbed through its real training
log, a focus-fire fight and a kiting fight. A step-by-step guide walks
through every stage of both projects: what is trained, the pass test set
before training, the signs to watch, and what happened, each with a small
chart of the result. "How it started" shows the first real code of both
projects with what it printed, and how the reward changed version by version.
"Try it yourself" has six small tools where you change a number and see what
it does (reward prices, Elo gaps, sample size, gamma, entropy, worker
payback). The animations are drawings of each behaviour, not
recordings of the real agents. Figures come from the projects' own status notes
and training logs.

Everything is in `index.html`: no build step and no dependencies apart from two
Google Fonts. Open it in a browser, or visit the GitHub Pages site.

# Research-Recommender

A contextual multi-armed bandit based system to recommend articles to users.

The functions could be implemented in a Flask or Fast API to serve user-specific recommendations in a Platform System. (e.g., Research Articles, News Articles...).

The model consists of 2 stages: A seeding phase and an exploration/exploitation phase. The seeding phase can be utilized to ensure sufficient exposure to predefined target groups before transitioning into the exploitation phase. This increases the model's overall regret, but also increases the opportunity of each item to find its most promising target group.

Please feel free to adjust, change, or use the algorithm, as needed.



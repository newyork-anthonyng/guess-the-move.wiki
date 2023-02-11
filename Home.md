Welcome to the guess-the-move wiki!

# Architecture
We have a Python server. The Python server will handle:
* validating PGN
* evaluating moves
* generating score for user's "guess the move" session

The frontend is built on NextJS. It handles all the UI parts.

In the future, if plausible, we should explore moving some backend functionality into the UI. [See here](https://lichess.org/source) to see code that Lichess uses.
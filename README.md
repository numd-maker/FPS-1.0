# 🏎️ Pit Stop Simulator (F1 피트 스톱 시뮬레이터)

Play the pit crew in a race against the clock. Service a car, compare your time with four simulated teams and collect rewards.

[Open the live demo](https://fps-1.netlify.app/)

<img src="docs/screenshots/app.png" width="860" alt="The chosen team on the live leaderboard after a completed stop, with the car ready for the next round.">

*The chosen team on the live leaderboard after a completed stop, with the car ready for the next round.*

## ✨ Features

* Choose one of five teams and start a timed stop.
* Change tires, refuel, service the front wing and inspect the car in any order.
* Compare times on the live leaderboard and reach ₩10,000 in game rewards to win.

## 🛠️ Built With

JavaScript, inline SVG, CSS transitions and Tailwind CSS.

## How it works

Each button sets one completion flag and disables itself. When all four flags are true, the timer stops, the reward updates and the leaderboard sorts the recorded times.

## Try it

Select a team and press **레이스 시작** (Start race). Click all four service buttons once. Try finishing between one and two seconds to earn the largest reward, ₩1,000.

## Run locally

From the repository folder, start a local web server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) with an internet connection to load the external libraries.

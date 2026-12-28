# Voting & Betrayal | التصويت والخيانة

A real-time multiplayer party game of alliances and deception. Players join a room from their own device, discuss, vote each other out, and the last two face a share-or-steal showdown.

لعبة جماعية أونلاين: ناقش، صوّت، وخُن في الوقت المناسب.

<p>
  <img src="screenshots/lobby.png" width="30%" alt="Lobby with room code and colour selection">
  <img src="screenshots/voting.png" width="30%" alt="Voting phase">
  <img src="screenshots/showdown.png" width="30%" alt="Final showdown between two players">
</p>

## Features

- Private rooms with a 4-character join code
- 3 to 10 players, each with a unique colour
- Server-controlled game phases: lobby, discussion, voting, retaliation, showdown and results
- Timed phases, with durations and target score set by the host
- Reconnection: a player who refreshes or drops out returns to the same seat and score
- Host migration: another player takes over if the host stays offline for two minutes
- Arabic, right-to-left interface that works on phones

## Tech stack

| Layer | Technology |
|---|---|
| Server | Node.js, Express |
| Real-time communication | Socket.IO |
| Client | HTML, CSS, JavaScript (no framework) |

## Run locally

Requires [Node.js](https://nodejs.org).

```bash
git clone https://github.com/FaisalAlmalayawi/voting-and-betrayal.git
cd voting-and-betrayal
npm install
npm start
```

Open `http://localhost:3000`. To try it alone, open three separate tabs and join the same room.

## How to play

1. The host creates a room and shares the code. Everyone picks a colour.
2. Players discuss, then vote for a target or choose **Protect**.
3. If the top target is not protected, they are out, along with anyone who voted differently or used Protect.
4. If the target protected themselves, they survive and eliminate one of the players who voted for them.
5. The last two players each choose **Share**, **Steal** or **Guarantee** to split four hidden gold cards. A sole survivor takes all four.
6. The game ends when a player reaches the target score.

## Project structure

```
server.js            Game rules, rooms, timers and socket events
public/index.html    Client interface
```

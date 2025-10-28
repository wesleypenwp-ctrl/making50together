# Making 50 Together

A 'Twitch Plays Pokemon' style expression-building game where players work together to make a short starter-expression equal 50 by submitting characters one at a time.

## What is Making 50 Together?

This game answers the age old question 'how many redditors does it take to solve a simple math problem?'. It also allows them to solve it in true redditor fashion by using the most complicated and argumentative approach possible. A randomized starter expression provides plenty of opportunities to expore new stretegies which will inevitably be criticised as innefficient and disruptive should they stray from the will of the hive mind. There's also a dope retro aesthetic and neat sounds.

### Game Modes

The game dynamically shifts between two character-processing modes based on the active player count:

- **Single-Player Mode**: Built for hermits and loners, the Single-Player mode allows all the fun of the base game without the disruptive influence of other players! Play in isolation with no cooldown or delay as you delve through heaps of mathematical solutions!
- **Multiplayer Mode**: When two or more players are in the lobby the game swaps dynamically to multiplayer mode, which uses a 5 second timer to parse all submissions and selects a random submitted character to add to the expression.

## How to Play - Complete Guide

### 🚀 Getting Started

1. **Launch the Game**: Click the "Play!" button on the Reddit post to enter the full-screen interface

2. **The Interface**:
   - **Target Number**: To remind the dumber players what number they're trying to reach.
   - **Expression Display**: Box containing the current expression being built. I had to make it scroll after I realized some players love chaos and will try to extend the game as long as possible.
   - **Input Field**: Enter your single character here. Although there are no restrictied characters in the input field, there is a validation system that will reject illegal characters (like letters) or operators and decimals that would result in an illegal expression.
   - **Submit Button**: Press this button to submit the character in the input field.
   - **Current Value**: Real-time calculation display. Toggleable using the button in the top bar for teaching purposes, or sweaty redditors who are good at mental math. If the expression is incomplete this will deisplay an automatic 'building expression...' message instead of the current value.
   - **Top Bar**: Header containing:
     - **Players**: Current player count
     - **Next**: Countdown timer for character selection - triggers upon a character submission.
     - **Sound**: Audio toggle with state indicators.
     - **Value Toggle**: Show/hide current expression value.
     - **Leaderboard**: Displays the sweatiest gamers.
     - **Help**: Comprehensive instructions and all the keyboard shortcuts.

### 🎯 Core Gameplay

3. **Analyze the Starting Expression**: Each game begins with a randomized partial expression.

4. **Submit Characters**: Submit characters that are added to the expression

5. **Game Mode Dynamics**:
   - **Single Player**: Instant character addition
   - **Multiplayer**: 5-second countdown with character selection from all player submissions

### 🏆 Winning and Victory

6. **Reach the Target**: Build expressions that equal 50 (within 0.01 tolerance)

   - Example: "13 \* 4 - 2 = 50"
   - Example: "100 / 2 = 50"
   - Example: "25 + 25 = 50"

7. **Victory Condition**:
   - Upon the player expression equalling 50 an overlay appears displaying the final expression and all contributors. A 5 second countdown begins before the game automatically resets with a new starting expression.

### 🎮 Other Features

8. **Keyboard Shortcuts**:

   - **Enter**: Submits character.
   - **Escape**: Focus input field or close modals.
   - **Arrow Keys**: Scroll expressions with smooth animations when expression is focused
   - **Mouse Wheel**: Horizontal scrolling with visual feedback over expression display
   - **Touch Gestures**: Swipe left/right on mobile devices with optimized touch targets

9. **Live Chat System** (Multiplayer):

   - Hit the chat button in the bottom right to communicate with other players in real time via timestamped text chat. Messages deleted automatically after 10 minutes to reduce server load.

10. **Customization**:
    - **🔊 Sound Control**: Audio toggle with red (muted) / cyan (enabled) state indicators
    - **�️S Value Display**: Toggle expression value visibility for teaching or users who are just too good at mental math.
    - **🏆 Leaderboard**: Displays the sweatiest gamers.
    - **❓ Help System**: Comprehensive instructions.

### Prerequisites

- Node.js 22 or higher
- Reddit Developer Account
- Basic understanding of mathematical expressions and order of operations

### Project Structure

```
src/
├── client/                    # Frontend game implementation
│   ├── main.js               # 2000+ lines of game logic with Tron visual effects
│   ├── index.html            # Complete Tron-styled interface with victory modals
│   └── index.css             # 6000+ lines of advanced Tron aesthetic styling
├── server/                   # Backend API and game management
│   ├── index.ts              # Express server with 15+ game endpoints
│   └── core/                 # Game logic modules
│       ├── post.ts           # Reddit post creation
│       ├── session-manager.ts # Game session handling
│       ├── user-activity-tracker.ts # Player tracking
│       └── error-handler.ts  # Error recovery systems
├── shared/                   # Shared types and interfaces
│   └── types/
│       └── api.ts            # TypeScript interfaces
└── assets/                   # Audio and visual assets
    ├── Submission1.mp3       # Random submission sounds
    ├── Submission2.mp3
    ├── Submission3.mp3
    ├── ChatSound.mp3         # Chat notification
    ├── VictorySound.mp3      # Victory celebration
    └── *.png, *.gif          # Visual assets
```

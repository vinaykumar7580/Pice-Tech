# ♟️ Anti-Chess — Chess App with a Twist

**🔗 Live Demo:** [chess-app-lyart.vercel.app](https://chess-app-lyart.vercel.app)

![Anti-Chess game board](chess-app/public/chess-app-dashboard.png)

## 📖 Project Description
This is a web-based chess application implementing the Anti-Chess variant. Anti-Chess follows unique rules where the goal is to sacrifice all your pieces before your opponent does. Capturing is mandatory, and the game is won by losing all pieces or being unable to make a move.

## ✨ Key Features
- Allow to enter players name before starting the game.
- Standard 8x8 chessboard with chess piece movements.
- Unique Anti-Chess rules implemented for capturing and piece movement.
- Player names and turn indicators.
- Responsive design using Chakra UI for styling.
- Modal popups for game over and restart options.

## 🛠️ Tech Stack
- **React**: Frontend framework for building the user interface.
- **Chakra UI**: Component library for UI components.
- **React Router DOM**: For navigation within the application.
- **SVG Images**: Used for displaying chess piece icons.
- **Session Storage**: Stores player information across sessions.
- **chess.js** and **react-chessboard**: Move generation, validation and the interactive board.
- **Framer Motion**: Smooth UI animations.
- **Vercel**: Hosting and deployment.

## ⚙️ Setup & Installation

**Prerequisites:** Node.js 16+ and npm.

1. Clone the repository:
   ```bash
   git clone https://github.com/vinaykumar7580/Pice-Tech.git
   ```
2. Move into the app folder:
   ```bash
   cd Pice-Tech/chess-app
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm start
   ```
5. Open [http://localhost:3000](http://localhost:3000) in your browser.

To create a production build, run `npm run build`.

## 🎮 How to Play
- Enter players name on the page and click on submit.
- Each player alternates turns starting with Player 1 (White pieces).
- Click on a piece to see valid moves highlighted.
- Select a destination to move the piece.
- Capturing is mandatory; if multiple captures are possible, all non-capture moves are invalid.

## 📸 Screenshots
![Players Page Screenshot](chess-app/public/chess-app-players.png?raw=true)


![Dashboard Page Screenshot](chess-app/public/chess-app-dashboard.png?raw=true)


![Game Over Modal](chess-app/public/chess-app-modal.png?raw=true)

## 👤 Author

**Vinaykumar Hatwar** — [GitHub](https://github.com/vinaykumar7580)

🎲 Dice Roll Game

A simple Python mini game for two players where both roll a dice — and whoever gets the higher number wins!
This beginner-friendly project uses Python’s random module to simulate dice rolls and basic control structures to decide the winner.

🕹️ Game Description

In this two-player Dice Roll Game, each player takes turns rolling a dice.
The dice generates a random number between 1 and 6 for each player.

🎯 Rules

Both players roll once per round.

The player with the higher dice number wins.

If both roll the same number, it’s a tie.

You can keep playing multiple rounds until you choose to stop.

🧠 Features

✅ Simple and interactive command-line gameplay
✅ Random dice rolls using Python’s random module
✅ Automatic winner detection
✅ Option to replay as many times as you want

🧩 Code Overview
import random

def roll_dice():
    print("Welcome to the Dice Roll game")

    while True:
        input("Press Enter to roll the dice .....(first person)")
        p1_result = random.randint(1, 6)
        print(f"1st person rolled : {p1_result}")

        input("Press Enter to roll the dice .....(second person)")
        p2_result = random.randint(1, 6)
        print(f"2nd person rolled : {p2_result}")

        if p1_result > p2_result:
            return "Player1 Won😍😍"
        if p1_result < p2_result:
            return "Player2 Won😍😍"
        if p1_result == p2_result:
            return "It's a tie!"

while True:
    result = roll_dice()
    print(result)

    play_again = input("Do you want to roll again? (yes/no): ").lower()
    if play_again != "yes":
        break

🚀 How to Run

Clone this repository:

git clone https://github.com/Ramandeepkasnia/dice-roll-game.git


Navigate into the folder:

cd dice-roll-game


Run the Python file:

python dice_roll_game.py

💡 Example Output
Welcome to the Dice Roll game
Press Enter to roll the dice .....(first person)
1st person rolled : 5
Press Enter to roll the dice .....(second person)
2nd person rolled : 2
Player1 Won😍😍
Do you want to roll again? (yes/no): yes

🧰 Technologies Used

Python 3

random module

🧩 Learning Highlights

This project helps beginners understand:

Generating random numbers with random.randint()

Taking user input

Using loops and conditional statements

Building replayable game logic

🤝 Contributing

Feel free to fork this repository and enhance it by:

Adding a scoreboard

Allowing multiple rounds automatically

Adding colorful output using the colorama module

Pull requests are always welcome! 🚀

👨‍💻 Author

Ramandeep Kasnia
🎓 B.E | 💻 Python Fullstack Developer | 🧠 Cloud Enthusiast
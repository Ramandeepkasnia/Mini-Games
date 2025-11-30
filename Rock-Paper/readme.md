🪨 Rock Paper Scissors ✂️

A simple Python mini game where you play Rock-Paper-Scissors against the computer!
This project demonstrates basic Python programming concepts like user input, conditional statements, and randomization.

🎮 Game Description

The game allows the player to choose between rock, paper, or scissor.
The computer randomly selects one option, and the winner is decided based on traditional Rock-Paper-Scissors rules:

Player	Computer	Result
Rock	Scissor	Player Wins
Paper	Rock	Player Wins
Scissor	Paper	Player Wins
Same	Same	Tie
🧠 Features

Simple command-line interface

Random computer selection using the random module

Fun result messages (Win/Lose/Tie)

Beginner-friendly and easy to understand

🧩 Code Overview
import random

def get_choices():
    player_choice = input("Enter a choice (rock, paper, scissor): ")
    options = ["rock", "paper", "scissor"]
    computer_choice = random.choice(options)
    choices = {"Player": player_choice, "Computer": computer_choice}
    return choices

def check_win(Player, Computer):
    print(f"You chose {Player} and Computer chose {Computer}")
    if Player == Computer:
        return "It's a tie!"
    elif Player == "rock":
        if Computer == "scissor":
            return "You win 👌😍"
        return "You lose ☹️☹️"
    elif Player == "scissor":
        if Computer == "paper":
            return "You win 👌😍"
        return "You lose 😔😔"
    elif Player == "paper":
        if Computer == "rock":
            return "You win 😍👌"
        return "You lose 😔😔"

choices = get_choices()
result = check_win(choices["Player"], choices["Computer"])
print(result)

🚀 How to Run

Clone this repository:

git clone https://github.com/Ramandeepkasnia/rock-paper-scissors.git


Navigate into the project folder:

cd rock-paper-scissors


Run the game:

python rock_paper_scissor.py

💡 Example Output
Enter a choice (rock, paper, scissor): rock
You chose rock and Computer chose scissor
You win 👌😍

🧰 Technologies Used

Python 3

random module

📚 Learning Highlights

This project helps beginners understand:

Taking user input

Using randomization in Python

Conditional logic

String formatting

🤝 Contributing

Feel free to fork this repository, improve the logic, or add a GUI using tkinter or pygame!
Pull requests are welcome. 😊

🏆 Author

Ramandeep Kasnia
🎓 B.E | 💻 Python Full Stack | 🧠 Cloud Enthusiast
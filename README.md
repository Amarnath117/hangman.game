import random

# Step 1: predefined word list
words = ["apple", "tiger", "chair", "bread", "plant"]

# Step 2: choose random word
word = random.choice(words)
guessed_letters = []
wrong_guesses = 0
max_wrong = 6

# Step 3: game loop
while wrong_guesses < max_wrong:
    display_word = ""

    # show guessed letters
    for letter in word:
        if letter in guessed_letters:
            display_word += letter + " "
        else:
            display_word += "_ "

    print("\nWord:", display_word)
    print("Wrong guesses left:", max_wrong - wrong_guesses)

    # check win condition
    if "_" not in display_word:
        print("🎉 You won! The word is:", word)
        break

    guess = input("Enter a letter: ").lower()

    if guess in guessed_letters:
        print("Already guessed!")
        continue

    guessed_letters.append(guess)

    if guess not in word:
        wrong_guesses += 1
        print("Wrong guess!")

# Step 4: losing condition
if wrong_guesses == max_wrong:
    print("❌ You lost! The word was:", word)

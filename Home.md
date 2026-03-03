import time
import random

def slow_print(text, delay=0.03):
    for char in text:
        print(char, end="", flush=True)
        time.sleep(delay)
    print()


def intro():
    slow_print("\nInitializing system...")
    time.sleep(1)
    slow_print("Accessing dead-walker-game wiki...")
    time.sleep(1)
    slow_print("\nWelcome, Player.")
    time.sleep(1)
    slow_print("You were not invited.")
    time.sleep(1)
    slow_print("You were selected.\n")
    time.sleep(1)

    slow_print("You are now inside the system.")
    slow_print("There is no tutorial.")
    slow_print("There is no map.")
    slow_print("There is only choice.\n")
    time.sleep(1)

    slow_print("<Do not die too soon>\n")
    time.sleep(1)


def decrypt_phase():
    slow_print("Phase 1: Decrypt the code.")
    slow_print("Fragments of corrupted data surround you...\n")

    secret_number = random.randint(1, 5)
    guess = int(input("Guess the system key (1-5): "))

    if guess == secret_number:
        slow_print("Access granted.")
        return True
    else:
        slow_print("Access denied.")
        slow_print("The system shifts...")
        return False


def find_way():
    slow_print("\nPhase 2: Find another way.")
    slow_print("A corridor splits into two paths.")
    slow_print("Left path hums softly.")
    slow_print("Right path is silent.\n")

    choice = input("Choose a path (left/right): ").lower()

    if choice == "left":
        slow_print("The hum grows louder.")
        slow_print("You found a hidden bypass.")
        return True
    elif choice == "right":
        slow_print("Silence consumes you.")
        slow_print("You walk in circles.")
        return False
    else:
        slow_print("Invalid choice. The walls move closer.")
        return False


def find_victim():
    slow_print("\nPhase 3: Find the victim.")
    slow_print("A shadow stands in the distance.")
    slow_print("It does not move.")
    slow_print("It waits.\n")

    choice = input("Approach or hide? ").lower()

    if choice == "approach":
        slow_print("The shadow turns.")
        slow_print("It has your face.")
        slow_print("You were the missing one.")
        return True
    elif choice == "hide":
        slow_print("You hide in darkness.")
        slow_print("But the system already sees you.")
        return False
    else:
        slow_print("Hesitation detected.")
        return False


def ending(successes):
    slow_print("\nFinal Phase: You decide the rest.\n")

    if successes >= 2:
        slow_print("You survived long enough to understand.")
        slow_print("The game was never hunting you.")
        slow_print("It was testing you.")
        slow_print("\nSystem message:")
        slow_print("You may log out... for now.")
    else:
        slow_print("Your signal weakens.")
        slow_print("The system rewrites your presence.")
        slow_print("You fade into corrupted memory.")
        slow_print("\n<System Resetting...>")


def main():
    intro()

    score = 0

    if decrypt_phase():
        score += 1

    if find_way():
        score += 1

    if find_victim():
        score += 1

    ending(score)


if __name__ == "__main__":
    main()
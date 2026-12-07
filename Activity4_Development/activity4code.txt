# Maths Test
# Asks 5 addition or subtraction questions and shows the pupils name age and score

import random

MIN_AGE = 6
MAX_AGE = 10
MIN_NUMBER = 1
MAX_NUMBER = 10
NUMBER_OF_QUESTIONS = 5


def get_number(prompt, minimum, maximum):
    # Keeps asking until a whole number in the range is entered
    while True:
        entry = input(prompt)
        if not entry.isdigit():
            print("Please enter a whole number")
        elif int(entry) < minimum or int(entry) > maximum:
            print("Please enter a number from", minimum, "to", maximum)
        else:
            return int(entry)


def get_name():
    name = input("Enter your name: ")
    # Spaces removed for the check so names like Mary Ann are allowed
    while not name.replace(" ", "").isalpha():
        print("Please enter a name using letters only")
        name = input("Enter your name: ")
    return name


def get_test_type():
    test_type = input("Enter A for addition or S for subtraction: ").upper()
    while test_type != "A" and test_type != "S":
        print("Please enter A or S")
        test_type = input("Enter A for addition or S for subtraction: ").upper()
    return test_type


def main():
    name = get_name()
    age = get_number("Enter your age: ", MIN_AGE, MAX_AGE)
    test_type = get_test_type()
    score = 0

    for question in range(1, NUMBER_OF_QUESTIONS + 1):
        number1 = random.randint(MIN_NUMBER, MAX_NUMBER)
        number2 = random.randint(MIN_NUMBER, MAX_NUMBER)
        if test_type == "A":
            answer = number1 + number2
            symbol = "+"
        else:
            # Swap so the bigger number is first as test 2 gave negative answers
            if number2 > number1:
                number1, number2 = number2, number1
            answer = number1 - number2
            symbol = "-"
        print("Question", question)
        # get_number returns a number as test 1 marked every answer wrong when text was compared
        # 20 is the biggest possible answer
        pupil_answer = get_number("What is " + str(number1) + " " + symbol + " " + str(number2) + "? ", 0, MAX_NUMBER * 2)
        if pupil_answer == answer:
            print("Correct")
            score = score + 1
        else:
            print("Incorrect the answer was", answer)

    print()
    print("Name:", name)
    print("Age:", age)
    print("Correct answers:", score, "out of", NUMBER_OF_QUESTIONS)


main()

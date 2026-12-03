# Ngoc Son Trinh, Filip Rotim
# A simple Python program with a few small functions to test
# adding code, committing changes, and pushing to a private GitHub repository.


def add_numbers(a, b):
    # Return the sum of two numbers (Filip).
    return a + b

a = 5
b = 6
print(add_numbers(a,b))


def format_summary(student_name, total):
    # Create a short summary message.
    return "Student: ", student_name, "Total score: ", total

student = input("Enter your name: ")
total = int(input("Enter your total score: "))

print(format_summary(student, total))


if __name__ == "__main__":
    name = input("Enter your name: ").strip() or "Student"

    try:
        score_one = float(input("Enter first score: "))
        score_two = float(input("Enter second score: "))
        total_score = add_numbers(score_one, score_two)
        print(format_summary(name, total_score))
    except ValueError:
        print("Please enter valid numbers for both scores.")

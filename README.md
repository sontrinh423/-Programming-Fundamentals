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
grade = int(input("Enter your total grade: "))
if grade > 100 or grade < 0:
    print("error restart the program")

print("Student: ", student, "Grade: ", grade,)


name = input("Enter your name: ")

score_one = float(input("Enter first score: "))
score_two = float(input("Enter second score: "))

total_score = score_one + score_two

print("Hello", name + ", your total score is:", total_score)


import random
import string

print("===== Password Generator =====")

length = int(input("Enter Password Length: "))

letters = string.ascii_letters
numbers = string.digits
symbols = "!@#$%^&*"

characters = letters + numbers + symbols

password = ""

for i in range(length):
    password += random.choice(characters)

print("\nGenerated Password:")
print(password)

print("\nPassword Length:", len(password)) 
#Password-generator-oib-sip-task-3
#output
===== Password Generator =====

Enter Password Length: 10

Generated Password:
Ab@7Xk2#mQ

Password Length: 10

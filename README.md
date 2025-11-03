import random
import string

def generate_password(length):
    # Define characters: letters + digits + symbols
    characters = string.ascii_letters + string.digits + string.punctuation
    
    # Randomly choose characters
    password = ''.join(random.choice(characters) for i in range(length))
    
    return password


print("=== Password Generator ===")
length = int(input("Enter password length: "))

password = generate_password(length)
print("Your generated password is:", password)

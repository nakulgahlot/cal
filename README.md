# cal
it's not first , it's copied
def add(x, y):
    """Add two numbers"""
    return x + y

def subtract(x, y):
    """Subtract two numbers"""
    return x - y

def multiply(x, y):
    """Multiply two numbers"""
    return x * y

def divide(x, y):
    """Divide two numbers"""
    if y == 0:
        return "Error: Cannot divide by zero"
    return x / y

def power(x, y):
    """Raise x to the power of y"""
    return x ** y

# Dictionary to map operations to functions
operations = {
    '+': add,
    '-': subtract,
    '*': multiply,
    '/': divide,
    '**': power
}

def calculator():
    """Main calculator function"""
    print("=== Simple Python Calculator ===")
    print("Operations: + - * / **")
    print("Type 'quit' to exit\n")
    
    while True:
        try:
            # Get user input
            user_input = input("Enter calculation (e.g., 10 + 5): ").strip()
            
            # Exit condition
            if user_input.lower() == 'quit':
                print("Thank you for using the calculator!")
                break
                    for op in operations:
                    if op in user_input:
                    parts = user_input.split(op)
                    if len(parts) == 2:
                        num1 = float(parts[0].strip())
                        num2 = float(parts[1].strip())
                        
                        result = operations[op](num1, num2)
                        print(f"Result: {result}\n")
                        break
            else:
                print("Invalid operation. Use +, -, *, /, or **\n")
        
        except ValueError:
            print("Error: Please enter valid numbers\n")
        except Exception as e:
            print(f"Error: {e}\n")

if __name__ == "__main__":
    calculator()

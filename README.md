print("==========SIMPLE CALCULATOR==========")
a = float(input("Input first number"))
op = input("choose an operator : [+ , - , * , / , // , % , **]")
b = float(input("Input second number"))
if op == "+":
    result = a + b
elif op == "-":
    result = a - b
elif op == "*":
    result = a * b
elif op == "/":
    if b ==0:
        print("cannot divide by zero")
    else:
        result = round((a / b),4)
elif op == "//":
    if b == 0:
        print ("cannot divide by zero")
    else:
        result = round((a//b),4)
elif op == "%":
    if b == 0:
        print ("cannot divide by zero")
    else:
        result = a % b
elif op == "**":
    result = a ** b

print (f"Result: {a} {op} {b} = {result}")
if result > 0:
    print("The result is positve")
elif result < 0:
    print("The result is negative")
elif result == 0:
    print ("The result is zero")
print("======================================")

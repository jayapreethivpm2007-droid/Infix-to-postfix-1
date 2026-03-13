Infix to Postfix with Parentheses

def infix_to_postfix(exp):
    stack = []
    result = ""
    prec = {'+':1,'-':1,'*':2,'/':2}

    for ch in exp:
        if ch.isalnum():
            result += ch

        elif ch == '(':
            stack.append(ch)

        elif ch == ')':
            while stack and stack[-1] != '(':
                result += stack.pop()
            stack.pop()

        else:
            while stack and stack[-1] != '(' and prec[ch] <= prec[stack[-1]]:
                result += stack.pop()
            stack.append(ch)

    while stack:
        result += stack.pop()

    return result

exp = "(A+B)*C"
print("Infix:", exp)
print("Postfix:", infix_to_postfix(exp))

Output:
Infix: (A+B)*C
Postfix: AB+C*

# Staxtech-Internship-
# A command-line calculator that supports:  Basic operations: +, -, *, /  Advanced operations: Power (^), Modulo (%)  Runs in a loop until the user exits  Input validation for safe operations 
// Calculator.cpp - Enhanced Version
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    double num1, num2;
    char op;
    char choice;

    do {
        cout << "\nEnter first number: ";
        cin >> num1;
        cout << "Enter operator (+, -, *, /, ^ for power, % for modulo): ";
        cin >> op;
        cout << "Enter second number: ";
        cin >> num2;

        switch(op) {
            case '+': cout << "Result: " << num1 + num2; break;
            case '-': cout << "Result: " << num1 - num2; break;
            case '*': cout << "Result: " << num1 * num2; break;
            case '/': 
                if(num2 != 0)
                    cout << "Result: " << num1 / num2;
                else
                    cout << "Error! Division by zero.";
                break;
            case '^': cout << "Result: " << pow(num1, num2); break;
            case '%':
                if((int)num2 != 0)
                    cout << "Result: " << (int)num1 % (int)num2;
                else
                    cout << "Error! Division by zero.";
                break;
            default: cout << "Invalid operator.";
        }

        cout << "\nDo you want to perform another operation? (y/n): ";
        cin >> choice;

    } while(choice == 'y' || choice == 'Y');

    return 0;
}

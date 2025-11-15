# LAB-6

#include <iostream>
using namespace std;

int main() {
    int choice;
    cout << "Menu\n";
    cout << "1. Compute Area of Circle\n";
    cout << "2. Compute Area of Rectangle\n";
    cout << "3. Exit\n";

    cout << "Enter your choice: ";
    cin >> choice;

    switch (choice) {
        case 1:
            cout << "Area of Circle";
            break;
        case 2:
            cout << "Area of Rectangle";
            break;
        case 3:
            cout << "Goodbye!";
            break;
        default:
            cout << "Invalid choice.";
    }

    return 0;
}
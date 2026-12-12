# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:#include <stdio.h>

// Function declaration: takes an int parameter, returns no value (void)
void calculateRunningTotal(int value);

int main() {
    printf("Adding numbers to the running total:\n");
    
    // Calling the function multiple times with different arguments
    calculateRunningTotal(10);
    calculateRunningTotal(25);
    calculateRunningTotal(15);
    
    return 0;
}

// Function definition
void calculateRunningTotal(int value) {
    // 'static' variable retains its value between function calls
    // It is initialized to 0 only once when the program starts
    static int total = 0; 
    
    total += value;
    printf("Added: %d | Current Total: %d\n", value, total);
}

# Output:
<img width="347" height="152" alt="Screenshot 2026-12-12 122021" src="https://github.com/user-attachments/assets/86e71c81-3ebd-4433-9a79-64a496734bb0" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
#include <stdio.h>

// Function declarations
int add(int a, int b);
int subtract(int a, int b);
int multiply(int a, int b);
int divide(int a, int b);

int main() {
    // Array of function pointers matching the signature: int func(int, int)
    int (*operations[4])(int, int) = {add, subtract, multiply, divide};
    
    int num1, num2, choice, result;

    // Input two integers
    printf("Enter two integers: ");
    if (scanf("%d %d", &num1, &num2) != 2) {
        printf("Invalid input. Please enter integers only.\n");
        return 1;
    }

    // Display menu
    printf("\nSelect an operation:\n");
    printf("1. Addition (+)\n");
    printf("2. Subtraction (-)\n");
    printf("3. Multiplication (*)\n");
    printf("4. Division (/)\n");
    printf("Enter your choice (1-4): ");
    scanf("%d", &choice);

    // Validate choice
    if (choice < 1 || choice > 4) {
        printf("Invalid choice! Please select a number between 1 and 4.\n");
        return 1;
    }

    // Handle division by zero before calling the function
    if (choice == 4 && num2 == 0) {
        printf("Error: Division by zero is not allowed.\n");
        return 1;
    }

    // Invoke the selected function via the function pointer array
    result = operations[choice - 1](num1, num2);

    printf("Result: %d\n", result);

    return 0;
}

// Function definitions
int add(int a, int b) {
    return a + b;
}

int subtract(int a, int b) {
    return a - b;
}

int multiply(int a, int b) {
    return a * b;
}

int divide(int a, int b) {
    return a / b;
}

# Output:
<img width="513" height="257" alt="Screenshot 2026-12-12 122205" src="https://github.com/user-attachments/assets/b8b778f3-12c0-4882-b71d-0543e2461c20" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
#include <stdio.h>
#include <string.h>

// Define the structure for an employee
struct Employee {
    int empNo;
    char name[50];
    float salary;
};

int main() {
    int n, i;
    float maxSalary;

    printf("Enter the number of employees: ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Invalid number of employees.\n");
        return 1;
    }

    // Declare an array of 'n' Employee structures
    struct Employee emp[n];

    // Input details for each employee
    for (i = 0; i < n; i++) {
        printf("\nEnter details for Employee %d:\n", i + 1);
        
        printf("Employee Number: ");
        scanf("%d", &emp[i].empNo);

        printf("Name: ");
        // Clear input buffer before reading a string with spaces
        getchar(); 
        fgets(emp[i].name, sizeof(emp[i].name), stdin);
        // Remove the trailing newline character added by fgets
        emp[i].name[strcspn(emp[i].name, "\n")] = '\0';

        printf("Salary: ");
        scanf("%f", &emp[i].salary);
    }

    // Find the highest salary
    maxSalary = emp[0].salary;
    for (i = 1; i < n; i++) {
        if (emp[i].salary > maxSalary) {
            maxSalary = emp[i].salary;
        }
    }

    // Display all employee(s) matching the highest salary
    printf("\n--- Employee(s) with the Highest Salary (%.2f) ---\n", maxSalary);
    for (i = 0; i < n; i++) {
        if (emp[i].salary == maxSalary) {
            printf("Employee Number : %d\n", emp[i].empNo);
            printf("Name            : %s\n", emp[i].name);
            printf("Salary          : %.2f\n", emp[i].salary);
            printf("-------------------------------------------------\n");
        }
    }

    return 0;
}

# Output:
<img width="582" height="666" alt="Screenshot 2026-12-12 122647" src="https://github.com/user-attachments/assets/f5504aa5-5524-45fa-b9ab-2dae95e82d9a" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:#include <stdio.h>

// Define the Date structure
struct Date {
    int day;
    int month;
    int year;
};

// Function prototypes
int isLeapYear(int year);
int getDaysInMonth(int month, int year);
void calculateAge(struct Date *birth, struct Date *current, struct Date *age);

int main() {
    struct Date birthDate, currentDate, age;

    // Input birth date
    printf("Enter Birth Date (DD MM YYYY): ");
    scanf("%d %d %d", &birthDate.day, &birthDate.month, &birthDate.year);

    // Input current date
    printf("Enter Current Date (DD MM YYYY): ");
    scanf("%d %d %d", &currentDate.day, &currentDate.month, &currentDate.year);

    // Basic validation to ensure current date is after birth date
    if (currentDate.year < birthDate.year || 
       (currentDate.year == birthDate.year && currentDate.month < birthDate.month) ||
       (currentDate.year == birthDate.year && currentDate.month == birthDate.month && currentDate.day < birthDate.day)) {
        printf("\nError: Current date cannot be earlier than birth date.\n");
        return 1;
    }

    // Pass structures by reference using the address-of (&) operator
    calculateAge(&birthDate, &currentDate, &age);

    // Display the result
    printf("\nPresent Age: %d years, %d months, and %d days.\n", age.year, age.month, age.day);

    return 0;
}

// Helper function to check for a leap year
int isLeapYear(int year) {
    return (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
}

// Helper function to get the exact number of days in a given month
int getDaysInMonth(int month, int year) {
    int daysInMonth[] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    
    if (month == 2 && isLeapYear(year)) {
        return 29;
    }
    return daysInMonth[month];
}

// Function receiving structures by reference (pointers)
void calculateAge(struct Date *birth, struct Date *current, struct Date *age) {
    int d = current->day;
    int m = current->month;
    int y = current->year;

    // 1. Borrow days from the previous month if birth day is greater than current day
    if (birth->day > d) {
        m--; // Move back one month
        if (m == 0) {
            m = 12;
            y--;
        }
        d += getDaysInMonth(m, y); // Add exact days of that previous month
    }

    // 2. Borrow months from the previous year if birth month is greater than current month
    if (birth->month > m) {
        y--;      // Move back one year
        m += 12;  // Add 12 months
    }

    // 3. Calculate final differences and store them directly in the 'age' structure
    age->day = d - birth->day;
    age->month = m - birth->month;
    age->year = y - birth->year;
}

# Output:
<img width="410" height="158" alt="Screenshot 2026-12-12 122828" src="https://github.com/user-attachments/assets/9cd0f128-068a-4c3e-a410-95c9664c87b8" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
#include <stdio.h>

// Define a union with shared memory for an int and a char
union Data {
    int num;
    char ch;
};

int main() {
    union Data data;        // Declare a union variable
    union Data *ptr = &data; // Declare a pointer to the union

    // Store an integer value using the pointer
    ptr->num = 65;

    // Display the value in both formats
    printf("Integer format: %d\n", ptr->num);
    printf("Character format: %c\n", ptr->ch);

    return 0;
}

# Output:
<img width="328" height="157" alt="Screenshot 2026-12-12 122936" src="https://github.com/user-attachments/assets/f9f78b5a-7e7d-4c2b-bee3-1c79230d7be2" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.



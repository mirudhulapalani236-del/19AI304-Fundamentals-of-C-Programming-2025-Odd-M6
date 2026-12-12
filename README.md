<img width="582" height="666" alt="Screenshot 2026-12-12 122647" src="https://github.com/user-attachments/assets/0c5fd264-e863-4f7e-b502-6ff6e5be9190" /><img width="582" height="666" alt="Screenshot 2026-12-12 122647" src="https://github.com/user-attachments/assets/213d9abb-8cf2-4bac-a1ba-890db7cca8b3" /># 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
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

// Function declaration: takes an int parameter, returns nothing (void)
void trackSum(int num);

int main() {
    // Calling the function multiple times with different arguments
    trackSum(10);
    trackSum(20);
    trackSum(30);

    return 0;
}

// Function definition
void trackSum(int num) {
    // Static variable initialized only once during the first function call
    static int runningTotal = 0; 
    
    runningTotal += num;
    
    printf("Added %d | Current Running Total: %d\n", num, runningTotal);
}

# Output:
<img width="347" height="152" alt="Screenshot 2026-12-12 122021" src="https://github.com/user-attachments/assets/bb80a87f-e705-401a-90bd-2211c909c2c5" />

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
    int choice, num1, num2, result;

    // Declare and initialize an array of function pointers
    int (*operations[4])(int, int) = {add, subtract, multiply, divide};

    // Display menu
    printf("Select an arithmetic operation:\n");
    printf("0: Add\n");
    printf("1: Subtract\n");
    printf("2: Multiply\n");
    printf("3: Divide\n");
    printf("Enter your choice (0-3): ");
    scanf("%d", &choice);

    // Validate choice
    if (choice < 0 || choice > 3) {
        printf("Invalid choice! Please select a number between 0 and 3.\n");
        return 1;
    }

    // Get two integers from the user
    printf("Enter two integers: ");
    scanf("%d %d", &num1, &num2);

    // Handle division by zero
    if (choice == 3 && num2 == 0) {
        printf("Error: Division by zero is not allowed.\n");
        return 1;
    }

    // Call the chosen function using the function pointer array
    result = operations[choice](num1, num2);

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
<img width="513" height="257" alt="Screenshot 2026-12-12 122205" src="https://github.com/user-attachments/assets/5649a7ba-a498-4ac6-94cf-e95ddae9870c" />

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

// Step 2: Define the Employee structure
struct Employee {
    int emp_no;
    char name[50];
    float salary;
};

int main() {
    int n, i;
    float max_salary;

    // Step 3: Read number of employees
    printf("Enter the number of employees: ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Invalid number of employees.\n");
        return 1;
    }

    // Step 4: Declare an array of structures
    struct Employee emp[n];

    // Step 5: Read details for each employee
    for (i = 0; i < n; i++) {
        printf("\nEnter details for Employee %d:\n", i + 1);
        printf("Employee Number: ");
        scanf("%d", &emp[i].emp_no);
        
        printf("Name: ");
        scanf(" %[^\n]", emp[i].name); // Reads full name including spaces
        
        printf("Salary: ");
        scanf("%f", &emp[i].salary);
    }

    // Step 6: Find the highest salary
    max_salary = emp[0].salary;
    for (i = 1; i < n; i++) {
        if (emp[i].salary > max_salary) {
            max_salary = emp[i].salary;
        }
    }

    // Step 7: Display all employees who have the highest salary
    printf("\n--- Employee(s) with the Highest Salary ---\n");
    for (i = 0; i < n; i++) {
        if (emp[i].salary == max_salary) {
            printf("Employee No : %d\n", emp[i].emp_no);
            printf("Name        : %s\n", emp[i].name);
            printf("Salary      : %.2f\n\n", emp[i].salary);
        }
    }

    return 0;
}

# Output:
<img width="582" height="666" alt="Screenshot 2026-12-12 122647" src="https://github.com/user-attachments/assets/95ac343b-3bed-400f-aa5a-fb6cba12ad70" />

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
# Program:
#include <stdio.h>

// Structure to represent a date
struct Date {
    int day;
    int month;
    int year;
};

// Structure to hold both dates and the resulting age
struct PersonAge {
    struct Date dob;
    struct Date current;
    int ageYears;
    int ageMonths;
    int ageDays;
};

// Helper function to check for leap years
int isLeapYear(int year) {
    return (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
}

// Helper function to get the number of days in a specific month
int getDaysInMonth(int month, int year) {
    int daysInMonth[] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    if (month == 2 && isLeapYear(year)) {
        return 29;
    }
    return daysInMonth[month];
}

// Function to calculate age (receives structure by reference via pointer)
void calculateAge(struct PersonAge *p) {
    int d1 = p->dob.day;
    int m1 = p->dob.month;
    int y1 = p->dob.year;

    int d2 = p->current.day;
    int m2 = p->current.month;
    int y2 = p->current.year;

    // If current day is smaller than birth day, borrow days from the previous month
    if (d2 < d1) {
        int prevMonth = (m2 == 1) ? 12 : m2 - 1;
        int prevYear = (m2 == 1) ? y2 - 1 : y2;
        d2 += getDaysInMonth(prevMonth, prevYear);
        m2 -= 1;
    }

    // If current month is smaller than birth month, borrow 12 months from the current year
    if (m2 < m1) {
        m2 += 12;
        y2 -= 1;
    }

    // Store the calculated values directly into the structure via the pointer
    p->ageDays = d2 - d1;
    p->ageMonths = m2 - m1;
    p->ageYears = y2 - y1;
}

int main() {
    struct PersonAge person;

    // Input Birth Date
    printf("Enter Date of Birth (DD MM YYYY): ");
    scanf("%d %d %d", &person.dob.day, &person.dob.month, &person.dob.year);

    // Input Current Date
    printf("Enter Current Date (DD MM YYYY): ");
    scanf("%d %d %d", &person.current.day, &person.current.month, &person.current.year);

    // Basic validation to ensure current date is not before birth date
    if (person.current.year < person.dob.year ||
       (person.current.year == person.dob.year && person.current.month < person.dob.month) ||
       (person.current.year == person.dob.year && person.current.month == person.dob.month && person.current.day < person.dob.day)) {
        printf("\nError: Current date cannot be earlier than the birth date.\n");
        return 1;
    }

    // Pass the address of the structure (&person) to simulate pass-by-reference
    calculateAge(&person);

    // Display Result
    printf("\nPresent Age: %d Years, %d Months, and %d Days\n", 
           person.ageYears, person.ageMonths, person.ageDays);

    return 0;
}

# Output:
<img width="410" height="158" alt="Screenshot 2026-12-12 122828" src="https://github.com/user-attachments/assets/56394c88-9bef-435d-a68b-96faca57c899" />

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

// Define a union with an integer and a character
union Data {
    int i;
    char c;
};

int main() {
    union Data d;          // Declare a union variable
    union Data *ptr = &d;  // Declare a pointer to the union and assign its address

    // Store an integer value using the arrow (->) operator
    // 65 is the ASCII value for 'A'
    ptr->i = 65;

    // Display the value in both formats
    printf("Integer format : %d\n", ptr->i);
    printf("Character format: %c\n", ptr->c);

    return 0;
}

# Output:
<img width="328" height="157" alt="Screenshot 2026-12-12 122936" src="https://github.com/user-attachments/assets/6f5e7f25-c443-4dcf-b11f-6ddbfb529eba" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.



#include <stdio.h>

#define MAX_STUDENTS 100
#define SUBJECTS 5

void readMarks(int marks[][SUBJECTS], int n);
void displayResults(int marks[][SUBJECTS], int n);
void showClassSummary(int marks[][SUBJECTS], int n);
float calculateAverage(int total);
char findGrade(float average);

int main(void)
{
    int marks[MAX_STUDENTS][SUBJECTS];
    int n, choice, entered = 0;

    printf("========================================\n");
    printf("     STUDENT MARKS ANALYSIS SYSTEM\n");
    printf("========================================\n");
    printf("Enter number of students (1-%d): ", MAX_STUDENTS);

    if (scanf("%d", &n) != 1 || n < 1 || n > MAX_STUDENTS) {
        printf("Invalid number of students. Restart the program.\n");
        return 1;
    }

    do {
        printf("\n--------------- MAIN MENU ---------------\n");
        printf("1. Enter student marks\n");
        printf("2. Display student results\n");
        printf("3. Display class summary\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");

        if (scanf("%d", &choice) != 1) {
            printf("Invalid input.\n");
            return 1;
        }

        switch (choice) {
            case 1:
                readMarks(marks, n);
                entered = 1;
                break;
            case 2:
                if (entered)
                    displayResults(marks, n);
                else
                    printf("Please enter marks first.\n");
                break;
            case 3:
                if (entered)
                    showClassSummary(marks, n);
                else
                    printf("Please enter marks first.\n");
                break;
            case 4:
                printf("Thank you for using the system.\n");
                break;
            default:
                printf("Invalid choice. Please select 1 to 4.\n");
        }
    } while (choice != 4);

    return 0;
}

void readMarks(int marks[][SUBJECTS], int n)
{
    int i, j;
    for (i = 0; i < n; i++) {
        printf("\nEnter marks for Student %d (0-100):\n", i + 1);
        for (j = 0; j < SUBJECTS; j++) {
            do {
                printf("Subject %d: ", j + 1);
                if (scanf("%d", &marks[i][j]) != 1) {
                    printf("Invalid input. Restart the program.\n");
                    return;
                }
                if (marks[i][j] < 0 || marks[i][j] > 100)
                    printf("Marks must be between 0 and 100. Try again.\n");
            } while (marks[i][j] < 0 || marks[i][j] > 100);
        }
    }
    printf("\nMarks entered successfully.\n");
}

float calculateAverage(int total)
{
    return (float)total / SUBJECTS;
}

char findGrade(float average)
{
    if (average >= 90) return 'A';
    else if (average >= 80) return 'B';
    else if (average >= 70) return 'C';
    else if (average >= 60) return 'D';
    else if (average >= 50) return 'E';
    else return 'F';
}

void displayResults(int marks[][SUBJECTS], int n)
{
    int i, j, total;
    float average;

    printf("\nSTUDENT RESULT DETAILS\n");
    printf("---------------------------------------------------------------\n");
    printf("Student  S1   S2   S3   S4   S5   Total   Average   Grade\n");
    printf("---------------------------------------------------------------\n");

    for (i = 0; i < n; i++) {
        total = 0;
        for (j = 0; j < SUBJECTS; j++)
            total += marks[i][j];

        average = calculateAverage(total);
        printf("%-8d", i + 1);
        for (j = 0; j < SUBJECTS; j++)
            printf("%-5d", marks[i][j]);
        printf("%-8d%-10.2f%c\n", total, average, findGrade(average));
    }
    printf("---------------------------------------------------------------\n");
}

void showClassSummary(int marks[][SUBJECTS], int n)
{
    int i, j, total, highest = -1, lowest = 501;
    int highestStudent = 0, lowestStudent = 0;
    float average, classTotal = 0;

    for (i = 0; i < n; i++) {
        total = 0;
        for (j = 0; j < SUBJECTS; j++)
            total += marks[i][j];

        average = calculateAverage(total);
        classTotal += average;

        if (total > highest) {
            highest = total;
            highestStudent = i + 1;
        }
        if (total < lowest) {
            lowest = total;
            lowestStudent = i + 1;
        }
    }

    printf("\nCLASS SUMMARY\n");
    printf("Total students       : %d\n", n);
    printf("Class average        : %.2f\n", classTotal / n);
    printf("Highest total        : %d (Student %d)\n", highest, highestStudent);
    printf("Lowest total         : %d (Student %d)\n", lowest, lowestStudent);
    printf("Maximum possible     : %d\n", SUBJECTS * 100);
}

 

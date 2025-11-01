#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct BookNode {
    int studentID;
    int bookID;
    char bookTitle[100];
    char dateOfIssue[20];
    struct BookNode *next;
};

typedef struct BookNode BookNode;

// Function to create a new node
BookNode* createNode(int studentID, int bookID, char *bookTitle, char *dateOfIssue) {
    BookNode *newNode = (BookNode*)malloc(sizeof(BookNode));
    newNode->studentID = studentID;
    newNode->bookID = bookID;
    strcpy(newNode->bookTitle, bookTitle);
    strcpy(newNode->dateOfIssue, dateOfIssue);
    newNode->next = NULL;
    return newNode;
}

// Insert node (Issue a book)
void issueBook(BookNode **head, int studentID, int bookID, char *bookTitle, char *dateOfIssue) {
    BookNode *newNode = createNode(studentID, bookID, bookTitle, dateOfIssue);
    newNode->next = *head;
    *head = newNode;
    printf("Book issued successfully!\n");
}

// Delete node (Return a book)
void returnBook(BookNode **head, int bookID) {
    BookNode *temp = *head, *prev = NULL;

    while (temp != NULL && temp->bookID != bookID) {
        prev = temp;
        temp = temp->next;
    }

    if (temp == NULL) {
        printf("Book with ID %d not found.\n", bookID);
        return;
    }

    if (prev == NULL)
        *head = temp->next;
    else
        prev->next = temp->next;

    free(temp);
    printf("Book returned successfully!\n");
}

// Search borrowed books by student ID
void searchByStudentID(BookNode *head, int studentID) {
    int found = 0;
    while (head != NULL) {
        if (head->studentID == studentID) {
            printf("Book ID: %d | Title: %s | Date of Issue: %s\n", 
                   head->bookID, head->bookTitle, head->dateOfIssue);
            found = 1;
        }
        head = head->next;
    }
    if (!found)
        printf("No books found for Student ID %d.\n", studentID);
}

// Display all borrowing history
void displayAll(BookNode *head) {
    if (head == NULL) {
        printf("No books borrowed.\n");
        return;
    }
    printf("\n--- Borrowing History ---\n");
    while (head != NULL) {
        printf("Student ID: %d | Book ID: %d | Title: %s | Date of Issue: %s\n",
               head->studentID, head->bookID, head->bookTitle, head->dateOfIssue);
        head = head->next;
    }
}

// Count total books borrowed
int countBooks(BookNode *head) {
    int count = 0;
    while (head != NULL) {
        count++;
        head = head->next;
    }
    return count;
}

// Clone borrowing history (deep copy)
BookNode* cloneList(BookNode *head) {
    if (head == NULL)
        return NULL;

    BookNode *newHead = createNode(head->studentID, head->bookID, head->bookTitle, head->dateOfIssue);
    BookNode *currentNew = newHead;
    BookNode *currentOld = head->next;

    while (currentOld != NULL) {
        currentNew->next = createNode(currentOld->studentID, currentOld->bookID, currentOld->bookTitle, currentOld->dateOfIssue);
        currentNew = currentNew->next;
        currentOld = currentOld->next;
    }

    return newHead;
}

// Main menu
int main() {
    BookNode *head = NULL;
    BookNode *clone = NULL;
    int choice, studentID, bookID;
    char bookTitle[100], dateOfIssue[20];

    do {
        printf("\n===== Library Book Borrowing System =====\n");
        printf("1. Issue a new book\n");
        printf("2. Return a book\n");
        printf("3. Search borrowed books by student ID\n");
        printf("4. Display all borrowing history\n");
        printf("5. Clone borrowing history\n");
        printf("6. Count total books borrowed\n");
        printf("7. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1:
                printf("Enter Student ID: ");
                scanf("%d", &studentID);
                printf("Enter Book ID: ");
                scanf("%d", &bookID);
                printf("Enter Book Title: ");
                scanf(" %[^\n]", bookTitle);
                printf("Enter Date of Issue: ");
                scanf(" %[^\n]", dateOfIssue);
                issueBook(&head, studentID, bookID, bookTitle, dateOfIssue);
                break;
            case 2:
                printf("Enter Book ID to return: ");
                scanf("%d", &bookID);
                returnBook(&head, bookID);
                break;
            case 3:
                printf("Enter Student ID: ");
                scanf("%d", &studentID);
                searchByStudentID(head, studentID);
                break;
            case 4:
                displayAll(head);
                break;
            case 5:
                clone = cloneList(head);
                printf("Cloned borrowing history created successfully!\n");
                displayAll(clone);
                break;
            case 6:
                printf("Total books borrowed: %d\n", countBooks(head));
                break;
            case 7:
                printf("Exiting program.\n");
                break;
            default:
                printf("Invalid choice.\n");
        }
    } while (choice != 7);

    return 0;
}

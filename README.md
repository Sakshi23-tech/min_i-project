#include <stdio.h>
#include <string.h>

struct Patient {
    char name[50];
    int age;
    char problem[100];
    char location[100];
};

struct Ambulance {
    int id;
    char driver[50];
    int available;
};

struct Ambulance amb[3] = {
    {101, "Ramesh", 1},
    {102, "Suresh", 1},
    {103, "Mahesh", 1}
};

// Save patient to file
void saveToFile(struct Patient p) {
    FILE *fp = fopen("patients.txt", "a");

    if(fp == NULL) {
        printf("Error opening file!\n");
        return;
    }

    fprintf(fp, "Name: %s\nAge: %d\nProblem: %s\nLocation: %s\n----------------------\n",
            p.name, p.age, p.problem, p.location);

    fclose(fp);
}

// Read all records
void viewRecords() {
    FILE *fp = fopen("patients.txt", "r");
    char ch;

    if(fp == NULL) {
        printf("\nNo records found!\n");
        return;
    }

    printf("\n===== Previous Emergency Records =====\n");
    while((ch = fgetc(fp)) != EOF)
        putchar(ch);

    fclose(fp);
}

// Register patient
void registerPatient(struct Patient *p) {
    printf("\nEnter patient name: ");
    scanf(" %[^\n]", p->name);

    printf("Enter age: ");
    scanf("%d", &p->age);

    printf("Enter problem: ");
    scanf(" %[^\n]", p->problem);

    printf("Enter location: ");
    scanf(" %[^\n]", p->location);

    saveToFile(*p);
}

// Assign ambulance
int assignAmbulance() {
    for(int i = 0; i < 3; i++) {
        if(amb[i].available == 1) {
            amb[i].available = 0;
            return i;
        }
    }
    return -1;
}

// Hospital alert
void sendHospitalAlert(struct Patient p, int ambIndex) {
    printf("\n--- EMERGENCY ALERT ---\n");
    printf("Patient: %s\n", p.name);
    printf("Problem: %s\n", p.problem);
    printf("Location: %s\n", p.location);
    printf("Ambulance ID: %d\n", amb[ambIndex].id);
    printf("Driver: %s\n", amb[ambIndex].driver);
    printf("Hospital is ready for treatment!\n");
}

int main() {
    struct Patient p;
    int choice;

    while(1) {
        printf("\n===== EMS MENU =====");
        printf("\n1. Request Ambulance");
        printf("\n2. View Records");
        printf("\n3. Exit");
        printf("\nEnter choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1:
            {
                registerPatient(&p);
                int ambIndex = assignAmbulance();

                if(ambIndex == -1)
                    printf("\nNo ambulance available!\n");
                else {
                    printf("\nAmbulance Assigned Successfully!\n");
                    sendHospitalAlert(p, ambIndex);
                }
                break;
            }

            case 2:
                viewRecords();
                break;

            case 3:
                printf("\nExiting system...\n");
                return 0;

            default:
                printf("\nInvalid choice!\n");
        }
    }
}
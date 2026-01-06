# 🚆 Railway Reservation System (C++)

This repository contains a **menu‑driven Railway Reservation System** developed in **C++ using Object Oriented Programming (OOP)** concepts. The project manages train records and allows users to add, view, and search trains efficiently.

---

## 📌 Project Features

* Add new train records
* Display all available trains
* Search train by train number
* Uses **classes, objects, constructors, copy constructor, destructor**
* Uses **vector** for dynamic storage
* Demonstrates **static data members**

---

## 🧠 Concepts Used

* Classes & Objects
* Default, Parameterized & Copy Constructors
* Destructor
* Static Data Members
* `vector` STL
* Encapsulation
* Menu‑driven program

---

## 🧾 Source Code

```cpp
#include <iostream>
#include <cstring>
#include <vector>
using namespace std;

class Train {
private:
    int trainNumber;
    char trainName[50];
    char source[50];
    char destination[50];
    char trainTime[10];

    static int trainCount;

public:
    Train() {
        trainNumber = 0;
        strcpy(trainName, "Not Set");
        strcpy(source, "Not Set");
        strcpy(destination, "Not Set");
        strcpy(trainTime, "Not Set");
        trainCount++;
    }

    Train(int number, const char* name, const char* src,
          const char* dest, const char* time) {
        trainNumber = number;
        strcpy(trainName, name);
        strcpy(source, src);
        strcpy(destination, dest);
        strcpy(trainTime, time);
        trainCount++;
    }

    Train(const Train &t) {
        trainNumber = t.trainNumber;
        strcpy(trainName, t.trainName);
        strcpy(source, t.source);
        strcpy(destination, t.destination);
        strcpy(trainTime, t.trainTime);
        trainCount++;
    }

    ~Train() {}

    int getTrainNumber() const {
        return trainNumber;
    }

    void inputTrainDetails() {
        cout << "Enter Train Number: ";
        cin >> trainNumber;
        cin.ignore();

        cout << "Enter Train Name: ";
        cin.getline(trainName, 50);

        cout << "Enter Source: ";
        cin.getline(source, 50);

        cout << "Enter Destination: ";
        cin.getline(destination, 50);

        cout << "Enter Train Time: ";
        cin.getline(trainTime, 10);
    }

    void display(int index) const {
        cout << "\n--- Train " << index << " Details ---\n";
        cout << "Train Number : " << trainNumber << endl;
        cout << "Train Name   : " << trainName << endl;
        cout << "Source       : " << source << endl;
        cout << "Destination  : " << destination << endl;
        cout << "Train Time   : " << trainTime << endl;
    }

    static int getTrainCount() {
        return trainCount;
    }
};

int Train::trainCount = 0;

class RailwaySystem {
private:
    vector<Train> trains;

public:
    void addTrainByInput() {
        Train t;
        t.inputTrainDetails();
        trains.push_back(t);
        cout << "Train record added successfully!\n";
    }

    void displayAllTrains() const {
        if (trains.empty()) {
            cout << "No Train Records Available.\n";
            return;
        }

        cout << "\n===== All Train Records =====\n";
        for (int i = 0; i < trains.size(); i++) {
            trains[i].display(i + 1);
        }
        cout << "\nTotal Trains: " << Train::getTrainCount() << endl;
    }

    void searchTrainByNumber(int number) const {
        for (int i = 0; i < trains.size(); i++) {
            if (trains[i].getTrainNumber() == number) {
                cout << "\nTrain Found!\n";
                trains[i].display(i + 1);
                return;
            }
        }
        cout << "Train with number " << number << " not found.\n";
    }
};

int main() {
    RailwaySystem system;
    int choice;

    do {
        cout << "\n--- Railway Reservation System ---\n";
        cout << "1. Add New Train\n";
        cout << "2. Display All Trains\n";
        cout << "3. Search Train by Number\n";
        cout << "4. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

        switch (choice) {
        case 1:
            system.addTrainByInput();
            break;
        case 2:
            system.displayAllTrains();
            break;
        case 3: {
            int num;
            cout << "Enter Train Number: ";
            cin >> num;
            system.searchTrainByNumber(num);
            break;
        }
        case 4:
            cout << "Program Exited Successfully.\n";
            break;
        default:
            cout << "Invalid Choice!\n";
        }
    } while (choice != 4);

    return 0;
}
```

---

## ▶️ Sample Outputs

### ➕ Add New Train

```
Enter Train Number: 101
Enter Train Name: Rajdhani Express
Enter Source: Ahmedabad
Enter Destination: Delhi
Enter Train Time: 08:30
Train record added successfully!
```

### 📋 Display All Trains

```
===== All Train Records =====

--- Train 1 Details ---
Train Number : 101
Train Name   : Rajdhani Express
Source       : Ahmedabad
Destination  : Delhi
Train Time   : 08:30

Total Trains: 1
```

### 🔍 Search Train by Number

```
Enter Train Number: 101

Train Found!
--- Train 1 Details ---
Train Number : 101
Train Name   : Rajdhani Express
Source       : Ahmedabad
Destination  : Delhi
Train Time   : 08:30
```




⭐ If you like this project, don’t forget to star the repository!

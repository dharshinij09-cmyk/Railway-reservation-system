# Railway Reservation System

## Overview

The Railway Reservation System is a console-based application developed in C++ using Object-Oriented Programming principles. The system simulates the basic functionality of a railway reservation process, including ticket booking, berth allocation, RAC management, waiting list handling, ticket cancellation, and automatic seat reassignment.

This project demonstrates the use of Standard Template Library (STL) data structures such as vectors and queues to efficiently manage reservations and seat availability.

---

## Features

- Ticket booking with berth preference
- Lower, Middle, and Upper berth allocation
- Automatic allocation of available berths when the preferred berth is unavailable
- Lower berth preference for senior citizens
- RAC (Reservation Against Cancellation) management
- Waiting List management
- Ticket cancellation
- Automatic promotion of RAC passengers to confirmed tickets
- Automatic promotion of Waiting List passengers to RAC
- Display of booked tickets
- Display of available seats

---

## Technologies Used

- C++
- Object-Oriented Programming (OOP)
- Standard Template Library (STL)
  - Vector
  - Queue

---

## Concepts Implemented

- Classes and Objects
- Structures
- Encapsulation
- Queue Data Structure
- Vector Container
- FIFO Scheduling
- Conditional Statements
- Menu-Driven Programming

---

## Project Structure

```
Railway-Reservation-System/
│
├── RailwayReservation.cpp
└── README.md
```

---

## How to Compile

```bash
g++ RailwayReservation.cpp -o RailwayReservation
```

---

## How to Run

### Windows

```bash
RailwayReservation.exe
```

### Linux/macOS

```bash
./RailwayReservation
```

---

## Application Workflow

1. The user enters passenger details and berth preference.
2. The system checks the availability of the requested berth.
3. If the preferred berth is unavailable, another available berth is allocated.
4. If all confirmed berths are occupied, the passenger is assigned an RAC seat.
5. If RAC seats are also occupied, the passenger is placed on the Waiting List.
6. During ticket cancellation, the first RAC passenger is promoted to a confirmed seat, and the first Waiting List passenger is promoted to RAC.

---

## Sample Menu

```
Railway Reservation System Menu

1. Book Ticket
2. Cancel Ticket
3. Print Booked Tickets
4. Print Available Tickets
0. Exit
```

---

## Future Enhancements

- File handling for persistent data storage
- Database integration
- User authentication
- Administrator module
- Graphical User Interface (GUI)
- Online reservation support
- Passenger search and filtering
- Dynamic seat configuration

---

## Learning Outcomes

This project provided practical experience in:

- Object-Oriented Programming using C++
- Implementation of queue-based seat allocation
- Effective use of STL containers
- Designing menu-driven applications
- Managing real-world reservation workflows
- Applying data structures to solve practical problems

---

## Note

The number of sleeper, RAC, and waiting list seats has been intentionally kept small to simplify the simulation and demonstrate the reservation workflow.

---

## Author

**Dharshini J**

Bachelor of Engineering in Electronics and Communication Engineering (ECE)

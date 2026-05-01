Traffic Signal Management System (C Version)

Overview

This project is a simple Traffic Signal Management System implemented in C. It simulates how vehicles are handled at a traffic signal using queue data structures, with special priority given to emergency vehicles.

The system ensures that priority vehicles like ambulances, fire trucks, and police vehicles are allowed to pass first, followed by normal vehicles.

 Features

*  Add vehicles to the traffic signal
*  Priority handling for emergency vehicles
*  Signal control to allow vehicles to pass
*  Display current queue status
*  Prevent overflow when queue is full

Concepts Used

* Queue (FIFO - First In First Out)
* Structures in C
* Arrays
* String handling (`strcmp`, `strcpy`)
* Conditional logic

 How It Works

Two queues are maintained:

  Priority Queue → For ambulance, firetruck, police
  Normal Queue → For car, bike, etc.

 When signal turns GREEN:

  1. Priority queue is checked first
  2. If empty, normal queue is processed

Menu Options
1. Vehicle Arrives
2. Signal GREEN (Allow Vehicle)
3. Display Queues
4. Exit


Sample Input

Enter vehicle name: ambulance
Enter vehicle name: car
Enter vehicle name: bike

Sample Output

ambulance arrived at signal.
car arrived at signal.
bike arrived at signal.

Signal is GREEN...
PRIORITY PASS: ambulance

Signal is GREEN...
NORMAL PASS: car

How to Run

Step 1: Compile

gcc main.c -o traffic.exe

Step 2: Execute

traffic.exe

Limitations

* Maximum queue size is limited to 10 vehicles
* No real-time traffic simulation
* No graphical interface (console-based only)


Future Improvements

* Increase queue size dynamically
* Add traffic timer simulation
* Implement GUI version
* Add multiple traffic signals

Author

Uppaluri Disowja Spoorthi Sri

License

This project is for educational purposes.

# HOTEL-MANAGEMENT-SYSTEM-project

Hotel Management System 
 
The Hotel Management System is designed to efficiently manage reservations, room types, client information, and 
departmental operations within a hotel or resort. Key components include: 
 
1. Reservationable Interface: Defines constants (VAT, MAX_Reservation) and methods (book(), calculate Total()) 
implemented by Reservation and Resort. 
 
2. Reservation: Manages reservations with attributes like ID, client, status, and methods for booking and cost calculation. 
 
3. Resort: Represent the resort with attributes: name, amenities, and capacity. Implements Reservationable with methods 
for booking and cost handling. 
 
4. Client: Stores client information such as ID, name, email, and phone number. 
 
5. Department: abstract class Represents service areas within the Reservation, detailing available units, costs, and status. 
 
6. Room: A base class that Have subclasses :StandardRoom and DeluxeRoom, including attributes for bed categories. 
 
7. Suite: Includes room count, guest capacity, and additional services 
 
This system streamlines hotel management by providing a flexible framework for handling reservations, room 
availability, and client services, ultimately enhancing operational efficiency and guest experience.

# 🎉 Event Management Booking System (OOP – Python)

## 📌 Overview

This project is a console-based **Event Management Booking System** developed using Object-Oriented Programming (OOP) in Python.

The system manages event bookings while preventing scheduling conflicts and ensuring proper validation of customer data. It allows users to add, search, display, and save event bookings in a structured manner.

The project focuses on applying OOP principles to solve real-world booking management problems.

---

## 🚀 Features

* Add multiple event bookings
* Prevent booking clashes (same date & same location)
* Validate Pakistani contact numbers (11 digits, starting with 03)
* Ensure event date is in the future
* View all bookings
* Search booking by client name (case-insensitive)
* Save booking records to a text file

---

## 🛠️ Technologies Used

* Python
* Object-Oriented Programming (OOP)
* datetime module
* File Handling
* Lists & Dictionaries

---

## 📊 Workflow

User Input
Contact Validation
Future Date Validation
Booking Clash Check
Store Event Object
Display Bookings
Search by Client Name
Save to Text File

---

## 🧠 OOP Concepts Applied

Encapsulation – Client data is stored using private attributes with controlled access.

Composition – An Event object contains a Client object (HAS-A relationship).

Modular Design – Separate classes manage different responsibilities (Client, Event, BookingManager).

---

## ⚙️ System Structure

Client Class – Stores client name, contact, and event preferences.

Event Class – Stores event type, date, location, and associated client.

BookingManager Class – Manages all bookings, prevents conflicts, handles searching and file saving.

---

## 📈 Key Implementation Points

* Prevents double booking at the same venue and date.
* Validates user input to reduce logical errors.
* Uses list of objects to store event data.
* Saves structured booking data into a persistent text file.

---

## 📌 Future Improvements

* Add update and delete booking functionality
* Integrate a database instead of text file
* Develop a GUI version
* Add billing and invoice generation
* Implement user authentication

---

## 📂 Project Structure

├── event_booking.py
├── bookings.txt
├── README.md



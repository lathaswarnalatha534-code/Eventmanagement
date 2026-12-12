# Event Management System

A beginner-friendly Java Maven Servlet web application for managing events and registrations.

## Features
- View available events with dates, times, venues and descriptions.
- Register participants for an event.
- Add new events.
- Delete events.
- View the participant registration list.

## Requirements
- JDK 17 or later
- Maven 3.8+
- Apache Tomcat 10.1+

## Run
1. Extract the ZIP.
2. Open the project folder containing `pom.xml` in your IDE.
3. Run `mvn clean package`.
4. Deploy `target/EventManagementSystem.war` to Tomcat 10.1+.
5. Open `http://localhost:8080/EventManagementSystem/events`.

## Notes
- Uses Jakarta Servlet 6.0 and therefore requires Tomcat 10.1+.
- This demonstration stores events and registrations in memory. Data resets when the server restarts.
- The Add/Delete event controls are demo admin functions and are not protected by authentication.
- No database is required.

# Project Overview

RideConnect represents a transformative approach to local travel, offering a community-driven platform specifically designed to tackle transportation challenges within the Comox Valley, Courtenay, and Campbell River regions. It is an innovative ride-sharing app that reimagines the concept of community-based travel. Unlike traditional ride-sharing services, RideConnect is designed around a peer-to-peer model that allows regular community members to share their extra seats with others who are heading in the same direction. This project is not just about getting from point A to point B but about fostering connections, building community, and promoting sustainable travel habits. This revolutionary app serves as a comprehensive solution, nurturing local connectivity by delivering an alternative transportation option that is not only cost-effective and reliable but also champions environmental sustainability. RideConnect is built with user-centric features, an efficient admin panel, and a strong emphasis on security, ensuring a seamless and safe user experience. The platform's mission extends beyond fulfilling immediate transportation needs; it is committed to fostering a more interconnected, innovative, and environmentally conscious local transportation ecosystem. The target audience includes local residents and commuters seeking reliable and flexible transportation solutions.

# User Stories

* As a daily commuter in the Comox Valley, I want to quickly find alternative rides during the ongoing bus service strike so that I can maintain my daily routine without disruption and avoid the stress of transportation changes.
* As an eco-conscious driver, I want to offer my extra car seats to others for shared journeys so that I can contribute to reducing carbon emissions and share travel costs, making each trip more sustainable and economical.
* As a new resident in Courtenay, I want to connect with locals by sharing rides so that I can explore community events, make new friends, and integrate into the community more seamlessly.
* As a student looking for cost-effective travel options, I want a ride-sharing app that offers flexible payment methods so that I can manage my limited travel budget more efficiently.
* As someone who cares a lot about safety, I want to make sure that every driver and passenger is checked properly, so I can feel safe and trust RideConnect every time I share a ride.

# Feature Prioritization

## Must-Haves
These features are critical for the MVP to function and fulfill its basic purpose:
* User Registration and Verification: Secure sign-up process for all users with verification, especially for drivers including license and vehicle checks.
* Ride Posting: Ability for drivers to list rides, including details like departure time, route, and available seats.
* Ride Searching and Booking: Functionality for passengers to search for rides based on their location and destination, and to book available rides.
* Payment Processing: Secure and flexible payment options, including fare splitting among passengers.
* Loyalty Points and Rewards: A system to reward frequent users with points that can be redeemed for discounts or free rides.

## Should-Haves
Important features that enhance usability and user experience but are not critical for the launch:

* Real-Time Ride Tracking: Allows passengers to track their ride in real-time for added safety and convenience.
* User Profile Customization: Enables users to personalize their profiles with interests, preferences, and vehicle details.
* Rating and Review System: A mechanism for users to rate and review each other post-ride to build trust and ensure quality.

## Could-Haves
Features that could further improve the service and distinguish it from competitors, to be considered after successful MVP launch:

* In-App Messaging: Direct communication channel between riders and drivers for better coordination.
* Community Features: Tools for users to connect over shared interests, arrange rides to events, or create regular carpool groups.
* Advanced Payment Options: Including subscription models or advanced booking with dynamic pricing.
* Customizable Alerts and Notifications: Improves user engagement and retention by keeping users informed about relevant ride opportunities and updates, tailored to their preferences and interests.
* Community Event Carpooling Feature: Fosters a sense of community and engagement by linking ridesharing with local events. This feature has the potential to differentiate RideConnect in the market but requires integration with community calendars and sophisticated ride matching algorithms.

## Won't-Haves 
Features that are not essential for the initial version of the product and could potentially divert focus from the core functionalities:
* Advanced Analytics for Users: Offering detailed environmental impact savings or ride-sharing behavior analytics. While beneficial for user engagement and promoting sustainable practices, this feature can be developed after establishing the core functionalities.
# Wireframes
![RideConnect-Home](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pi
![sign-up drivers](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/bed258e4-96ec-4cdc-84a1-4c2d7ff86285)
ll
![sign-up rider](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/3d1b172a-e343-46b1-aec8-5f4ed5fc4a81)
airenu/assets/113142647/39560087-b934-405f-916c-d8732b78324e)
![RideConnect-Login](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/9bc0d175-3075-47f5-b147-5e1655736299)
![Admin-dashboard](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/e470b000-e23a-4392-a73f-c39de6e7b7f8)
![Admin-userlist](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/8fcf8b0a-d40b-4d74-92f6-8bab6e28f47b)
![Admin-issues](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/8153f2e4-f01b-4252-a9f8-88a7f765ac8e)
![Admin-newsignup](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/bb4c5640-2159-4d28-b011-654def53c02f)

# Data Model:
### Entities and Attributes:

### Users

* UserID (Primary Key, PK)
* Email
* Password
* FullName
* PhoneNumber
* UserType (Driver, Passenger)
* DateJoined

### Rides

* RideID (PK)
* DriverID (Foreign Key, FK to Users)
* DepartureTime
* DepartureLocation
* ArrivalLocation
* AvailableSeats
* Status (Active, Completed, Cancelled)

### Bookings

* BookingID (PK)
* RideID (FK to Rides)
* PassengerID (FK to Users)
* Status (Booked, Completed, Cancelled)
* BookingTime

### Payments

* PaymentID (PK)
* BookingID (FK to Bookings)
* Amount
* PaymentMethod
* PaymentStatus (Paid, Pending, Failed)
* PaymentTime

### Vehicles

* VehicleID (PK)
* DriverID (FK to Users)
* Make
* Model
* Year
* LicensePlate
* RegistrationDetails

### Reviews

* ReviewID (PK)
* RideID (FK to Rides)
* AuthorID (FK to Users, as reviewer)
* SubjectID (FK to Users, as reviewee)
* Rating
* Comment
* DatePosted

### LoyaltyPoints

* LoyaltyID (PK)
* UserID (FK to Users)
* PointsEarned
* PointsRedeemed
* LastUpdated

### Relationships:

* Users to Rides: One-to-Many. A driver (user) can offer multiple rides.
* Rides to Bookings: One-to-Many. A ride can have multiple passengers (bookings).
* Users to Bookings: Many-to-Many. Passengers (users) can have multiple bookings, and each booking is linked to one passenger.
* Bookings to Payments: One-to-One. Each booking has one payment transaction.
* Users to Vehicles: One-to-Many. A driver can have multiple vehicles registered.
* Rides to Reviews: One-to-Many. A ride can have multiple reviews from different passengers.
* Users to LoyaltyPoints: One-to-One. Each user has a loyalty points account where points are accumulated and redeemed.

# Tech Stack:
### Hardware
* Development Computers (PC): Universal compatibility and sufficient processing power make PCs ideal for the diverse tasks involved in web and software development.
* Testing Devices (Various smartphones and tablets): Essential for ensuring the application delivers a consistent and responsive user experience across different devices and operating systems, addressing the wide user base's needs.
### Software Programs

* Adobe Photoshop: Industry-standard tool for image editing and optimization, crucial for preparing visuals that are both appealing and performant on web platforms.
* Adobe XD: Powerful for wireframing and prototyping, enabling rapid iteration and testing of user interface designs.
* Adobe Illustrator: Best for creating scalable vector graphics, ensuring that icons and logos maintain quality across all screen resolutions and sizes.
* Visual Studio Code: A versatile code editor with extensive support for web technologies, debugging, and version control, enhancing developer productivity.
* XAMPP/MAMP: Simplifies the development environment setup by bundling PHP, MySQL, and Apache, allowing for easy local testing and development.
* PHPMyAdmin: Provides a user-friendly web interface for managing MySQL databases, facilitating data administration without deep command-line knowledge.

### SaaS (Software as a Service)
* GitHub: Essential for version control and collaboration, enabling teams to manage code changes, review contributions, and track issues efficiently.
* Trello: Offers a flexible, visual way to manage project tasks and milestones, fostering agile development practices.
* Toggl: Useful for time tracking and project management, helping teams to monitor development efforts and maintain project timelines.
### Cloud Services
* AWS: Provides a scalable, reliable infrastructure for hosting web applications, databases, and handling potential integrations with continuous integration and deployment pipelines. Its global presence ensures high availability and performance.
### Technologies
* HTML/CSS/JavaScript: The foundational technologies for building web applications, ensuring structure, style, and functionality.
* Sass/SCSS: Enhances CSS with variables, nested rules, and mixins, making styling more maintainable and modular.
* Bootstrap: Offers a framework for developing responsive and mobile-first web pages quickly, thanks to its pre-designed UI components.
* PHP: A widely used server-side language, ideal for dynamic content and database interactions, offering a rich ecosystem and comprehensive documentation.
* MySQL: A reliable and scalable relational database management system, perfect for handling the data storage needs of a platform like RideConnect


# MVP Timeline
## February (Weeks 1-4): MVP Plan for RideConnect
### Week 1: MVP Planning and Design Completion and Backend Setup 
* Detailing MVP functionalities and tech stack.
* Beginning moodboard creation and wireframe design.
* Finalizing mockups and UI designs.
* Setting up the PHP environment and MySQL database.
### Week 2-3: MVP Frontend and Backend Development
* Backend development, database setup.
* Frontend development with HTML, CSS, JavaScript, and Bootstrap.
* Initial feature implementation.
* Developing user registration and authentication systems.
### Week 4 (Feb 22-28): MVP Functional Development
* Developing the dashboard for admin, user and vehicle management.
* Implementing ride posting and searching functionalities.
* Feature completion, MVP testing and refinements.
* Final adjustments, deployment preparation.
* MVP launch.
# Challenges and Risks
### Development Delays
* Challenge: Potential delays in development timelines due to unforeseen technical issues or resource constraints.
* Mitigation: Adopt agile development methodologies to allow for flexibility. Maintain a prioritized backlog to focus on delivering key functionalities first. Ensure transparent communication with stakeholders regarding progress and challenges.
### Dependency on Third-Party Services
* Challenge: Reliance on external services for maps, payment processing, or SMS notifications, which could lead to integration issues or service disruptions.
* Mitigation: Choose reputable service providers with reliable uptime records. Implement fallback mechanisms and monitor service health actively.





# Project Introduction
RideConnect represents a transformative approach to local travel, offering a community-driven platform specifically designed to tackle transportation challenges within the Comox Valley, Courtenay, and Campbell River regions. It is an innovative ride-sharing app that reimagines the concept of community-based travel. Unlike traditional ride-sharing services, RideConnect is designed around a peer-to-peer model that allows regular community members to share their extra seats with others who are heading in the same direction. This project is not just about getting from point A to point B but about fostering connections, building community, and promoting sustainable travel habits. This revolutionary app serves as a comprehensive solution, nurturing local connectivity by delivering an alternative transportation option that is not only cost-effective and reliable but also champions environmental sustainability.
At its core, RideConnect is built with user-centric features, an efficient admin panel, and a strong emphasis on security, ensuring a seamless and safe user experience. The platform's mission extends beyond fulfilling immediate transportation needs; it is committed to fostering a more interconnected, innovative, and environmentally conscious local transportation ecosystem.

## About RideConnect’ s Unique Model
Peer-to-Peer Ride Sharing:
Description: This feature empowers community members to share their journeys, offering extra seats to peers heading in the same direction, be it for work, community events, or daily errands.
Differentiation: RideConnect departs from the commercial ride-sharing model, focuses on sharing existing trips instead of commercial ride-hailing, promoting a non-commercial, community-driven experience.

Community Integration and Social Travel:
Features: Offers tools to connect users with similar interests or heading to the same events, enhancing the social aspect of travel.
Differentiation: Elevates the ride-sharing experience from merely transactional to a platform for social engagement and community building.

Flexible and Informal Arrangements:
Functionality: Users have the liberty to post their travel plans, allowing others to join with flexible conditions, such as varied timings and shared expenses.
Differentiation: In contrast to more rigid services like Lyft, RideConnect offers personalized and adaptable ride options.

Unique Payment Methods:
Options: Implements creative 'payments' such as Fare Splitting, accruing points through a "Give a Ride, Get a Ride" system, or earning Loyalty Rewards.
Differentiation: This establishes a unique economic model within the app that diverges from traditional cash or card transactions.

Rating and Review System:
A system to foster trust and ensure reliability, encouraging a safe community-driven environment.

Environmental Focus:
Goal: By promoting shared travel, the app aims to lessen traffic congestion and reduce carbon emissions, aligning with goals for environmental sustainability.
Differentiation: Unlike commercial apps, RideConnect emphasizes shared, non-commercial journeys for a greater environmental impact.

Safety and Trust:
Safety Measures: Incorporates tailored safety features such as user verification through community networks, ratings, reviews, and in-app safety tools.
Differentiation: Offers a more secure and trustworthy platform compared to the less personal networks of larger commercial platforms.

# Tech stack for RideConnect 

Hardware:
Development Computers: PC for all development and design tasks.
Testing Devices: Various smartphones and tablets with different operating systems for testing compatibility and responsiveness.
Software Programs:
Adobe Creative Suite: For creating high-fidelity designs, prototypes, and all graphical assets for the application.
* Adobe Photoshop: To edit and optimize images for the app.
* Adobe XD: For wireframing, prototyping, and designing the user interface.
* Adobe Illustrator: For creating vector-based graphics and icons.
Visual Studio Code: As a code editor for writing and editing PHP, HTML, CSS, and JavaScript code.

XAMPP/MAMPP: For setting up a local server environment that includes PHP, MySQL, and Apache server.
PHPMyAdmin: To manage MySQL databases through a web interface.

SaaS (Software as a Service):
GitHub: For version control and collaboration on the project's codebase.
Trello: For agile project management, tracking tasks, sprints, and issues.
Toggl: For tracking development time and project management, ensuring efficient time allocation and deadline adherence.
Cloud Services:
AWS: For hosting the application, database, and potentially for continuous integration and deployment services.
Technologies:
* HTML/CSS/JavaScript: For creating the front-end structure, styles, and interactivity.
* Sass/SCSS: Efficient, maintainable styling with advanced features.
* Bootstrap: For responsive design and pre-designed UI components, enhancing development speed and consistency. 
* PHP: As the server-side scripting language to handle application logic, interact with the MySQL database, and serve API endpoints.
* MySQL: As the relational database to store and retrieve all application data securely. 
 
# MVP Plan for RideConnect

Functionalities Overview with Tech Stack:
Tech Stack:
Backend: PHP for server-side logic including user authentication, and data processing.
Database: MySQL for storing user data, ride details, vehicle information, and transactions.
Frontend: HTML, CSS, and JavaScript for creating responsive and interactive web pages. Frameworks like Bootstrap or Tailwind CSS could be used for UI design to speed up development.
Version Control: Git for tracking changes and managing codebase, with GitHub as the repository hosting service.

Functionalities:
Admin Account Functionalities
1.	User Verification:
Admins have the authority to review and approve new sign-ups by verifying background checks for drivers and basic information for passengers. This includes validating driver's licenses, vehicle registration, and insurance details to ensure safety and compliance with platform standards.

2.	User Management:
The admin dashboard provides tools to manage user accounts effectively. This includes the ability to suspend users who violate the platform's terms of service or remove accounts that are fraudulent or inactive. Admins can also reactivate suspended accounts upon resolution of issues.
Driver Account Functionalities
1.	Ride Offering:
Drivers can list new rides by filling out a form with essential details such as departure time, route (including start and end locations), and the number of available seats. This information helps passengers to make informed decisions when booking rides.

2.	Vehicle Management:
A dedicated section allows drivers to add their vehicle information, including make, model, year, and any additional details that might reassure passengers, such as vehicle condition or amenities (e.g., air conditioning, extra luggage space). Drivers can update this information anytime to keep their profiles accurate and trustworthy.

3.	Ride Management:
Drivers have access to a management interface where they can see a list of their offered rides, both upcoming and past. This includes details on booked passengers, the ability to cancel upcoming rides if necessary, and view historical data on completed rides for personal record-keeping or analysis.
Passenger Account Functionalities
1.	Ride Searching:
Passengers can search for rides by specifying their current location and desired destination. Advanced filters allow narrowing down search results based on preferred departure times, ride duration estimates, or specific driver preferences (e.g., non-smoking, pet-friendly).

2.	Ride Booking:
Once a suitable ride is found, passengers can book a seat directly through the app. During the booking process, options for fare splitting with other passengers or using loyalty points towards the ride cost are presented, providing flexibility in payment methods.

3.	Payment Options:

The platform supports various payment options to accommodate different user preferences. This includes fare splitting, redeeming loyalty points, or offering a ride within a stipulated time frame as alternative payment methods.


## MVP Steps for RideConnect
1. Moodboard, Wireframes, and Mockups
Purpose: To create a cohesive visual and interactive experience for RideConnect, we start with moodboard to establish the design language, encompassing color schemes, typography, and UI elements. This phase ensures the app's aesthetic aligns with its mission of community and accessibility. Following this, wireframes lay out the app's structural blueprint, detailing the placement and functionality of components such as navigation bars, search forms, and information displays. Finally, mockups bring these elements to life, offering a detailed and polished view of the app's interface.
Tools: Adobe XD or Figma will be employed for their robust design and prototyping capabilities, facilitating collaborative design efforts and iterative feedback loops.
2. Code the MVP
Git Best Practices: Adherence to Git best practices is crucial for maintaining code integrity and facilitating collaborative development. This includes utilizing feature branching to isolate new development work, committing changes with clear, descriptive messages, and conducting thorough code reviews before merging to ensure quality and consistency.



## Main Tasks:

* PHP Environment and MySQL Database Setup: Establish the server-side environment with PHP and set up the MySQL database to store and manage application data.
* User Authentication and Management: Develop secure user registration and login processes, alongside admin functionalities for user verification and management.
* Ride Posting and Searching Functionalities: Implement the core features that allow drivers to post rides and passengers to search for them using various criteria.
* Frontend Development: Create responsive web pages using HTML, CSS, and JavaScript, ensuring a seamless and intuitive user experience.

Frontend MVP Functionalities

1.	User Registration/Login Pages: Develop secure and user-friendly forms for new users to register and existing users to log in, complete with input validations to prevent errors.
2.	Ride Offer/Search Interfaces: Design interfaces for drivers to list new rides and for passengers to search for rides, incorporating filters for location, destination, and preferences.
3.	Booking and Payment Screens: Implement UI components for booking rides, including options for fare splitting or using loyalty points or give a ride within a period.
4.	Dashboards for Ride and Vehicle Management: Create dashboards that allow users to manage their ride offers, bookings, and vehicle information, enhancing the user experience through personalized management tools.
5.	Responsive Design: Ensure the application's design is fully responsive, providing an optimal experience across various devices and screen sizes.



Backend MVP Functionalities

1.	User Authentication System: Build a robust authentication system that securely manages user registration and login, incorporating PHP sessions for maintaining user state.
2.	Database Management: Implement CRUD operations for user, ride, and vehicle data management in MySQL, ensuring efficient data retrieval, updates, and deletions.
3.	Payment and Booking Logic: Develop the backend logic to facilitate ride bookings, including fare calculations, fare splitting among passengers, and the application of loyalty points, ensuring a seamless transaction experience.

# Features and Testing Milestone Plan for RideConnect

Additional Functionalities to Implement
1.	Rating System:
Develop a feature for users to rate each other after a ride, enhancing trust and safety. This includes a star-rating system and optional feedback comments.
2.	Real-Time Ride Tracking:
Integrate a JavaScript API (like Google Maps API) to enable real-time tracking of rides. This feature allows passengers to view the driver's current location and estimated arrival time.

3.	Ride Preferences Setting:
Implement functionality for users to set preferences for their rides, such as ride type (quiet, social, networking). This feature can be used to match riders with similar preferences.

Testing Plan
•	Unit Testing: Conduct tests for individual components (like user authentication, ride booking logic) to ensure they function as expected.
•	Integration Testing: Test the interaction between different components of the application (frontend-backend integration, database connectivity).
•	User Interface Testing: Ensure the app's UI is intuitive and user-friendly across different devices and browsers.
•	Usability Testing: Organize sessions with potential users to receive feedback on the app's usability and overall experience.

# Final Project Milestone Plan
Revision and Completion of Pending Features
•	Bug Fixing: Address and fix any issues identified during the testing phase.
•	Feature Completion: Finalize any features that were not fully developed in the previous milestone.
•	Performance Optimization: Analyze and optimize the app for better performance and load times.
•	User Feedback Incorporation: Implement changes based on user feedback received during the testing phase.

Final Preparations
•	Documentation: Update and finalize all documentation, including user manuals, technical documentation, and case study.
•	Pre-Deployment Checklist: Go through a final pre-deployment checklist to ensure all aspects of the app are ready for launch, including security, performance, and functionality checks.

# Final Revision and Deployment Plan for RideConnect
Final Revision Cycle
•	Issue Resolution: Address any remaining minor issues or bugs that have been identified. This includes any last-minute adjustments or optimizations.
•	Code and Feature Finalization: Ensure that all code is clean, well-documented, and that all features are working as intended without any glitches.
Deployment Preparation
•	Deployment Environment Setup: Set up the AWS environment.
•	Final Deployment Testing: Conduct a series of tests in the deployment environment to confirm that the application operates as expected.
Deployment
•	Launch: Deploy the application to the AWS server, making it live and accessible to users.
•	Monitoring and Support: Monitor the application closely following the deployment for any unforeseen issues and provide immediate support as needed.

Post-Deployment Activities
•	Feedback Monitoring: Continue to collect and analyze user feedback for post-launch improvements.
•	Prepare the project for archiving, including documenting the development process and storing all relevant materials.
•	Consider and plan for future updates, maintenance, and potential scalability of the app.
# Project Timeline
February (Weeks 1-4): MVP Plan for RideConnect
Week 1: MVP Planning and Design Completion and Backend Setup 
•	Detailing MVP functionalities and tech stack.
•	Beginning moodboard creation and wireframe design.
•	Finalizing mockups and UI designs.
•	Setting up the PHP environment and MySQL database.
Week 2-3: MVP Frontend and Backend Development
•	Starting frontend development with HTML, CSS, JavaScript, and Bootstrap.
•	Developing user registration and authentication systems.
Week 4 (Feb 22-28): MVP Functional Development
•	Implementing ride posting and searching functionalities.
•	Developing the dashboard for ride and vehicle management.


March: Features and Testing Milestone Plan
Week 1: Additional Features Development
•	Integrating the rating system and real-time ride tracking.
•	Implementing ride preferences settings.
Week 2: Further Development and Initial Testing
•	Continuing development of additional features.
•	Starting unit and integration testing of new features.
Week 3: UI and Usability Testing
•	Conducting user interface and usability tests.
•	Refining features based on feedback.
Week 4: Testing Completion and Feedback Incorporation
•	Finalizing testing of all features.
•	Incorporating user feedback and preparing for the final development phase.
April: Final Project Milestone Plan
Week 1: Final Project Development and Preparations
•	Revision and completion of pending features from testing feedback.
•	Performance optimization and final bug fixes.
•	Updating documentation and preparing for deployment.
Week 2: Final Revision and Deployment
•	Final testing and issue resolution in the first half of the week.
•	Deployment preparation, including setting up the production environment.
•	Application deployment to AWS and post-deployment testing.
•	Archiving project materials and planning for future maintenance.

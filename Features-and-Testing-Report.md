# Current State of the Project
## Intended Goal:
RideConnect aims to revolutionize local travel in the Comox Valley, Courtenay, and Campbell River regions through a community-driven, peer-to-peer ride-sharing platform. This innovative approach facilitates members of the community in sharing extra seats in their vehicles with others traveling in the same direction, setting it apart from traditional ride-sharing services.
## Features Implemented:
* **User and Driver Registration:** Facilitates both drivers and passengers to sign up by providing essential details, enhancing the platform's security and reliability.

* **User Sign-up and Authentication:** Streamlines the sign-up process with email verification and implements a secure login mechanism with password encryption.

*  **Ride Posting by Drivers:** Drivers can post rides, including comprehensive details like departure, arrival, timings, and available seats, integrated with HERE Map API for route visualization.
* **User Dashboards: **Specialized dashboards for drivers and passengers to manage rides, bookings, and personal account details.
* **Logout Functionality:** Ensures users can securely log out, maintaining the platform's security.
* **Ride Booking for Passengers:** Allows passengers to book seats in available rides, accommodating their travel needs.
* **Home Page:** Introduces RideConnect's concept, benefits, and user guidance through a welcoming and informative landing page.
* **HERE Map API Integration:** Augments ride postings with clear, visual route information, leveraging HERE Map API.
* **JavaScript Form Validation and Success Messages:** Improves user input experience with real-time form validation and feedback.
* **Search Functionality:** Streamlines ride selection by allowing users to search and filter rides based on specific locations.
* **Payment Method:** Introduces a points-based payment system to foster user engagement and app usage, rewarding users with points for ride bookings.
## Discrepancies and Learning:

The initial plan to implement a kilometer-based point system faced challenges due to the limitations of the HERE Map API, which did not provide the necessary distance metrics for this feature. This led to a pivot towards using the API for visual route information only. The learning from this experience is the importance of thoroughly vetting third-party APIs for all needed functionalities early in the project planning phase. If feasible, switching to an API that provides the required distance data or finding an alternative method to calculate travel distances for the points system will be considered.
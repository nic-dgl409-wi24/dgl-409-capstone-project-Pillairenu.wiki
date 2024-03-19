# Current State of the Project
## Intended Goal:
RideConnect aims to revolutionize local travel in the Comox Valley, Courtenay, and Campbell River regions through a community-driven, peer-to-peer ride-sharing platform. This innovative approach facilitates members of the community in sharing extra seats in their vehicles with others traveling in the same direction, setting it apart from traditional ride-sharing services.
## Features Implemented:
* **User and Driver Registration:** Facilitates both drivers and passengers to sign up by providing essential details, enhancing the platform's security and reliability.

* **User Sign-up and Authentication:** Streamlines the sign-up process with email verification and implements a secure login mechanism with password encryption.

* **Ride Posting by Drivers:** Drivers can post rides, including comprehensive details like departure, arrival, timings, and available seats, integrated with HERE Map API for route visualization.

* **User Dashboards:** Specialized dashboards for drivers and passengers to manage rides, bookings, and personal account details.

* **Logout Functionality:** Ensures users can securely log out, maintaining the platform's security.

* **Ride Booking for Passengers:** Allows passengers to book seats in available rides, accommodating their travel needs.

* **Home Page:** Introduces RideConnect's concept, benefits, and user guidance through a welcoming and informative landing page.

* **HERE Map API Integration:** Augments ride postings with clear, visual route information, leveraging HERE Map API.

* **JavaScript Form Validation and Success Messages:** Improves user input experience with real-time form validation and feedback.

* **Search Functionality:** Streamlines ride selection by allowing users to search and filter rides based on specific locations.

* **Payment Method:** Introduces a points-based payment system to foster user engagement and app usage, rewarding users with points for ride bookings.
## Discrepancies and Learning:

The initial plan to implement a kilometer-based point system faced challenges due to the limitations of the HERE Map API, which did not provide the necessary distance metrics for this feature. This led to a pivot towards using the API for visual route information only. The learning from this experience is the importance of thoroughly vetting third-party APIs for all needed functionalities early in the project planning phase. If feasible, switching to an API that provides the required distance data or finding an alternative method to calculate travel distances for the points system will be considered.
# Summary of Test Plan
## QA Testing

**W3C HTML and CSS Validation:**

Ensured that the website's HTML and CSS code passed W3C standards for compliance and accessibility, improving cross-browser compatibility and website performance.
## UX Testing
Conducted usability testing sessions with real users to evaluate the application's user experience. Testing covered both driver and passenger functionalities including account registration, ride posting, searching, and booking.
**Key Feedback:**
* Suggested removal of animation on the sign-in page to streamline user experience.
* Recommended adding imagery to the sign-up form for enhanced visual appeal.
* Advised increasing the size of the sign-in button for better visibility and accessibility.
* Highlighted the need to solve content overflow and styling issues on the find ride page.
* Recommended redirecting passengers directly to their bookings after a ride is booked.
* Proposed simplifying the user interface by removing separate dashboard navigations.
* Suggested making footer links functional to improve navigation and accessibility.
* Recommended implementing a points functionality for booking rides to encourage engagement and loyalty.
## Performance and Speed Testing
Utilized Google's PageSpeed Insights to assess the performance of web pages on both mobile and desktop platforms. The analysis aimed to identify areas for optimization to enhance loading times and overall website speed.
## Accessibility Testing

**Color and Appearance:** Employed the WebAIM Color Contrast Checker to ensure that text is easily readable against background colors, adhering to accessibility standards.

**Image Formats:** Reviewed various image formats and dimensions across the site to ensure high-quality visuals without compromising loading times.
### Recommendations
Based on the testing results, the following recommendations are made to enhance RideConnect's usability, performance, and accessibility:

Address UX feedback by making interface and interaction improvements to simplify user navigation and enhance the visual appeal.
Prioritize performance optimizations suggested by PageSpeed Insights, focusing on mobile responsiveness and desktop loading times.
Continue to adhere to accessibility standards by regularly checking color contrast and ensuring that all visual content is accessible.
The feedback and insights gained from this testing phase are invaluable for guiding the next stages of development and ensuring that RideConnect offers a seamless, efficient, and accessible user experience.
# Project Finalization Plan for RideConnect
As I approach the finalization phase of the RideConnect project, my objective is to refine the platform by incorporating essential features that enhance user experience, security, and community engagement. Based on our progress and insights gained thus far, we've conducted a MoSCoW analysis to prioritize the remaining tasks. This analysis helps us focus our efforts on the most impactful areas as we prepare for the project's completion.

## MoSCoW Analysis
### Must Have:

* Admin Dashboard: A critical component for overseeing user activities, managing ride postings, and approving users. This feature will serve as the backbone for maintaining the platform's integrity and user trust.
* Driver and Passenger Review System: Implementing a review system will foster a sense of community and accountability among users. It will allow passengers and drivers to share feedback on their experiences, promoting a positive and respectful ride-sharing environment.
### Should Have:

* Kilometer-Based Point System: Integrating a rewards system that allocates points based on the distance traveled. This feature is aimed at incentivizing app usage and encouraging more users to share rides, thus enhancing the app's appeal and user engagement.
### Could Have:

* Event Posting: Enabling users to create and share events within the app. This functionality aims to boost community engagement by allowing users to organize or participate in local events, thereby increasing the app's utility and fostering a sense of community.
* Event-Based Ride Booking: Facilitating users to find or offer rides for specific events. This feature will improve convenience for users attending the same events and is expected to enhance the overall user experience by making transportation to events more accessible and organized.
### Won't Have This Time:

* Real-Time Ride Sharing: Although a valuable feature for enhancing the flexibility and spontaneity of ride-sharing, real-time ride sharing will not be included in this iteration of the app due to its complexity and the need to prioritize foundational features. This decision allows to focus on ensuring the stability and security of the core platform, with the possibility of revisiting real-time sharing in future updates.
# Project Planning Framework Documentation
These prioritized tasks will be documented and tracked within Trello to ensure clear visibility and self-accountability. I will assign each task to myself, setting deadlines based on a realistic assessment of my current workload and the project's timeline. Regular self-reviews will be conducted to assess progress, address any challenges, and adjust priorities as needed to remain on track for the successful finalization of the RideConnect project. The MoSCoW analysis has provided a clear roadmap for the remaining development phase, guiding my focus towards features that will deliver the most significant impact on the RideConnect platform's success.
Must Have Tasks
Admin Dashboard

Sub-tasks:
Design the dashboard layout.
Develop user activity tracking features.
Implement ride posting management.
Create user approval mechanisms.
Deadline: [Specific Date]
Notes: Focus on creating a functional interface before adding complexity.
User Approval System

Sub-tasks:
Design approval workflow.
Integrate approval system with user registration process.
Deadline: [Specific Date]
Notes: Ensure a balance between security and user convenience.
Driver and Passenger Review System

Sub-tasks:
Design the review system interface.
Implement review submission and display functionalities.
Test the review system for usability.
Deadline: [Specific Date]
Notes: Consider privacy and fairness in the review process.
Should Have Tasks
Kilometer-Based Point System
Sub-tasks:
Research and decide on a method for distance calculation.
Design the points system and integration with user profiles.
Implement and test the system.
Deadline: [Specific Date]
Notes: Prepare for scalability and potential edge cases.
Could Have Tasks
Event Posting

Sub-tasks:
Design event creation and listing interface.
Develop backend support for event management.
Deadline: [Specific Date]
Notes: Ensure simplicity in the event creation process.
Event-Based Ride Booking

Sub-tasks:
Integrate event details with ride search and posting.
Test the feature with mock events.
Deadline: [Specific Date]
Notes: Focus on user experience and ease of use.
Won't Have This Time
Real-Time Ride Sharing: Documented for future consideration. Keep notes on potential implementation strategies and user feedback related to this feature.
Implementation and Time Management Tips
Daily Goals: Set specific, achievable goals for each day to maintain steady progress.
Weekly Reviews: Allocate time at the end of each week to review progress, adjust plans, and prepare for the next week.
Flexibility: Be prepared to adjust your plans based on progress and any unforeseen challenges.
Breaks and Well-being: Remember to schedule breaks and manage your well-being. Solo projects can be intense, and avoiding burnout is crucial.
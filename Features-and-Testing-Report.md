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
### Must Have Tasks

**Admin Dashboard**

**Sub-tasks:**
* Design the dashboard layout.
* Develop user activity tracking features.
* Implement ride posting management.
* Create user approval mechanisms.

**Driver and Passenger Review System**

**Sub-tasks:**

* Design the review system interface.
* Implement review submission and display functionalities.
* Test the review system for usability.

**Kilometer-Based Point System**

**Sub-tasks:**

* Research and decide on a method for distance calculation.
* Design the points system and integration with user profiles.
* Implement and test the system.

### Could Have Tasks
**Event Posting**

**Sub-tasks:**
* Design event creation and listing interface.
* Develop backend support for event management.

**Event-Based Ride Booking**

**Sub-tasks:**
* Integrate event details with ride search and posting.
* Test the feature with mock events.

### Won't Have This Time
* Real-Time Ride Sharing: Documented for future consideration. Keep notes on potential implementation strategies and user feedback related to this feature.
# Planning the User Testing Round
### Objectives:
* Evaluate the usability and accessibility of new features (search without signup and points system).
* Identify any usability issues within the overall application.
* Assess the clarity and effectiveness of the user interface and user experience enhancements made since the last testing phase.
### User Personas:
* Persona 1: Alex, an unregistered user curious about the ride options available in their area.
* Persona 2: Jamie, a frequent passenger interested in utilizing points for rides.
* Persona 3: Casey, a driver looking to efficiently post and manage their ride offerings.
### Testing Scenarios:

**Alex (Unregistered User)**

* Task: Use the platform to search for a ride without registering or logging in.
* Criteria: Ease of access to the search feature, clarity of information presented, and whether the process encourages registration.

**Jamie (Registered Passenger)**

* Task 1: Earn points through various actions on the platform.
* Task 2: Redeem points for a ride.
* Criteria: Understandability of the points system, ease of earning and redeeming points, and satisfaction with the rewards.

**Casey (Driver)**

* Task: Post a new ride and view/manage posted rides.
* Criteria: Efficiency of the ride posting process, ease of managing posted rides, and overall satisfaction with the driver dashboard.

### Execution Phase

**Methodology:**

Conduct one-on-one remote testing sessions utilizing screen sharing and video conferencing tools. This setup allows for real-time observation and interaction with the participants as they complete their tasks.

**Data Collection:**

Use screen recording and note-taking to capture participants' interactions and feedback.
Follow up with a structured interview to discuss their experience, focusing on any difficulties faced, suggestions for improvement, and overall satisfaction.

**Analysis Phase**

* **Feedback Compilation:**
Gather all observations, interview responses, and screen recordings. Organize the data according to the testing scenarios and personas.

**Identifying Themes:**
Look for commonalities in the feedback to identify major usability issues, feature misunderstandings, and areas of user satisfaction or frustration.

Prioritization:
Prioritize the identified issues based on their impact on the user experience and the project's goals. This could involve categorizing issues as critical, high, medium, or low priority.

Implementation Phase
Action Plan:
Develop a clear action plan to address the critical and high-priority issues. This plan should outline the steps needed, resources required, and a timeline for implementation.

Documentation:
Document the entire process, from planning to implementation. This documentation will serve as a valuable resource for future development phases and for understanding user needs and preferences more deeply.

Reporting Phase
Prepare a detailed report summarizing the methodology, findings, and planned actions. Share this report with stakeholders and use it as a basis for the next development sprints.

By following this structured approach, you'll be able to conduct thorough user testing that not only assesses the usability of your new features but also contributes to the continual improvement of the RideConnect platform.
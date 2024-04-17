# Project-RideConnect

## Project Overview
RideConnect represents a transformative approach to local travel, offering a community-driven platform specifically designed to tackle transportation challenges within the Comox Valley, Courtenay, and Campbell River regions. It is an innovative ride-sharing app that reimagines the concept of community-based travel. Unlike traditional ride-sharing services, RideConnect is designed around a peer-to-peer model that allows regular community members to share their extra seats with others who are heading in the same direction. This project is not just about getting from point A to point B but about fostering connections, building community, and promoting sustainable travel habits. This revolutionary app serves as a comprehensive solution, nurturing local connectivity by delivering an alternative transportation option that is not only cost-effective and reliable but also champions environmental sustainability. RideConnect is built with user-centric features, an efficient admin panel, and a strong emphasis on security, ensuring a seamless and safe user experience. The platform's mission extends beyond fulfilling immediate transportation needs; it is committed to fostering a more interconnected, innovative, and environmentally conscious local transportation ecosystem. The target audience includes local residents and commuters seeking reliable and flexible transportation solutions.

## Final Features:
1. User and Driver Registration: Facilitates both drivers and passengers to sign up by providing essential details, enhancing the platform's security and reliability.

2. User Sign-up and Authentication: Streamlines the sign-up process with email verification and implements a secure login mechanism with password encryption.

3. Ride Posting by Drivers: Drivers can post rides, including comprehensive details like departure, arrival, timings, and available seats, integrated with HERE Map API for route visualization.

4. User Dashboards: Specialized dashboards for drivers and passengers to manage rides, bookings, and personal account details.

5. Logout Functionality: Ensures users can securely log out, maintaining the platform's security.

6. Ride Booking for Passengers: Allows passengers to book seats in available rides, accommodating their travel needs.

7. Home Page: Introduces RideConnect's concept, benefits, and user guidance through a welcoming and informative landing page.

8. HERE Map API Integration: Augments ride postings with clear, visual route information, leveraging HERE Map API.

9. JavaScript and HTML Form Validation and Success Messages: Improves user input experience with real-time form validation and feedback.

10. Search Functionality: Streamlines ride selection by allowing users to search and filter rides based on specific locations.

11. Payment Method: Introduces a points-based payment system to foster user engagement and app usage, rewarding users with points for ride bookings.

12. Mark as Completed Feature: This feature enables drivers to update the status of a ride to "completed" after reaching the destination. 

13. Passenger and Driver Rating Feature:This functionality allows both drivers and passengers to rate each other using a star rating system post-ride. Passenger rating is completed. Still working on the driver rating.

14. Cancel Booked Ride Button: Added a "Cancel Ride" button to the passenger booking details page, indicating that the ride is still unpaid and can be canceled.

15. Confirmation Pop-up: Implemented a confirmation pop-up when the passenger clicks the "Cancel Ride" button. This pop-up includes a message asking the passenger to confirm their decision to cancel the ride.

## Project Revisions

The objective of Milestone 5 was to refine and enhance existing elements of the project based on feedback received during critiques, testing, and other sources. Despite receiving positive feedback indicating satisfaction with the project's quality, a decision was made to further improve the file handling and uploading functionality due to its significance for user interaction and overall usability.

### Issue-1

Identified a critical issue where uploaded files were not displaying correctly if not selected from the designated image folder in the project.

**Key Concepts Implemented:**

The key concept I implemented to resolve this issue was file handling, specifically file uploading and file displaying. 

**File Uploading:**

* Implemented a file upload mechanism that allows users to select files from their local system.
* Upon file upload, verified file properties such as type and size to ensure security and compatibility.
* Implemented logic to rename files if necessary to prevent overwriting existing files and enhance file storage security.
* Established a process to move uploaded files to a designated 'uploads' folder within the project's directory structure.
* If the 'uploads' folder was not present, added functionality to create the folder with appropriate permissions before uploading files

**File Displaying:**

* After file upload, saved the renamed files' paths in the project's database.
* Used the stored file paths to dynamically generate URLs pointing to the files' location on the server.
* Dynamically embedded files into web pages using appropriate HTML tags, ensuring users can view or download the files through their browser.

**Screenshots:**


<kbd>![Screenshot 2024-04-15 192421](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/ae18961c-ddfa-47e1-a397-0dea94741b09)</kbd>
_Before Implementing file handling_

<kbd>![Screenshot 2024-04-15 203721](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/0abbfa1e-ad18-43a3-a8b7-7b78b7f3edd0)</kbd>
_After Implementing file handling_


### Issue-2
The ride list section in the find a ride section was found to be overlapping with the footer on the webpage. This created a visual clutter and impeded the user's ability to interact with the content effectively. The overlap was likely due to the list extending beyond the height of the viewport without proper accommodation for its dynamic size, leading to a breakdown in the intended layout structure.

**Resolution Implementation:**

To solve the issue of a ride list section overlapping or going over the footer, the solution implemented was to create a div that contains the list and assign it a min-height of 100vh and allowing the .main-content to grow with its content.

* Min-height Setting: I have assigned a min-height of 100vh to the .main-content div. This ensures that the div will be at least as tall as the viewport height. If the content is longer, the div will expand accordingly without affecting the footer.

**Screenshots:**

<kbd>![Screenshot 2024-04-15 125224](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/1e0313bf-66d7-433c-ac94-4cfaba4ca315)</kbd>
_Before changing css_


![Screenshot 2024-04-15 223417](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/ffeb8f0a-b241-44bc-8345-4f5d1c136d9e)
_After changing css_


### Issue-3

Some of the user profile images displaying within the application are appearing stretched or distorted. This typically occurs when the aspect ratio of the images does not match the dimensions defined in the CSS, causing the browser to inappropriately scale the images to fit the designated space. This distortion not only affects the visual aesthetic of the application but can also impact user experience negatively.


**Resolution:**

To resolve the image distortion issue,I have used the CSS properties designed to preserve the image's aspect ratio and ensure it is displayed correctly within its container.

* Object-Fit Property: The object-fit property has been utilized with the value cover to ensure that the image covers the area of the container without distortion, by maintaining its aspect ratio. If the aspect ratio does not match, the image will be clipped instead of being stretched.

* Object-Position Property: The object-position property with the value center ensures that the image is centered within its container. This is particularly useful for images that do not fill the entire container, providing a more polished look.

**Code Implemented**

```
.user-info img.profile-pic {
    width: 80px;
    height: 80px;
    border-radius: 50%;
    object-fit: cover;       /* Ensures the image covers the area without distortion */
    object-position: center; /* Centers the image within the defined area */
}
```
**Screenshots:**

<kbd>![Screenshot 2024-04-16 214606](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/bf5485af-c19e-4b50-880e-15bbeeb973d5)</kbd>

_Before_

<kbd>![Screenshot 2024-04-15 203721](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/01eeac59-f1c7-4eb6-9216-b56534c419d7)</kbd>
_After_

## Collecting Interaction Data with Microsoft Clarity After Revision

<kbd>![screenshot (50)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/8ee72a55-395a-4db6-893c-ed656a365eed)</kbd>
_Microsoft Clarity Dashboard_

### Performance Score:
**Score: 100/100**

This perfect score indicates an exceptional user experience in terms of website speed and interactivity. With such a score, users are likely to experience minimal wait times, contributing to a positive perception of the website.

### No JavaScript Errors:
The dashboard indicates no JavaScript errors, which is indicative of robust technical performance. This lack of errors contributes to user trust and reduces the likelihood of user frustration due to technical issues.
### Heatmap Analysis

**Screenshots:**

<kbd>![screenshot (51)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/d61d0146-d9e6-4efb-8775-35559aebe012)</kbd>

<kbd>![screenshot (53)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/d87df95f-989e-4397-95b6-79ee405b9edb)</kbd>

<kbd>![screenshot (54)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/89d4bb9c-4f5f-4e0d-bacb-9b25e0352edd)</kbd>

<kbd>![screenshot (55)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/74c2d6fa-c8a2-4973-bb09-f74efe0e0c79)</kbd>

<kbd>![screenshot (59)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/c07f6fae-91a4-4642-bd87-a45f4c7c5a2a)</kbd>

<kbd>![screenshot (57)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/be3f08dd-f5cd-424b-8b83-10d9a7083b73)</kbd>


**Valuable insights from clarity**

* General low engagement with content below the fold across pages.
* Primary interactions include clicking on specific functions like "Driver", "Sign In", "Find a Ride", and filling out forms.
* Notable first and last clicks often on elements like "Logout", "Sign In", and "Find a Ride".
* Desktop users are the primary visitors; very limited or no interaction from tablet or mobile users.
* Scrolling behavior varies, with some pages seeing more complete scroll-throughs than others.
* Users often focused on functional elements (e.g., email fields, sign in, register links) over informational or ancillary links.


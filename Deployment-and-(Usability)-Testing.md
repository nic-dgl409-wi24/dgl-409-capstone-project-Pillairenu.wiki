# Hosting platform 

For the RideConnect project deployment, the hosting solution chosen is the cPanel environment offered by imgd.ca. Choosing imgd.ca's cPanel environment for the RideConnect project deployment marks a strategic decision aimed at simplifying the complexities of web hosting management. cPanel's reputation for offering a user-friendly dashboard filled with a wide array of administrative tools makes it an ideal choice. These tools cover everything needed for comprehensive website and server upkeep, including managing domains, databases, files, and more. This ease of use is pivotal for the straightforward deployment and ongoing management of the RideConnect project's web components, from its user interface to server-side functionalities, all while ensuring efficient database operations via phpMyAdmin. By leveraging imgd.ca and its cPanel offering, the RideConnect project benefits from a hassle-free setup and maintenance experience, all without the need for extensive technical know-how, embodying an all-in-one solution for managing web resources with ease.

Deploying the RideConnect project involves a sequence of steps designed to transition your local development environment to a live server using cPanel. Here's a streamlined guide:

* **Prepare Local Files:** Start by compressing your project files into a zip archive. This makes it easier to upload and manage the files during the deployment process.

* **Set Up Domain:** Log into your cPanel account and navigate to the "Domains" section. Here, create a domain or subdomain where the RideConnect project will be hosted.

* **Database Creation:** Utilize the "MySQL Databases" section in cPanel to create a new database for the project. This database will store all dynamic content and user data.

* **User Creation and Assignment:** Still within the "MySQL Databases" area, create a new user with a secure password. Afterwards, add this user to the database you've created, ensuring it has all necessary permissions for operations.

* **Import Database via phpMyAdmin:** Access phpMyAdmin from cPanel, select your newly created database, and import your local SQL file. This step populates your online database with the project's data structure and content.

* **Upload and Extract Project Files:** Go to the "File Manager" in cPanel, navigate to your project's root directory, and upload the zip file containing your project. Once uploaded, extract the files, distributing them appropriately within the directory.

* **Adjust Configuration and Paths:** Review and modify any necessary configurations, such as database connection settings and file paths, to align with the server environment. This step ensures all components of your project interact correctly.

* **Update .htaccess for Permissions and Redirections:** Certain pages might not function correctly without proper .htaccess configurations. Adjust or create your .htaccess file to include necessary permissions and rewrite rules to enable smooth navigation and access control.

These steps culminate in a fully deployed RideConnect project on your cPanel hosting environment, ready for live access and interaction.

##  Readme of project's git repository

### Project Overview
**Project Name-RideConnect**

RideConnect represents a transformative approach to local travel, offering a community-driven platform specifically designed to tackle transportation challenges within the Comox Valley, Courtenay, and Campbell River regions. It is an innovative ride-sharing app that reimagines the concept of community-based travel. Unlike traditional ride-sharing services, RideConnect is designed around a peer-to-peer model that allows regular community members to share their extra seats with others who are heading in the same direction. This project is not just about getting from point A to point B but about fostering connections, building community, and promoting sustainable travel habits. This revolutionary app serves as a comprehensive solution, nurturing local connectivity by delivering an alternative transportation option that is not only cost-effective and reliable but also champions environmental sustainability. RideConnect is built with user-centric features, an efficient admin panel, and a strong emphasis on security, ensuring a seamless and safe user experience. The platform's mission extends beyond fulfilling immediate transportation needs; it is committed to fostering a more interconnected, innovative, and environmentally conscious local transportation ecosystem. The target audience includes local residents and commuters seeking reliable and flexible transportation solutions.


### RideConnect Project Setup

### Overview
This guide outlines the necessary steps to clone, set up, and run the RideConnect project on your local machine. The project utilizes a Model-View-Controller (MVC) architecture, requiring specific setup steps to ensure everything functions as expected.

### Prerequisites
Before you begin, ensure you have the following installed on your computer:

* Git
* Visual Studio Code (VSCode) or any preferred IDE
* XAMPP (for Windows) or MAMP (for macOS)
* Github Desktop

### Getting Started

1. Access the GitHub Repository
Ensure you have access to the GitHub repository. If not, request access from the project maintainer.

2. Clone the Repository
Open a terminal or command prompt and run the following command to clone the repository to your local machine.

3. Install and Configure XAMPP
   * Download and install XAMPP from Apache Friends.
   * Start the Apache and MySQL modules from the XAMPP control panel.
   
4. Set Up the Database

   * Launch PHPMyAdmin from the XAMPP control panel.
   * Create a new database named rideconnect.
   * Create a new user with appropriate permissions for rideconnect, and remember the username and password.
   * Import the provided SQL file in the Database folder in repository to set up the database schema and initial data.

5. Configure the Project to Use the Database
   * Update the project's database configuration file with the database name (rideconnect), user, and password you created in the previous step.

6. Running the Project with XAMPP

    ### Starting Apache and MySQL Services
      1. Launch XAMPP Control Panel: Open the XAMPP Control Panel application on your computer.
      2. Start Apache and MySQL Services: Locate the Apache and MySQL modules within the XAMPP Control Panel. Click the Start button next to each module to run them. These services are essential for your PHP       application and MySQL database to function.
   ### Accessing the Shell from XAMPP
      1. Open Shell: In the XAMPP Control Panel, next to the Start button for Apache, there might be a Shell button (the availability can vary based on your XAMPP version and operating system). Click on Shell to open a command-line interface. If your XAMPP does not have a Shell option, you can use the regular command prompt or terminal on your system.
    ### Navigating to Your Project Directory
      1. Navigate to the htdocs Directory: Your project should be located within the htdocs directory of your XAMPP installation. Use the command line to navigate there. Assuming XAMPP is installed in the root directory, you can use:
      
     `` bash
      cd /path/to/xampp/htdocs/dgl-409-capstone-project-Pillairenu
      ``

      Replace /path/to/xampp with the actual path to your XAMPP installation.

   ### Starting the PHP Server
      
     Run the PHP Built-in Server: While in your project's directory, start the PHP built-in server by specifying a port number. For example, to use port 8000, you would run:

      `` bash
      php -S localhost:8000
      `` 

      This command starts a PHP server on your local machine accessible via localhost on port 8000.

    ### Accessing the Application

      1. Open Your Web Browser: Launch your preferred web browser.
      2. Enter the Localhost Address: In the browser's address bar, type http://localhost:8000 and press Enter. This directs you to the running instance of the RideConnect application hosted by the PHP built-in server.
    
     #### Note on XAMPP and PHP Server

      * Using XAMPP's Apache Server: If you're running the application through XAMPP's Apache server, ensure your .htaccess file and Apache configuration are correctly set to handle URL rewrites and direct traffic to your application.

      * Direct PHP Server Use: The direct use of php -S localhost:8000 for testing simplifies the process but bypasses Apache. This method is excellent for quick testing but might not fully replicate the environment provided by XAMPP's Apache server.

## Participating in User Testing for Class Projects

This document outlines the user testing process for four projects listed below:

1. Comox Valley Realty Navigator
2. Wordpress Portfolio
3. CSS Portfolio


![projects-clarity](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/ae4b20fa-eb59-4c81-8935-7cbd4d98632d)

## Project: Comox Valley Realty Navigator

Dashboard Analysis

![screenshot (34)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/ab5d78a8-df8c-43e4-ab3a-7d63b5257a16)

**Sessions and User Engagement**

* Sessions: There were a total of 5 sessions, with some post-session exclusions.
      * Pages per Session: On average, users visited 7.80 pages per session, indicating a good level of engagement with the site's content.
      * Scroll Depth: Users scrolled through 65.10% of the page content on average, which suggests that most of the content is being viewed.
      * Active Time Spent: The average active time spent is 24 seconds out of a 42-second max total time. This might indicate that while users are 
        staying on the page for a reasonable amount of time, there could be room to engage them longer.

**User Overview**

* Live Users: There were no live users at the time of the screenshot.
* Unique Users: 2 unique users were recorded, with sessions split between new and returning users (60% new, 40% returning).

**Insights**
* Rage Clicks: No rage clicks were detected, suggesting that users are not experiencing frustration with unresponsive elements.
* Dead Clicks: No dead clicks were found, indicating that clickable elements are functioning correctly.
* Excessive Scrolling: Noted in 40% of sessions, this may indicate that users are looking for something they cannot easily find.
* Quick Backs: Occurred in 60% of sessions, which may indicate that users are not finding what they expected and are quickly returning to previous pages.

**Smart Events**
* Actions like 'Login', 'Sign up', and 'Submit form' are being tracked, with 'Login' being the most interacted with.

**Browser, Device, and Operating System Usage**
* Browsers: 80% of sessions were from Chrome, and 20% from Firefox, indicating cross-browser usage.
* Devices and Operating Systems: Not visible in the screenshot but should be reviewed to ensure compatibility across platforms.

**Performance Overview**
* Performance Score: An excellent score of 97/100 indicates the site is performing well in terms of load times and interactivity.
* Largest Contentful Paint (LCP): The LCP is 0.68 seconds, which is a good result and below the 2.5-second benchmark for a good user experience.
* First Input Delay (FID): At 2ms, the FID is well within a good range, suggesting that the site is responsive to user inputs.
* Cumulative Layout Shift (CLS): The CLS score is 0.15, indicating some room for improvement to ensure stability as pages load.

**Popular Pages**
* The 'milestone_4/' page is the most visited, followed by various other pages, indicating that users are exploring multiple sections of the site.

**Javascript Errors**
* No JavaScript errors were recorded, which is excellent for user experience and site functionality.

**Recommendations Based on Analysis**
* Investigate excessive scrolling to improve content layout and accessibility.
* Understand the cause of quick backs to enhance user journey and content relevance.
* Continue monitoring for increased engagement and consider strategies to increase the active time spent on the site.
* Explore why certain pages are more popular and apply those insights to less visited pages.
       
### Heatmap Exploration:

After the waiting period, I accessed the Clarity dashboard to explore the generated heatmaps and other analytical data.
![clarity-heatmaps](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/d23d896f-23bf-49c5-b879-6bf9bbf0cae5)

![CLARITY-HEATMAP](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/a6ad852a-ff03-42fa-a1da-5edce2f90229)

![Clarity-heatmap-2](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/d14936d1-6b8f-4b56-8844-03059cee8b6d)


* Heatmap Overview: The heatmap indicates where users have clicked on the webpage. Hotter colors like red and yellow represent higher numbers of clicks, while cooler colors like blue represent fewer clicks.

* Ranked Clicks: There are numbers associated with certain elements on the page, such as "1" on the hero image and "2" on the footer, which likely correspond to the sidebar on the left, ranking elements by the number of clicks they received.

* Hero Image (IMG.hero-image[1]): The hero image has received 5 clicks, which is 27.78% of the total clicks. This could suggest that the image is engaging or that users are expecting it to be interactive. If it's not currently a link, you might consider making it one.

* Footer (HTML>BODY[1]>FOOTER[1]): The footer has also received 5 clicks, equaling 27.78% of total clicks. Users often click on the footer looking for contact information, privacy policies, or other resources, so ensure these are clearly linked there.

* Navigation (SECTION.navWrap-main[1]): The navigation has received 3 clicks, which is 16.67% of the total. It's less than the hero image and footer, which might be okay if the navigation is straightforward and users find what they need from other parts of the page.

* Hero Text (DIV.hero-text[1]): This has received 2 clicks (11.11%). If this is a call-to-action (CTA), then you might want to test different text or design to make it more compelling.

* Interactive Elements: The buttons "Listings" and "Login" have received a fair amount of attention, as indicated by the clusters of dots (with "5" next to "Listings"). Make sure these buttons work smoothly, as they seem to be important to users.

* Engagement with Text Content: There's a click on the heading "Welcome to Comox Valley Realty Navigator." This could indicate that users may expect this to be a link, or they are trying to interact with it for more information.

### Interpretation and Integration of Data:

* Image as a Potential Call to Action: Since the hero image is receiving clicks, it's worth testing it as an interactive element leading to a high-priority page.
* Footer Interaction: The footer’s interaction suggests users are looking for more information or navigation options there. Ensure important links are present and clearly visible.
* Navigation and Content: While the navigation isn't receiving a lot of clicks, this could be interpreted in several ways. It may be that users find what they need without using the main navigation, or it could be that the navigation is not prominent enough. Contextual clues from the rest of the website would inform this.
* Actionable Elements: The clicks on the "Listings" button suggest this is a key area for user interest. It should be optimized to ensure the best user experience.
* CTA Optimization: The hero text receiving clicks indicates that users might expect more from this area. Experimenting with different CTAs or making it clickable could be beneficial.

### Learning from the Data:
The data suggests that the top, bottom, and right side of the webpage are areas of interest and potential action for users. Optimizing these areas could improve user engagement and conversion. The main image and the hero text are points of user interest and could be better utilized as CTAs. Analyzing the frequency and location of clicks can guide improvements to site design and user experience, focusing efforts on what users are most interacting with.

## Project: Wordpress Portfolio

### DASHBOARD ANALYSIS

![screenshot (35)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/857c0866-ee7b-4457-bd41-442013f1e58c)

### Sessions and User Engagement

* Sessions: 3 sessions have been recorded in the last 3 days.
* Pages per Session: The average pages per session are at 1, which indicates that users are not navigating beyond the initial page they land on.
* Scroll Depth: Users have scrolled through 16.33% of the page content on average. This low percentage may suggest that either the content is not engaging enough to encourage further scrolling, or the information users are looking for is found at the top of the page.
* Active Time Spent: Users spent an average of 29 seconds actively on the site, which is low and might indicate a lack of engagement or that the information provided is quickly consumed.

### User Overview
* Unique Users: There have been 3 unique users, all of whom are new users, as indicated by the 100% new sessions metric.
* Top User: One user, in particular, had 1 session and is from Canada.

### Insights
* Rage Clicks and Dead Clicks: There are no rage clicks or dead clicks recorded, which suggests there are no obvious issues with unresponsive elements or user frustration.
* Excessive Scrolling: No instances of excessive scrolling were observed, matching the low scroll depth indicating users aren't searching up and down the page.
* Quick Backs: With no quick backs, users aren't rapidly leaving the site, which is a positive indication.

### Smart Events and Referrer
* Smart Events & Referrer: No data available, indicating either a lack of events being tracked or no referrers contributing traffic during this period.

### Browser and Devices
* Browsers: 100% of sessions came from Chrome, so there is no data on cross-browser usage.

### Performance Overview and Popular Pages

* Performance Overview: No data available.
* Popular Pages: The '/project1/' page is shown to be visited. However, given the low pages per session, it is likely the landing page.

### JavaScript Errors
* JavaScript Errors: There are 0 JavaScript errors recorded, which is positive for the technical health of the site.      


## Project: CSS Portfolio
      
### DASHBOARD ANALYSIS     

![screenshot (36)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Pillairenu/assets/113142647/ea0584bf-4ede-4d40-8947-b2744e6537b3)

### Sessions and User Engagement
* Sessions: There has been 1 session, indicating very limited data to analyze.
* Pages per Session: An average of 4 pages per session suggests that the user explored the site quite a bit during their visit.
* Scroll Depth: The scroll depth is 100%, indicating that the user scrolled through the entire length of the page they visited.
* Active Time Spent: The user spent 31 seconds actively engaged, which seems to be a decent amount of time given the limited context.
### User Overview
* Unique Users: Only 1 unique user is reported, which corresponds with the single session noted.
* User Location: The user is from Canada.
### Insights
* Rage Clicks: No rage clicks were detected, implying that the user did not experience frustration due to unresponsive elements.
* Dead Clicks: No dead clicks reported, which means there were no issues with clickable elements not functioning as expected.
* Excessive Scrolling: There was no excessive scrolling, which can be seen as positive since the user didn't have to repeatedly scroll to find content.
* Quick Backs: The 100% rate indicates that the user quickly navigated back from pages, which could suggest that the content on the pages visited was not what the user was expecting or that navigation was not intuitive.

### Smart Events and Referrer
* Smart Events: No data available. Smart events have either not been set up or have not been triggered during the session.
* Referrer: There was one session referred from dgl203.rpillai.imgd.ca, suggesting that internal linking or a specific campaign may have directed the user to the portfolio.
### Browser
* Browsers: The session was recorded using Chrome.
### Performance Overview and Popular Pages
* Performance Overview: No data available.
* Popular Pages: The '/1c/' page was visited during the session.
### JavaScript Errors
* JavaScript Errors: No JavaScript errors were recorded, indicating the site is technically sound during the session.

## Address any issues

**Issue Identified: Misdirected Clicks on Non-Interactive Elements in Comox valley navigator project**
Based on the heatmap data, users are clicking on the hero image and hero text, which indicates that they may expect these elements to be interactive. If these elements are not currently linked to anything or do not serve as calls to action (CTAs), users may be experiencing confusion or disappointment when their clicks do not yield results. This can lead to a frustrating user experience and may contribute to a higher bounce rate.      

**First Iteration**
Linked the hero image to the listings section of the site or it can linked to any other page that explains the unique value proposition of the Comox Valley Realty Navigator.

      



      





    
   
    
    
    
    

    
     
      

    

      

   

   
      
   

   

   

   

   




# Project Overview
The Car Clinic is an auto repair shop website that provides information on its available services, staff members, and service appointments. The essential pages of the site include the Home, About Us, Contact, and Blog pages. Pages that contain custom post-type content are Services, Staff, and Testimonials. The Services page provides information on the various services provided at The Car Clinic. The Staff page provides information about the employees at The Car Clinic. The Testimonial page showcases customer reviews about their experience at The Car Clinic. The webpage design is responsive and minimal to maximize user-friendliness and ease of use for potential clientele.

***

# Project Team Description
The following individuals contributed to the design and implementation of the project:
* 816004672 – Aniel Heera
* 816019788 – Arun Persaud
* 816003108 – Govinda Ramcharan (Project Lead)

***

# Website Goals
Our intended goal was to develop a website that provides information about the services offered as well as useful information regarding common vehicular issues. The website also allows potential clientele to book an appointment to service their vehicle.

***

# Content Structure

**Content-Type**

Our website contains the following content: 

* Services – Detailed information about each service offered at The Car Clinic.
* Staff – Name and bio of Employees at The Car Clinic.
* Testimonials – Name, Job, and Review from customers. 
* Blog – Useful posts related to auto repair. 

**Page Templates**

A page template is a predesigned resource that shows the structure for the comprehensive layout and display features of any website.

* Home
* Services
* Our Staff
* Testimonials
* About Us
* Contact
* Blog 

**Site Map**

![Sitemap](https://user-images.githubusercontent.com/60416383/162844391-8f2e90e1-3706-49e9-a70d-ea8d29389414.png)


***

# Website Design

For the design of the website, many themes were assessed and compared. After a thorough search, a group decision was made. The theme used for the website’s design was Astra and the Astra theme template used was “Car Garage/Car Repair”. The theme template provided a few of the page templates that corresponded with our custom post types. 

**Design Theme:** https://wordpress.org/themes/astra/
 
**Rating:** 5 out of 5 Stars

**Active Installations:** 1+ million

**Astra Theme Template:** https://websitedemos.net/car-repair-02/ 

***

# Functionality

**Custom Post Types**

Three custom post types were created, Services, Staff, and Testimonials. Relevant custom fields were also created for each of the custom post types. There is a custom relationship field established between Service posts and Staff posts. On an individual Service post, we can see related mechanics that have specialized in this specific service. These custom post types can be found in the mu-plugins folder.    

**Queries**

Custom queries were created for each of the custom post types to display the content on their respective pages. The Services page contains all of the Service posts, the Staff page contains a list of all staff members, and the Testimonials page contains all of the Testimonial posts. Each Service post has a clickable icon that is relevant to the service name. After clicking the icon the contents of the post are displayed to the user. 

**Live Search**

This feature is only accessible via an individual Blog post where the sidebar is present. At the bottom of the sidebar, there is a search form that returns corresponding results underneath the search form in real-time. 

**User Roles**

The following user roles were created on the website:
* Manager – Responsible for adding/removing staff members associated with The Car Clinic. (Staff Custom Post Type)
* Customer – Responsible for creating testimonials/reviews. (Testimonial Custom Post Type)
* Service Technician – Responsible for adding/removing services offered by The Car Clinic. (Services Custom Post Type)

The default role assigned to persons that subscribe to the website is the Customer Role. Users can log in or register via the sidebar that is present on individual blog posts. 

**Dynamic Menus and Breadcrumbs**

The website contains dynamic menus and breadcrumbs on various pages and posts which allows users to navigate seamlessly between the parent and child pages.

**Content Pagination**

The website contains pagination on various posts allowing users to navigate between the next and previous posts.

# Hosting

Our project was hosted on http://thecarclinic1.com/ using Hostinger. 

# YouTube Presentation Link:
 
https://docs.google.com/document/d/1IfQaqmHwiDRuoTUlXLxdXSTbe2gmHr7JbrQOQzuC3rI/edit?usp=sharing 


   											





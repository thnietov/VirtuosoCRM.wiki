# Project requirements

| Requirement Identifier | Requirement                     | Developed (Yes/No) |
|------------------------|---------------------------------|--------------------|
| RF1                    | User Registration               | Yes                |
| RF2                    | Customer Behavior Analysis      | Yes                |
| RF3                    | Recommendation System           | Yes                |
| RF4                    | Real-Time Reports               | Yes                |
| RF5                    | Customer Profile Management     | Yes                |
| RF6                    | Booking and Reservation System  | Yes                |
| RF7                    | Integration with External API   | Yes                |
| RF8                    | Payment Gateway Integration     | No                 |
| RF9                    | Communication Platform          | No                 |
| RN1                    | Intuitive User Interface        | Yes                |
| RN2                    | Easy Accessibility              | Yes                |
| RN3                    | Quick Response Time             | Yes                |
| RN4                    | Personalization Options         | No                 |
| RN5                    | Search Functionality            | Yes                |


# Infographic
![Imagen de WhatsApp 2024-05-20 a las 14 50 31_9a9231ac](https://github.com/thnietov/VirtuosoCRM/assets/111325692/06366d2d-8489-4ea6-b8b7-c8ab9f0f5a67)

# System design
## Deployment view
![deployment diagram](https://github.com/thnietov/VirtuosoCRM/assets/111325692/549ec433-ae66-4577-97ba-f2fe35b13bf1)
For the deployment view we have one esecution environment wich can be run in PC in either Windows or Mac OS, in this execution environment you can find the web client which is the server we can run using manage.py runserver, where we can find most of the functionalities, connected to this we have the web server, in this one we can find the use of Gemini´s API to request to this artifficial intelligence the best recommendations for each client, depending on when his last purchase was made or if the customer even has a purchase at all. Connected to this are the database server in which we use PostgreSQL to store Users and clients and the products and the sales. Also connected to the web server is the application server in which we display the framework that we use, which is Django and the programming languages we use, Python and HTML.

## Implementation view
![Component Diagram (2)](https://github.com/thnietov/VirtuosoCRM/assets/158304272/067c2f63-1704-4078-80c7-276bb8fe7366)
For the implementation view we create the sell component that is connected to the client and the supervisor. also we arrange better the diagram in order to connect better the diagram to the requirements, all the data is going to be stored on the database and this data is going to be analized by the AI and the suggestions are going to be given to the supervisor.


## Data model
![Imagen de WhatsApp 2024-05-13 a las 21 56 02_2f065a09](https://github.com/thnietov/VirtuosoCRM/assets/111325692/f02be9ab-ad9a-489e-b17f-cf33a3dda43d)

For this deliverable we didn´t need to change the data model from the last deliverable, since we had alredy created every relation we needed for the project, and how they are stored and accesed. For this delivery we worked more on this relations, however we did not create new ones.

# Usability analysis
| Comment / Observation                                                                                      | Possible improvement action                                                                                                   | Improvement implementation (Yes/No)             |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------|
| Some users found the navigation menu to be cluttered and confusing, leading to difficulty in finding specific features. | Simplify the navigation menu by categorizing features into more intuitive groups and using icons along with text labels. | Yes                                             |
| Users suggest to use a payment method for easy sales                                                       | Make a payment integration so users can make sales easier.                                                                   | Yes                                             |
| Create a chat where the clients can talk directly with the CRM workers if the clients have any doubts or to double-check the purchases they already made or want to make | Creating a chat that communicates the clients with the CRM workers.                                                         | No                                              |
| The users pointed out that they would like to have more purchase options                                    | Creating more package options so the clients have more options to purchase.                                                  | Yes                                             |
| One user said that she wanted the option to be given a discount if she applied for it, either because she had a lot of purchases or it was her first purchase | Telling the CRM workers that they should offer discounts if the artificial intelligence told them to in the AI advice / Giving the customers an option to apply for a discount and checking later if they apply for it or not | Yes / No                                        |


# Future work
In the future, VirtuosoCRM could include additional functionalities such as integration with blockchain technology which could improve security and transparency in transactions. Expanding multi-language support and incorporating real-time translation services would cater to a broader global audience. Advanced analytics dashboards with customizable metrics and more robust third-party API integrations could also be added to streamline operations and enhance user experience further. Augmented reality (AR) and virtual reality (VR) integrations to offer immersive travel previews for customers.

# Video
https://youtu.be/14-1l11j0IE?si=2MUtry1SRlhCusxB

In this link you can find the video than explains this deliverable, in which you can see the elevator pitch, the working program(with the correction of the problem we had during the review, that didn´t change the prompt sent to Gemini´s API, so it showed the same text despite the user having or not having purchased before) and the changes the users suggested that we should make.

# Project management
## Weekly meetings
![image](https://github.com/thnietov/VirtuosoCRM/assets/111325692/80f6dca6-ffcf-4e30-9190-cbf7669fe1fb)
![image](https://github.com/thnietov/VirtuosoCRM/assets/111325692/b4b2438b-cda0-481d-8859-bd5170ae3d8c)

Jose David Toro: Last week and this week were kind of similar for me in terms of this deliverable, I worked on the front-end of the project making it look nicer and fixing some errors we had which were pointed out by an user. I also focused a lot on the deliverable´s document and the wiki of the project so it looks organized and clean. The main problem I encountered was wuth the deployment diagram, for this diagram I had to watch a lot of videos, and they all said different things about how to correctly design this diagram.

Juan Esteban Martínez: This week I set out to finalize the adjustments for the requirements of deliverable 4 to ensure everything aligns with what was covered in deliverable 1. I modified the component diagram to better match the requirements, and my biggest obstacle was implementing the database since I had never worked with PostgreSQL before.

Thomas Nieto: Last week: I implemented a statistics section in each client's details. The problem I encountered was that the database was not populated, so I had to register sales at the last minute to be able to test.

This week: I implemented the AI functionality that generates recommendations based on each client's sales. A problem I had was managing these recommendations with an array, and Django's way of handling arrays can lead to ambiguity when dealing with both an object and an array simultaneously.

## Retrospective
![Imagen de WhatsApp 2024-05-21 a las 21 14 57_40c13540](https://github.com/thnietov/VirtuosoCRM/assets/111325692/42e6bd70-00c4-43c8-96cf-2f021de478eb)
We think that we should continue this project because we think the idea is good and we can either use it or sell in the future so we need to keep working on it and making it better. Also we should continue helping each other out the way that we did during this project whih¿ch is a good quality to learn for teamwork, for example if either of us didn't know how to do something or had a question the other two of us would help him solve the problem or explained how it works. We also talked about how we should start learning and practicing everyday about some of the things we didn´t know about during the development of the project and other things we could use in the future because this project is a great example of what we are able to do now and what we can accomplish in the future. We all agreed that we must stop leaving work for the days just before the deliverable had to be turned in, because it was one of the things that affected us the most in grades and the corrct development of the project, so we learned our lesson and decided to always try to work on everything in the future since the day it is assigned to us so we can do better deliverables, homeworks, projects, among others in the future. 
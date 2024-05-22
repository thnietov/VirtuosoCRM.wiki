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

# Project management
## Weekly meetings
![image](https://github.com/thnietov/VirtuosoCRM/assets/111325692/80f6dca6-ffcf-4e30-9190-cbf7669fe1fb)
![image](https://github.com/thnietov/VirtuosoCRM/assets/111325692/b4b2438b-cda0-481d-8859-bd5170ae3d8c)


## Retrospective
![Imagen de WhatsApp 2024-05-21 a las 21 14 57_40c13540](https://github.com/thnietov/VirtuosoCRM/assets/111325692/42e6bd70-00c4-43c8-96cf-2f021de478eb)

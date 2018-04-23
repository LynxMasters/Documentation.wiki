# Table Of Contents
* [Project Proposal](https://github.com/LynxMasters/Documentation/wiki/Midterm-Presentation#project-proposal)
* [Use Case Diagrams](https://github.com/LynxMasters/Documentation/wiki/Midterm-Presentation#use-cases)
* [Wireframes](https://github.com/LynxMasters/Documentation/wiki/Midterm-Presentation#wireframes)
* [Database Diagram](https://github.com/LynxMasters/Documentation/wiki/Midterm-Presentation#database-diagram)

# Team LynxMasters
**_LynxMasters.com_**
## Project Proposal
**Members:** Ian Arsenault, Jameson Arsenault, Tyler Corwin, Nick Montalbano

### **What it is the business problem?**
The business problem we are aiming to solve is the saturation of social media outlets. Our application will be a social media hub for all things. We will reduce the amount of different social media platforms you need to access down to one.  


### **Why are we making it?**
We are making this application because we are passionate about building an environment to share what’s important in one’s life. LynxMasters will provide the ability to aggregate multiple social media platforms to one place. Allowing users to interact, like, comment, add friends, and post to the users selected social media accounts. 

### **Who is it for?**
This application will be for all social media users. Our target audience are avid social media users, as well as businesses that want a social media presence with easy posting.


### **High Level User Requirements:**
Users would like to be able to:
Customize their feed to specific social media accounts.
View other users feeds and online activity.
Be able to add people to a friends group / follow others.
Post to their social media sites from one place.


### **Technology Stack:**
- MEVN - MongoDB, Express, VueJS, NodeJS
- CSS/SASS + Bulma Framework

### **Code Management:** 
Using Github to document and manage all code.  

### **Version Control:**
- Git
- Github

### **Development Process:**
- Agile - 1 Week Sprints
- Kanban Board 

### **High Level Database Architecture:**
NoSQL Database 
- Dynamic Schema
- Flexible data model JSON-like documents
- JSON provides immediate read + write capabilities

Web-based Application => Web Server (Node) => Mongo Database

### Hosting
- Digital Ocean

### **Data Visualization:**
Google Analytics & MongoDB Compass 

### **Project Evolution:**
- Initial Concept: 
    - Personalized feeds utilizing API connections to Facebook, Twitter, Instagram, Twitch, and Reddit.  
    - User interaction
    - Posting 

- Stage 1: Research
    - Facebook API   -> Severely limited access due to recent events
    - Instagram API  -> Limited access due to changed policies to restrict access (effective April 4th 2018)
    - Twitter API    -> Full access to tweets
    - Twitch API     -> Full access to streams / video content
    - Reddit         -> Full access to channels / user feeds

- Conclusion: Refocus concept 

- Revised Concept: 
    - Personalized feeds utilizing API connections to Twitch, Twitter, and Reddit
    - User interaction
    - Posting

- Stage 2: Design
    - Use Case diagrams
    - Wireframe designs
    - Database diagrams


## Use Cases

| High Level Overview |
| :--:|
| ![Image](https://i.imgur.com/iB2HtZ1.png) |

| Landing | Sign Up |API Authentication | Login |
| :--: |:--: | :--: |:--: | 
| [![Image](https://github.com/LynxMasters/Documentation/blob/master/Week2/UseCases/LandingPage.png)](https://github.com/LynxMasters/Documentation/wiki/Use-Cases) | [![Image](https://github.com/LynxMasters/Documentation/blob/master/Week2/UseCases/UserSignUp.png)](https://github.com/LynxMasters/Documentation/wiki/Use-Cases) | [![Image](https://github.com/LynxMasters/Documentation/blob/master/Week2/UseCases/APIauthentication.png)](https://github.com/LynxMasters/Documentation/wiki/Use-Cases) | [![Image](https://github.com/LynxMasters/Documentation/blob/master/Week2/UseCases/Login.png)](https://github.com/LynxMasters/Documentation/wiki/Use-Cases) |

| Profile | Edit Profile | Forgot Password | Logout |
| :--: | :--: | :--: | :--: |
| [![Image](https://github.com/LynxMasters/Documentation/blob/master/Week2/UseCases/UserHomePage.png)](https://github.com/LynxMasters/Documentation/wiki/Use-Cases) |[![Image](https://github.com/LynxMasters/Documentation/blob/master/Week2/UseCases/EditProfile.png)](https://github.com/LynxMasters/Documentation/wiki/Use-Cases) |[![Image](https://github.com/LynxMasters/Documentation/blob/master/Week2/UseCases/ForgotPassword.png)](https://github.com/LynxMasters/Documentation/wiki/Use-Cases) |[![Image](https://github.com/LynxMasters/Documentation/blob/master/Week2/UseCases/Logout.png)](https://github.com/LynxMasters/Documentation/wiki/Use-Cases) |

## Wireframes
[Wireframe Prototype (UPDATED 04/22/18)](https://wireframe.cc/pro/pp/ccb453f85155870)

[View Wireframe Wiki Page](https://github.com/LynxMasters/Documentation/wiki/Wireframes)

| Landing | Sign Up | Login | Logged In Landing | Profile |
| :--: |:--: | :--: |:--: | :--: |
| [![Image](https://i.imgur.com/PcwZWvb.png)](https://github.com/LynxMasters/Documentation/wiki/Wireframes) | [![Image](https://i.imgur.com/ZKLFaMu.png)](https://github.com/LynxMasters/Documentation/wiki/Wireframes) | [![Image](https://i.imgur.com/vI3DJYq.png)](https://github.com/LynxMasters/Documentation/wiki/Wireframes) | [![Image](https://i.imgur.com/dPYlFhy.png)](https://github.com/LynxMasters/Documentation/wiki/Wireframes) | [![Image](https://i.imgur.com/h8eVeEP.png)](https://github.com/LynxMasters/Documentation/wiki/Wireframes) |

| Twitter Authentication | Remove Social Media | Successful Removal |
| :--: |:--: | :--: |
| [![Image](https://i.imgur.com/G6DEkQT.png)](https://github.com/LynxMasters/Documentation/wiki/Wireframes) | [![Image](https://i.imgur.com/gc6j5JM.png)](https://github.com/LynxMasters/Documentation/wiki/Wireframes) | [![Image](https://i.imgur.com/ydaLSnG.png)](https://github.com/LynxMasters/Documentation/wiki/Wireframes) |

## Database Diagram
![Imgage](https://i.imgur.com/4JouZtf.png)
https://i.imgur.com/4JouZtf.png
Welcome to the humphrey-come-home wiki!

# Executive Summary

* Lost pet searches are currently fragmented across many shelter websites, social media posts, and city resources. Users must search multiple platforms to locate a missing pet, which slows the recovery process and increases stress.

* A centralized platform that aggregates shelter information across cities and counties would significantly improve the efficiency of lost-pet searches.

* Many existing pet search websites rely heavily on manual filters and inconsistent shelter listings. These limitations can cause users to miss potential matches when searching for their pet.

* Users benefit from flexible search tools such as filtering by location, pet type, and time found. Distance-based sorting and location search can help users prioritize nearby shelters first.

* Visual identification of pets is an important opportunity for improvement. Image-based matching could allow users to upload photos and quickly locate animals that visually resemble their lost pet.

* Different users interact with lost-pet systems in different ways. Some users need quick search tools due to limited time, while others require very simple interfaces due to limited technical experience.

* Integrating information from shelters, community posts, and social media updates into a single platform can help reduce scattered information and improve the chances of reuniting pets with their owners.

* The first sprint of the project focuses on developing the homepage and shelter search functionality, which forms the foundation for future features such as filtering, distance sorting, and photo-based pet matching.

# Methods

We implemented different methods to help us bring user satisfaction as the core impact of the **Humphrey Come Home** web app. Here are the methods we implemented: **competitive analysis**, **heuristic evaluations**, and **personas and scenarios** to enhance the usability of our product. Below is an explanation of how we conducted each one.

#### Competitive Analysis
The first research method we used was competitive analysis. We browsed the internet and identified our competitors—**Adopt-a-Pet, Facebook, Nahf, Paper Adverts, and Petfinder** who we are going to compete against. In addition, we identified their strengths, weaknesses, quality level, pricing, and the platforms they operate on. These metrics gave us a clear perspective on features we could improve and areas where we could gain a competitive advantage.

#### Personas and Scenarios
Secondly, we brainstormed personas and user scenarios and developed different needs and user stories that represent how users would interact with our web app. These included demographic details such as age, as well as users’ needs and goals. This helped us ensure that our product delivers efficiency, effectiveness, and overall user satisfaction.

#### Heuristic Evaluation
Thirdly, we conducted a heuristic evaluation of our top competitor, Adopt-a-Pet. In this evaluation, we examined the platform against Nielsen’s 10 usability heuristics:

1. **Visibility of System Status** – whether the product communicates status clearly.  
2. **Match Between System and the Real World**  
3. **User Control and Freedom** – ensuring users can navigate freely.  
4. **Consistency and Standards**  
5. **Error Prevention** - to prevent users from encountering errors 
6. **Recognition Rather Than Recall** - if their product uses visual cues to help recall
7. **Flexibility and Efficiency of Use**  
8. **Aesthetic and Minimalist Design**  
9. **Help Users Recognize, Diagnose, and Recover from Errors**  
10. **Help and Documentation** – availability of helpful resources for users.

This evaluation helped us understand where our competitor excels and where improvements can be made in our own product.


# Design Artifacts

<img src="https://github.com/user-attachments/assets/d4773b19-d577-47c5-a537-a9f996ae1fd8" width="600">

* The agreed final sketch for the UX Design image context:
* We have tabs on the top at eye level making it easy for the user to see buttons such as create account, sign in, contact tech support, Are you a shelter, Are you a owner, Report lost pet, Report found pet.
* Users do not need to create an account to access the site, the purpose for creating an account is to to get notifications for users such as if they get updates on their pet such as someone may have spotted them.
* The user should be able to upload an image of their pet and it should go through a type of CNN ML model for example you can use data science python libraries such as OpenCV or sklearn random forest for decision trees in evaluating which dog should be applied. 
* This is to sort images of dogs they may look like them and on the same page they should be enter there location as many options as the user feels to give them freedom such as zip, city, county, the breed, size, color ,gender, age, if the dog is chipped they can enter a chip ID and with this information
* A grid map will show of all nearby locations, shelters the dog may be at. For reporting a pet they may have been found can add a map of last seen, add the image of the pet, report the contact of the person missing their dog, it can also pull updates from other sites such as Facebook updates or craigslist updates.
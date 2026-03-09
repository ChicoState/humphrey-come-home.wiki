# Phase I: Analyzing Users, Competitors, and Initial Designs

## Introduction

Lost pet searches are stressful and slow because shelter and city pet websites are outdated, disorganized, and spread across multiple towns and can be challenging for both urban and rural people to find their lost dogs, because the whole problem is the info is scattered across different shelters/towns. 
We are aiming to combine nearby shelters into one searchable site and use photo-based matching to show pets that look similar to your lost pet. Our goal for this interval of work is to get a basic foundation of are site done with a working homepage and server side database.

## Methods

To better understand the challenges users face when searching for lost pets and to identify opportunities for improvement, the Humphrey Come Home UX team conducted several research methods. These included competitive analysis, heuristic evaluation, and the development of personas and scenarios. Each method was used to analyze existing solutions and understand how users may interact with a centralized lost-pet search platform. 

The first research method used was competitive analysis. The UX team examined several existing websites that allow users to search for pets or interact with animal shelters. One of the primary sites analyzed was Adopt-a-Pet.com, which represents a major platform currently used by people searching for animals. The team explored the site’s search tools, filtering options, shelter listings, and general navigation structure. While reviewing the site, notes were taken on strengths, weaknesses, and features that could influence how users search for pets. Particular attention was given to location-based search functionality, how shelters are indexed, and how easily users can browse animals. The purpose of this analysis was to understand what existing platforms do well and where they fail so that our design could address these shortcomings. 

The second research method used was heuristic evaluation. This method involved evaluating the usability of a competitor website using established usability principles. Adopt-a-Pet.com was selected for this evaluation because it closely relates to the functionality our project aims to provide. The site was evaluated using Nielsen’s ten usability heuristics, including visibility of system status, match between the system and the real world, user control and freedom, consistency and standards, error prevention, recognition rather than recall, flexibility and efficiency of use, aesthetic and minimalist design, error recovery, and help documentation. Each category was given a score between 1 and 10 based on how well the interface supported that principle. During the evaluation, notes were recorded describing interface behaviors, navigation structure, and how the system responded to user actions. 

The final research method used was the creation of personas and scenarios. Personas were developed to represent different types of potential users who might interact with a lost-pet search platform. Each persona was given a background, lifestyle description, and personal motivations in order to better understand their needs when searching for or reporting a lost pet. After developing the personas, the UX team created scenarios describing situations in which each persona would use the system. These scenarios helped illustrate how users with different levels of technical experience, time availability, and geographic locations might interact with the platform. The purpose of this method was to guide design decisions by considering how real users might approach the problem of locating a missing pet.



## Findings

From our competitive analysis data, we can draw several observations.
- Nearly every site is free, and competitors involving physical items are still very cheap. It would be a mistake to charge money upfront for our service.
- Search features are often suboptimal. Sites had limited or unintuitive location based search. No competitors had image based search, which users would like to use to streamline their search experience.
- Given the number of competitors, the space for finding lost pets is fragmented. Users would likely look for a service that can index all possible places their pet could appear on the internet.

From our heuristic evaluation of Adopt-a-Pet.com, we found that it was very high quality, but still had some areas that could be improved.
- There is no was to save individual pets for later review
- Many shelters are not searched, leading to inaccurate results
- Error messages were poor
- County search was unavailable.
- No "undo" function was present
- Keyboard shortcuts were not present at all in the pet finder.
These features could be implemented in our program in order to gain a competitive advantage.

Our creation of personas and their scenarios gives us a direction in which to optimize the usability of our program.
- Persona "Mrs. Palmer" is frustrated at the fragmentation of the information on the internet regarding missing pets, which should drive us toward defragmenting as much as possible.
- Persona "Ralph Lambert" needs a quick solution to his missing pet, as he doesn't have the time to deal with solutions that are costly in time. This should lead us to optimize our UX for time to post and time to find.
- Persona "Linda O'Leary" doesn't have much technical expertise, but still needs to find a pet's home. Our program needs to be as user friendly as possible, even to people who have no experience with technology.
- Persona "Cole" needs to be able to quickly search through multiple shelters in neighboring cities. Our program should index as many shelters as possible.

## Conclusions

The analysis performed in this phase clarified several key design priorities for the Humphrey Come Home platform. The research showed a major problem where people searching for lost pets are often overwhelmed by fragmented information spread across multiple shelter websites, cities, and social media sources. This fragmentation creates unnecessary stress and slows down the process of reconnecting pets with their owners. Because of this, the most important opportunity for improvement lies in creating a centralized, easy-to-navigate system that gathers relevant pet information in one location. Another recommendation is that users interacting with this system may vary widely in technical experience and available time based on schedules. Some users may be older or less comfortable with technology, while others may be busy individuals because of work or school who need results quickly. For these reasons, the interface should emphasize clarity and efficiency. Navigation should remain simple and visible, with clear options for reporting a lost pet, reporting a found pet, or searching nearby shelters. Reducing the number of steps required to perform these tasks will help ensure that users can act quickly during what is often a stressful situation. 

In addition, the research highlighted opportunities to improve how users search for pets. Traditional search systems rely heavily on filters such as breed, color, or location, which can sometimes miss potential matches or fail to represent all available shelters such as smaller based ones. To improve this process, the design should incorporate image-based matching that allows users to upload a photo of their pet and identify visually similar animals. This could be supported through machine learning techniques such as convolutional neural networks to analyze pet images and detect similarities. When combined with map-based search and flexible location inputs such as zip code, city, or county, the system could generate a visual grid or map that highlights shelters, sightings, or areas where similar animals have been reported. Additional design recommendations include providing multiple ways to identify a pet and share information about sightings. For example, if a pet has a microchip, users should be able to enter the chip ID so the system can help locate nearby shelters or veterinary facilities that may have scanned the animal. 

The system should also allow users to report where a pet was last seen by marking locations on a map and uploading images. Integrating updates from external sources such as Facebook community groups or Craigslist postings could further improve the likelihood of finding a match by bringing scattered information into one centralized platform. Finally, the platform should prioritize transparency and feedback so that users understand what is happening during their search. Clear search results, visible system feedback, and accessible help resources will reduce confusion and help users feel confident using the system.




## Caveats

- We are new to usability engineering.
- Competitor selection was not 100% rigorous, but a quick search for what we are building.
- User stories are from our own judgement, and not from real users.
- Some competitors analyzed do not fully overlap with our proposed functionality.
- We have no data from users other than ourselves. All data analysis is based on our assumptions as UX researchers.
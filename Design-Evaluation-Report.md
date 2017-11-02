Version | Author | Notes  
 --- | --- | ---  
0.1| Hayley-Belle | Evaluation created

The purpose of this design evaluation report is to highlight the changes to the design of the system throughout the life of this project and give rationale for these changes. It also includes any considerations for additions or changes to project that were not undertaken, and the reasons for this. 

## Introduction  

This first requirement list was gathered after first meeting the client and asking him about the system he wanted us to help build. This is found in the [Project Proposal](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/wiki/Proposal#project-objectives).  

We expanded this list after meeting with the Mathex judge, completing our [Feasibility Study](https://github.com/Hayley-Belle/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/wiki/Feasibility-Study) and [Domain Models](https://github.com/Hayley-Belle/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/wiki/Development-Diagrams).  
We were able to reach a list of [User Stories](https://github.com/Hayley-Belle/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/wiki/User-Stories) for creating a prototype.

## Research Recommendations vs. Prototype  

After we presented our proposal, Akshay (our acting supervisor) provided us with feedback and recommendations for research areas for creating a product and feasibility study [found here](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Supporting%20Documentation%20and%20Images/Proposal%20documents/Proposal%20Feedback.pdf).  

Our feasibility study reflects these recommendations, as we researched many of the items listed to come to our final conclusion. However in the creation of our prototype we used XXAMP, php, html, AJAX and postgresql. And the prototype runs off of any PC that has the correct setup.   

The reason for this was that during the  first semester we had all taken Web Development as a paper, which taught us the basics of creating web pages. We found what we had learnt in this paper was sufficient for a demonstration. However, for the purposed of security and robustness of the system, we are not confident that this prototype could serve as a final product for implementation. Further details of this can be found in our recommendations in the proposal.  

## Scorer System  

As we discovered from interviewing Mathex judge, Gillian Frankcom-Burgess, the Mathex competition has Markers and Scorers. The following information is further explained in the feasibility study in more depth. A Marker is responsible for checking the answers that the competitors bring the the front, and the Scorers are responsible for checking the Markers' sheets and posting the score on the board.  There are usually about 60 Markers, and 20-30 Scorers.

After speaking to Gillian, she made it clear that the Markers are not chosen in advance, and therefore are not guaranteed to be technically-versed. So using the system may be a struggle for them, and the competition is a very busy event and they're already having to check that answers are correct, without worrying about scores.  

As an alternative design, we considered creating an interface for Scorers, that would simply allow them to assign scores to a set of teams to update the leaderboard. As a team, we decided that if we were to consider this, we needed to finish the main prototype that the client desired first. As a result, this alternative was not modelled or fully explored due to time constraints, however we have documented this option more fully in the proposal.

## Exclusion of logos from prototype  

Due to any possible issues with copyright or any usage laws around the images for the logos for AUT and AMA, the prototype design does not include them. However, as per the requirements, we strongly believe the final product design should include the logos, with permissions.  

## Transferring work into GitHub  

At the beginning of the project we were using a wide variety of tools for versioning and project tracking, including OneNote, Trello and Google Drive. 
However, tracking changes became difficult and tracking on Trello as a separate tool became cumbersome, the group members were reluctant to be using so many different tools in different places.   
As the Mid-Year review approached, we made the decision to transition all of our work into GitHub for the sake of ease. GitHub offers a project tracking tool much like Trello, and the cards also serve as issue items that can be solved and linked to repository commits. It also has a fully history of the exact date and time anything was altered, so tracking any changes became a breeze (particularly when it came to needing to add versioning to all of our documentation).  

## Paper prototype never tested  

Our team had full intentions from the beginning of the project to use paper prototypes to test the design of the system with users before it was developed. However, due to illnesses and other commitments, our team lost a few weeks worth of time on the project that could have been used for this. Ultimately, it was marked as a non-critical step in development and never undertaken. 
However, thanks to the intent of using paper prototyping, we had a prototype to show the client during our feasibility presentation to get some early feedback on our design.  
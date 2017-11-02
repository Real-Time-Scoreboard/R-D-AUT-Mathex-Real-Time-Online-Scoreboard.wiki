The purpose of this design evaluation report is to highlight the changes to the design of the system throughout the life of this project and give rationale for these changes. It also includes any considerations for additions or changes to project that were not undertaken, and the reasons for this. 

## Introduction  

This first requirement list was gathered after first meeting the client and asking him about the system he wanted us to help build. 

Functional requirements: | -  
 --- | ---    
 | **Overall System:**  
1.1 | The system infrastructure must run on a Windows PC.  
1.2 | The system must be accessible to users through most mobile devices.  
1.3 | The system software must be released on GPL or another open-source license.  
1.4 | The system must be able to handle requests from 500 or more users at one time.  
1.5 | The system must have a database.  
1.6 | The system must have a page with higher user privileges for judges.    
1.7 | The system must have secure login credentials for judges.  
1.8 | The system must have a page with view only privileges for audience members.  
1.9 | The system must run in real-time.  
 --- | ---   
 | **Database Functionality:**  
2.1 | The system must store the list of teams.  
2.2 | The system must be able to store input from a judge.  
2.3 | The system must be able to update correct answer scores for each team.  
2.4 | The system must be able to update incorrect answer scores for each team.  
2.5 | The system must be able to update number of passes for each team.  
2.6 | The system must organise teams by their correct answer scores, minus incorrect  answer scores, numerically.  
2.7 | The system must organise teams alphabetically by name.  
2.8 | The system must be able to search for a specified team and display the correct scores for that team.  
2.9 | The system must be able to access all teams and their scores simultaneously.  
2.10 | The system must store login IDs for judges.  
2.11 | The system must store passwords for judges.  
2.12 | The system must give edit privileges to judges when they input the correct login ID and password combination.  
 --- | ---  
 | **Interface Functionality:**  
3.1 | The system must have text box inputs for:  
3.1.1 | Judge login ID.  
3.1.2 | Judge login password.  
3.1.3 | Search for team.  
3.2 | The system must have a submit button that sends the data from the text boxes to the database.  
3.3 | The system must return a searched team when the team name is entered correctly.  
3.3.1 | The system must be able to search without case-sensitivity.  
3.3.2 | The system must display an error message under the text box when the input returns no results.  
3.4  | The system must display the following upon returning a team:  
3.4.1 | The team name.  
3.4.2 | The team’s numerical position on the leaderboard (i.e. 1st, 2nd etc).  
3.4.3 | The team’s scores.  
3.5 | The system must have input buttons for judges as follows:  
3.5.1 | A ‘correct’ button.  
3.5.2 | An ‘incorrect’ button.  
3.5.3 | A ‘pass’ button.  
3.5.4 | Buttons must be time-delayed so the judge must hold the button down for at least 2 seconds before input is sent to the database.  
3.5.5 | Buttons must display a confirmation when data is sent to the database.  
3.5.6 | Buttons must deactivate when data is sent.  
3.5.7 | Buttons must reactivate when the user lifts their finger/cursor off the button.  
3.6 | The system must display all of the teams’ scores on a leaderboard.  
3.6.1 | The system must show the scores in a graphical format (bars).  
 --- | ---
 | **Non-functional requirements:**  
1 | The system must be robust and maintainable.  
2 | The system must be well documented, to allow another team to continue working on it if necessary.  
3 | The system must be easy to use.  
4 | The system must be scalable.  
5 | The system must display the AUT logo on the interface at all times where possible.   

We expanded this list after meeting with the Mathex judge, completing our [Feasibility Study](https://github.com/Hayley-Belle/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/wiki/Feasibility-Study) and [Domain Models](https://github.com/Hayley-Belle/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/wiki/Development-Diagrams).  
We were able to reach a list of [User Stories](https://github.com/Hayley-Belle/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/wiki/User-Stories) for creating a prototype.

## 

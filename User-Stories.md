## Guide  
![](https://github.com/Hayley-Belle/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/Development/DomainsModel/user%20story%20guide.png)  
## Versions  
Version | Author(s) | Notes  
 --- | --- | ---  
0.1 | Vinicius, Karanjit, Alex & Jin | Created draft list of user stories  
0.2 | Vinicius | Moved to spreadsheet  
0.3 | Vinicius | Updated spreadsheet  
0.4 | Hayley-Belle | Added dependencies  
1.0 | Hayley-Belle | Added additional stories  

## Login User Stories

Key | User Story|	Priority |	Schedule|	Dependencies  
 --- | --- | --- | --- | ---  							
US1	|As a user, I want to be able to select between being a spectator or a privileged user so that I can use either of their features.	|3|	2|   	
US2	|As a privileged user, I want to be able to log in with a user name and password so that I can securely access my account.	|3|	4|  	 
US3	|As a user, I want to be redirected to my user type properly so that I don’t have to navigate to it manually.  |	2|	1	|  
US4	|As a user, I want to be able to log out so that no one else can access the account when I am not using it.|	3|	3|  	
				
				
## Admin User Stories	

Key | User Story|	Priority |	Schedule|	Dependencies  
 --- | --- | --- | --- | ---  				
US5|	As an admin, I want to create a competition so that teams can be added to it.	|4	|2|  	
US6|	As an admin, I want to add teams to the system so that they can be assigned to competitions.|	3|	2|	US5  
US7|	As an admin, I want to be able to delete a team from the system.|	1	|1	|US6  
US8|	As an admin, I want to edit teams in the system so that the details can be modified.	|2	|1|	US6  
US8.1|	    Team details should include team name (school)| | |  			
US8.2|	    Team details should include team members | | |  		
US8.3|	    Team details should include team score | | |  		
US8.4|	    Team details should include number of passes | | |  			
US9|	As an admin, I want to assign teams to a competition so that they can be marked and spectated.|	3	|1	|US6  
US10|	As an admin, I want to be able to remove a team from a competition so they are no longer part of the competition.|	1	|1	|US9  
US11|	As an admin, I want to be able to start a competition so that the teams can begin competing.|	4	|2|	US5  
US12|	As an admin, I want to be able to delete a competition so that it can be removed if it is not going to be used any longer.	|2|	1|	US5  
US13|	As an admin, I want to be able to add privileged users to the system.|	3	|1	|  
US14|	As an admin, I want to be able to edit privileged user details in the system so that their details can be modified.|	1	|1|	US13  
US15|	As an admin, I want to be able to remove privileged users from the system so that they no longer have access to the system.	|1	|1|	US13  
				
## Marker User Stories		
					
Key | User Story|	Priority |	Schedule|	Dependencies  
 --- | --- | --- | --- | ---  					
US16|	As a marker, I want to be able to select the teams to mark so that I can choose between them.	|4	|4|  	
US16.1|	 As a marker, I want to be able to select teams from a drop-box menu so that I don’t have to type| | |  			
US16.2|	  As a marker, I want to be able to select teams using a search bar so that I can quickly type and find the team I want to mark.	| | |  			
US17|	As a marker, I want to be able to deselect any team that I have chosen to mark so that other markers can select that team to mark.|	3	|2|	US16  
US18|	As a marker, I want to be able to interchange between my selected teams to mark so that I can efficiently mark each team without delays.	|4	|4	|US16  
US19|	As a marker, I want to be the only marker assigned to a specific team so that there is no conflict in marking.	|4	|2|	US16  
US20|	As a marker, I want to enter a correctly answered question for a team so that score is updated correctly.|	4|	2	|US16  
US21|	As a marker, I want to undo my previous action so that I can reverse my erroneous inputs.|	3	|4|	US20  
US22|	As a marker, I want to be able to pass a question to a team so that a team can answer the next question.|	4|	2|	US16  
US23|	As a marker, I want to be request to confirm any of my actions so that I don’t make mistakes.|	2	|1	|US20, US21, US22  
US24|	As a marker, I want to receive feedback as confirmation messagesfrom the application for all my interactions so that I know it has been successful. |	1	|3	|US23  
				
## Spectator User Stories  

Key | User Story|	Priority |	Schedule|	Dependencies  
 --- | --- | --- | --- | ---  					
US25|	As a spectator, I want to be able to see the scoreboard in a graphical format so that the scores are easier to interpret.|	5|	5|  	
US26|	As a spectator, I want to be able to see the scoreboard in the form of a table so that I can view the scoreboard information in a simple format.|	4	|5	|  
US27|	As a spectator, I want to be able to switch the scoreboard view so that I can personalise the page to my needs.|	3|	4|	US25, US26  
US28|	As a spectator, I want to constantly update the scoreboard so that the system functions in real time.|	4	|4|  	
US29|	As a spectator, I want to select a particular team from a drop-down list so that I can view their stats specifically.	|3	|2|  	
US30|	As a spectator, I want to be able to search for a team so I can find and focus on that particular team.	|3	|2|  	
US31|	As a spectator, I want to see the advanced statistics for the top team in the competition so that I can track their progress closely.|	2|	2|  	
US32|	As a spectator, I want to see the advanced statistics for my selected team so that I can track their progress closely.	|4	|2	|US29/US30  
US33|	As a spectator, I want to sort the scoreboard numerically so that I can compare the progress of different teams in the competition.	|3	|1|  	
US34|	As a spectator, I want to sort the scoreboard alphabetically so that I can find particular teams in the competition.	|2	|1|  	
US35|	As a spectator, I want the scoreboard to be sorted numerically by default.	|1	|1	|US33  

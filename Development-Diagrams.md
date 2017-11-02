# Overall Models  

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Vinicius	|Initial draft  
0.2|	Hayley-Belle	|Proofread and reorganised  
0.3|	Vinicius	|Various edits  
0.4|	Karanjit	|Grammatical edits  
0.5|	Karanjit	|Further grammatical edits  
0.6|	Karanjit	|Various Edits  
1.0|	Karanjit	|Finalised  

[Overall Model - High level](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Overall%20Model/Initial_Overall_domains_class_Diagram_v2.1.vsdx)  

This model provides an overall look at the classes for the system and their associations.  
Useful for understanding the build of the prototype.

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Hayley-Belle	|Initial draft  
1.0|	Karanjit	|Proofread and edited  

[Overall Model - Lower level](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Overall%20Model/Overall%20Domain%20Model%20v_3.vsdx)  

This model links up the logic of all domains through various types of diagrams. Useful for gaining an understanding of how the system works.  

***  

# Admin Domain  
This domain contains the functions of the system that an administrator user will use to set up the scoreboard and manage the data inputs and outputs. This domain is highly valuable in the sense that it can be expanded to include many additional marketable features for the system.

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Karanjit|	Initial draft  
1.0|	Karanjit|	Removed deactivation  

[Activity Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Admin_Domain_Model/Admin%20Domain%20Activity%20Diagram.vsdx)  

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Karanjit|	Initial draft  
1.0|	Karanjit|	Removed deactivation  

[State Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Admin_Domain_Model/Admin%20domain%20state%20diagram.vsdx)  

***  

# Back-End Domain    
This domain covers the functions that happen behind the scenes. It sets up web pages and serves as a communication point between the Database and Front-End display. All the work that is necessary for keeping things running goes here.

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Vinicius|	Initial draft  
0.2|	Vinicius|	Various edits  
1.0|	Karanjit|	Proofread  

[Design](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Backend_Domain_Model/BackendDesign.vsdx)

***  

# Database Domain    
The Database contains all the information we need to store for the scoreboard, this domain includes the setup, manipulation and linking of the database.

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Vinicius|	Initial draft  
0.2|	Vinicius|	Updated with variables  
0.3|	Karanjit|	Removed unnecessary tables and fields  
0.4|	Karanjit|	Re-added assigned field  
1.0|	Karanjit|	Added attribute types  

[Design](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Database_Domain_Model/Minimum_Database_Design.vsdx)

***

# Leaderboard Domain    
This domain is the core visual part of the system, this handles everything that the spectator user sees and what the markers and admins are modifying. The scoreboard itself, which should display in "Real-Time" and inform the users how the competition is proceeding.

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Vinicius|	Initial draft  
0.2|	Karanjit|	Updated to fit naming conventions  
1.0|	Hayley-Belle|	Various corrections to layout  

[Activity Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Leaderboard_Domain_Model/Leaderboard%20activity%20diagram%20v_2.vsdx)  

### Versions  
Version | Author | Notes  
 --- | --- | ---  
1.0|	Karanjit|	Diagram created and proofread  

[Class Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Leaderboard_Domain_Model/Leaderboard%20class%20diagram.vsdx)  

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Karanjit|	Initial draft  
1.0|	Vinicius|	Updated to fit naming conventions  


[State Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Leaderboard_Domain_Model/Leaderboard%20state%20diagram.vsdx)  

***

# Login Domain  
The Login domain contains the functions for directing users to the correct pages and keeping administrative users' connection secure.

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Alex|	Initial draft  
0.2|	Vinicius|	Updated to fit naming conventions  
0.3|	Alex	|Proofread and additions  
1.0|	Hayley-Belle|	Various corrections to layout  

[State Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Login_Domain_Model/Login%20state%20diagram_v_2.vsdx)  

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Vinicius|	Initial draft  
0.2|	Vinicius|	Updated to fit naming conventions  
1.0|	Alex	|Proofread and additions  

[Sequence Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Login_Domain_Model/Login%20Domain%20_sequence%20Diagram.vsdx)  

***
  
# Marker Domain  
This domain is the part of the system that the Mathex markers will use to score the competition. Each marker is generally responsible to 2 teams, they can track these teams using the app and then award correct answers or pass for each question per team.  

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Vinicius|	Initial draft  
0.2|	Vinicius|	Updated to fit naming conventions   
1.0|	Hayley-Belle|	Proofread and edited  

[State Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Markers_Domain_model/Marker_state_diagram.vsdx)   

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Vinicius|	Initial draft  
1.0|	Vinicius|	Updated to fit naming conventions  

[Activity Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Markers_Domain_model/Markers_activityDiagram.vsdx)  

### Versions  
Version | Author | Notes  
 --- | --- | ---  
0.1|	Vinicius|	Initial draft  
0.2|	Vinicius|	Updated to fit naming conventions  
1.0|	Hayley-Belle|	Proofread and edited  

[Sequence Diagram](https://github.com/Real-Time-Scoreboard/R-D-AUT-Mathex-Real-Time-Online-Scoreboard/blob/master/Domain%20Models/Markers_Domain_model/Markers_sequenceDiagram.vsdx)

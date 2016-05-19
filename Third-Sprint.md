##Third Sprint

####**Members**:
* João Vicente - 78470 ([@jcvicente](https://github.com/jcvicente))  
* Jorge Pessoa - 78839 ([@jorge-pessoa](https://github.com/jorge-pessoa))  
* André Santos - 79676 ([@ags-rnd](https://github.com/ags-rnd))  
* Miguel Vera - 78980 ([@captainvera](https://github.com/captainvera))  
* Pedro Ascensão - 78961 ([@rafaascensao](https://github.com/rafaascencao))  
* Pedro Lopes - 78910 ([@pedroallenrevez](https://github.com/pedroallenrevez))

[Here](https://fenix.tecnico.ulisboa.pt/downloadFile/845043405447750/es16p3en.pdf) you can find the assignment for the third delivery (in [portuguese](https://fenix.tecnico.ulisboa.pt/downloadFile/845043405447749/es16p3.pdf))

[![UML diagram](https://github.com/tecnico-softeng/es16al_21-project/blob/master/info/myDrive.png "UML Diagram")](https://raw.githubusercontent.com/tecnico-softeng/es16al_21-project/master/info/myDrive.png?token=AQb-DPOc0iKcUS8iYg8rAca8mrZw6FA8ks5XIcj7wA%3D%3D)

####**Backlog**:

**Presentation Layer:**
* Login (login username [password])
* Change Working Directory (cwd [path])
* List (ls [path])
* Execute (do path [args]) 
* Write (update path text)
* Environment (env [name [value]])
* Key (token [username])

**Services Layer:**
* Add a variable
* Execute a file

**Business rules:**
* User guest (nobody, Guest, no password, rxwdr-x-)
* Root user login timeout is 10 minutes
* Each user now has a list of associations between a file extension (string) and an applica-
tion file
* When executing a file of a type other than an application, the its extension is used
to determine the application file to use, passing this file as argument to the application
* Password must have at least 8 characters in length.

###25th of April to 1st of May
| Days | Mon | Tue | Wed | Thu | Fri | Sat | Sun | To Do | Done |
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:-----:|:----:|
| 78470 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | [#76](https://github.com/tecnico-softeng/es16al_21-project/issues/76) [#78](https://github.com/tecnico-softeng/es16al_21-project/issues/78)| |
| 78839 | 0 | 1 | 0 | 2 | 1 | 0 | 0 | [#73](https://github.com/tecnico-softeng/es16al_21-project/issues/73) [#74](https://github.com/tecnico-softeng/es16al_21-project/issues/74) | |
| 78910 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | [#70](https://github.com/tecnico-softeng/es16al_21-project/issues/70)| |
| 78961 | 0 | 2 | 0 | 2 | 1 | 0 | 0 | | [#80](https://github.com/tecnico-softeng/es16al_21-project/issues/80) [#81](https://github.com/tecnico-softeng/es16al_21-project/issues/81) |
| 78980 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | [#76](https://github.com/tecnico-softeng/es16al_21-project/issues/76)| |
| 79676 | 0 | 0 | 2 | 0 | 1 | 1 | 0 | | |

78961 @rafaascensao : In this week I had to fix the XML import and export that wasn't working due to the refactorization done in the second sprint. These were easy tasks, and I was able to finish in time. 

79676 @ags-rnd : In the week I didn't have specific issues to work on, I mostly cleaned up the code to ease the management for the next assignement.

78980 @captainvera : Couldn't work much on the project due to personal reasons, shifted [#76](https://github.com/tecnico-softeng/es16al_21-project/issues/76) to [@jcvicente](https://github.com/jcvicente).
###2nd to 8th of May
| Days | Mon | Tue | Wed | Thu | Fri | Sat | Sun | To Do | Done |
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:-----:|:----:|
| 78470 | 0 | 1 | 2 | 1 | 2 | 2 | 0 | [#76](https://github.com/tecnico-softeng/es16al_21-project/issues/76) [#78](https://github.com/tecnico-softeng/es16al_21-project/issues/78)| |
| 78839 | 0 | 0 | 2 | 4 | 3 | 5 | 3 | [#74](https://github.com/tecnico-softeng/es16al_21-project/issues/74) [#83](https://github.com/tecnico-softeng/es16al_21-project/issues/83) [#89](https://github.com/tecnico-softeng/es16al_21-project/issues/74)|[#84](https://github.com/tecnico-softeng/es16al_21-project/issues/84) [#89](https://github.com/tecnico-softeng/es16al_21-project/issues/89)|
| 78910 | 0 | 2 | 5 | 3 | 5 | 0 | 4 | [#11](https://github.com/tecnico-softeng/es16al_21-project/issues/11)| |
| 78961 | 0 | 2 | 2 | 3 | 1 | 3 | 0 | | [#93](https://github.com/tecnico-softeng/es16al_21-project/issues/93) [#92](https://github.com/tecnico-softeng/es16al_21-project/issues/92) [#91](https://github.com/tecnico-softeng/es16al_21-project/issues/91)|
| 78980 | 2 | 0 | 1 | 0 | 6 | 2 | 4 | [#77](https://github.com/tecnico-softeng/es16al_21-project/issues/77)[#72](https://github.com/tecnico-softeng/es16al_21-project/issues/72)| [#70](https://github.com/tecnico-softeng/es16al_21-project/issues/70) [#71](https://github.com/tecnico-softeng/es16al_21-project/issues/71) |
| 79676 | 2 | 2 | 3 | 1 | 2 | 5 | 0 | [#66](https://github.com/tecnico-softeng/es16al_21-project/issues/67) [#69](https://github.com/tecnico-softeng/es16al_21-project/issues/69) [#67](https://github.com/tecnico-softeng/es16al_21-project/issues/67) [#79](https://github.com/tecnico-softeng/es16al_21-project/issues/79) [#90](https://github.com/tecnico-softeng/es16al_21-project/issues/90) | [#66](https://github.com/tecnico-softeng/es16al_21-project/issues/67) [#69](https://github.com/tecnico-softeng/es16al_21-project/issues/69) [#67](https://github.com/tecnico-softeng/es16al_21-project/issues/67) [#79](https://github.com/tecnico-softeng/es16al_21-project/issues/79) [#90](https://github.com/tecnico-softeng/es16al_21-project/issues/90) |

78961 @rafaascensao : In this week it was agreed that I should start the presentation layer, so I did the command, shell, myDriveShell, Login and Sys classes. However, I wasn't able to finish the Login class and the student @jorge-pessoa finished it.  

78839 @jorge-pessoa : I took responsability for the presentation layer. Issue #83 was unnecessary and was soon dropped after starting development. Most of presentation layer was achieved this week but only finished next week resulting in the diferecens between expected/achieved results.

79676 @ags-rnd: Finished up the cleaning up work, business rules guest user functionality and token management for the business rules added.

78980 @captainvera: Started and almost finished work on Environment Variables tests and service code. Added DTO's.

###9th to 15th of May
| Days | Mon | Tue | Wed | Thu | Fri | Sat | Sun | To Do | Done |
|:----:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:-----:|:----:|
| 78470 | 1 | 1 | 2 | 5 | 2 | 0 | 0 | |[#76](https://github.com/tecnico-softeng/es16al_21-project/issues/76) [#78](https://github.com/tecnico-softeng/es16al_21-project/issues/78) |
| 78839 | 0 | 3 | 2 | 1 | 4 | 2 | 1 | |[#79](https://github.com/tecnico-softeng/es16al_21-project/issues/79) [#85](https://github.com/tecnico-softeng/es16al_21-project/issues/85) [#86](https://github.com/tecnico-softeng/es16al_21-project/issues/86) [#87](https://github.com/tecnico-softeng/es16al_21-project/issues/88)|
| 78910 | 4 | 2 | 2 | 0 | 0 | 0 | 0 | |[#73](https://github.com/tecnico-softeng/es16al_21-project/issues/73) [#68] (https://github.com/tecnico-softeng/es16al_21-project/issues/68) [#82](https://github.com/tecnico-softeng/es16al_21-project/issues/82) [#11](https://github.com/tecnico-softeng/es16al_21-project/issues/11)|
| 78961 | 1 | 3 | 3 | 4 | 4 | 0 | 0 | | [#94](https://github.com/tecnico-softeng/es16al_21-project/issues/94) [#95](https://github.com/tecnico-softeng/es16al_21-project/issues/95) [#96](https://github.com/tecnico-softeng/es16al_21-project/issues/96) |
| 78980 | 4 | 1 | 0 | 6 | 2 | 0 | 0 | |[#77](https://github.com/tecnico-softeng/es16al_21-project/issues/77) [#72](https://github.com/tecnico-softeng/es16al_21-project/issues/72) |
| 79676 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | | |

78961 @rafaascensao: This was the last week of the project. This week was dedicated to fix bugs. Besides that, I did a Import XML service because we didn't want the domain layer talking directly with presentation layer.

78839 @jorge-pessoa: Execute file service and tests were delegated to 78910 with me only taking part in finishing the necessary tests. Presentation layer was finished with the expected results.

78980 @captainvera: Did the Logout service, Quit command, Integration Tests and helped fix the remainder of bugs.
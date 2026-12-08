Note: This is a summary of our bug reports. Bug reports and discussion was handled on the discord server for the project. 

[11/04]  
Compiler error regarding the inboxSize field in the GameData class  
-> fixed: forgot to mark the field as static  

[11/12]  
Several fields in classes are left public  
-> fixed: updated to private or global constants where appropriate  

[11/15]  
Close buttons on windows no longer working  
-> fixed: objects needed to be reattached in the inspector window after the files were moved into a new folder  

[12/02]  
Level and score no longer showing in top corners  
-> fixed: game object with the script was set to inactive  

[12/03]  
button for "continue to game" after user registration does not launch game  
-> fixed: misspelled word in registration code and "on click" was not set up on the button  
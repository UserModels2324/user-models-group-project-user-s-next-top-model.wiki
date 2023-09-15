# 1. Optimize timing of learning sessions
## **System Basics**
We want to design a system that suggests breaks or even the end of a study session when peoples overall performance decreases. Furthermore, the system should also send notifications to start a study session at optimal times during the day. This can only be done once the system learns the time of day that a person is most productive. This can be different for each person and will be determined based on earlier usage of the SlimStampen app while keeping the spacing effect in mind. More specifics will be described in the Algorithm section.

## **Interface**
For the first idea, it would be a nice idea to have an individuals average concentration time for each session based on previous performance lengths. This could be displayed before starting any exercises in the Home Screen. Having an exhaustion bar might be off putting for an individual during the task therefore I don’t think this would be a good idea. However I think having an AI teaching assistant in the corner would be nice. Then as the individual reaches their cut off point a prompt can be spoken from the teaching assistant.

## **Algorithm**
Identifying when to suggest breaks will require a simple model of previous performance on sessions. If there is a drop we can use this to estimate a threshold of maximum productive studying and suggest a break before this threshold is reached on future sessions, using any sessions where the suggestion is ignored to further refine the threshold for that user. Identifying the best time of day for a user to study will require gathering data on study session duration, individual item completion times, and accuracy, along with other performance metrics, at different times during the day. If a user engages with the platform sporadically throughout the day though this data can be obtained.

# 2.  Gamify progress 
## **System Basics**
We want to make a system that uses a reward system to motivate engagement with the app and to introduce fun in progressing. Other apps such as Duolingo already make use of such systems in which you can unlock rewards or win streaks based on consecutive days of engagement with the app.  We thought of also integrating a friend or class system in which you can interact with and see the progress of others. For further motivation, we thought of a system that ranks the "learners of the day" and awards extra rewards to the top 3. 

Furthermore, we thought of personalizing the reward system through user models. This user model will track which types of reward are most efficient for you and adjust the program accordingly. For example, an 8-year-old kid will probably respond differently to certain rewards compared to a teenager. 


## **Algorithm**
To establish the demographic data on which the algorithmic personalisation of the reward system will be based, we hope to combine a literature review with A/B Testing of various reward strategies to assess their influence on user engagement. This will be the basis for ongoing monitoring of user interactions within the app, like tracking usage patterns, gauging the effectiveness of rewards. As these models are essentially based on preferences, augmenting them with user feedback will be crucial for fine-tuning the reward system and ensuring it aligns with their individual preferences.


## **Interface**
Running with the gamification idea having a token system on the top right hand corner would be a good idea, that way progress throughout the game would correspond with the amount of coins they get. We could also have notifications for hours where you receive double points. Points would go towards customising your profile. Therefore there should be a page where you can ‘shop’ to edit your profile.

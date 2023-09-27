# Update on idea
We have decided to go with the suggest-a-break system. By calculating the average change in rate of forgetting across items per user we think fatigue could be tracked. For example, if the average change in rate of forgetting drops by a certain amount (and so the user is getting a lot more wrong or answers a lot slower than the system predicts they should) then the system will suggest a break.

# Cold start problem
The cold start problem for us would entail that the system is suggesting breaks at the wrong time due to too little data and too drastic changes in the rate of forgetting during early sessions. We thought we could solve this by letting the system estimate how 'good' it thinks its suggestion is and only letting it suggest a break if it estimates above a certain likelihood of giving a correct suggestion.
Would we need a training and a testing session to do this or could our user model learn the breaking system in one sessions if we increase the initial rate of forgetting? This way at the start of the first session the change in rate of forgetting should only be positive and no breaks would be suggested at the start of the very first session.

 SlimStampen claims that they need 3 repetitions to get a good estimate in rate of forgetting. 

# Dataset
We want to use flags of the world in our experiment and are discussing how many flags, from what region (or just a random sample) to ensure enough variation between 'easy' and 'difficult' flags. Thinking about just using all of the 193 flags. 

# Experiment
We need to have an experimental condition with fatigued people. We are looking into how to fatigue people best, either a very difficult task or a very boring task.


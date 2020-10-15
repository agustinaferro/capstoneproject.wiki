Do you ever think that someone could predict when and where there could be a car accident, and if the people involved would get hurt or won't? With data science, we can! And that's what we'll be doing in this project.
It's just a little of common sense to think of the **reasons that could cause a car accident: the road conditions, the weather, the signaling, the stupidity of the driver**. But **do these factors really influence the chances of having a car accident? or are they just related with the severity of the accident itself?**
For this project, we'll be using the **Seattle's report of collisions from 2004 till today** (you can click here to download it: [Collision data from Seattle](https://s3.us.cloud-object-storage.appdomain.cloud/cf-courses-data/CognitiveClass/DP0701EN/version-2/Data-Collisions.csv)). We'll focus just in a some info of this dataset: 
* **Collision address type**: was it on an intersection? on an alley? or just on a block?	
* **Location**: it's very important for this project, to know if the accident was on a bridge, a tunnel, an avenue, etc.
* **Severity**: This data would be helpful to know the severity of the accident, if it resulted on just material damage or injuries.
* **Count of vehicles involved**: were there just two cars involved or was it a multiple colission?
* **Junction type**: With this, we'll obtain more info about the place where it happened. 
* **Collision description and state code for that**: how was the accident? were two cars or was there a motocycle? did they collide on the left side or the right? 
* **Weather**: Do the weather really influence the probabilities of having a traffic accident?
* **Road conditions**: How important it is if the road is wet or isn't, for example?
* **Light conditions**: Does it has anything to do if there it happens on a bright day or on a dark night?
In the opposite of what we'll think at a first sight, We won't use the cases where there was speeding, because the obvious influence of this characteristic on the probabilities of having an accident.

We'll find the responses for this question on the next steps and we'll making an evaluation of it with **shiny colors and nice graphs** at the end. Thanks for reading!
![](https://pbs.twimg.com/media/ETNUpMDUMAAMw6I.jpg)
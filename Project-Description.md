### Old project description:  
We intend to research if the effect of adding audio stimuli to the typical visual only stimuli found in adaptive-fact-learning approaches such as slim-stampen has a positive effect on fact-retrieval.  
Slim-stampen utilizes a flashcard system that only shows the facts to be learned in plain text. We intend to compare this to a version of slim-stampen that also provides an auditory stimulus in addition to the visual stimulus.
As an example we can take the French word 'école' and its translation 'school' as the fact to be learned.  
The default flashcard system will show 'école' and 'school' as its translation in plain text.  
Our version will not only show 'école' in plain text, but also plays an audio file containing the pronunciation of 'école' as an extra stimulus for the participant.  
Our hypothesis is that this version of slim-stampen has a positive effect.  
This is based on the papers:  
Supporting Visual and Verbal Learning Preferences in a Second-Language Multimedia Learning Environment (Plass et al. 1998) and  
The Impact of Visual, Auditory, and Kinesthetic Learning Styles on Economics Education Teaching (Syofyan et al. 2018).


### Updated project description: 
After receiving feedback from the professor as well as other students, we made the following changes to our project: 
We will use a language that our test subjects are likely to be unfamiliar with. We tried to generate audio files for Swahili, however this turned out to be difficult to achieve. Therefore we opted to go with Portuguese. 
We also change the experiment from showing either only visual or visual + audio stimuli. Instead we will present the user with a mix of the two, and then while a model of the user is created based on the same conditions as default slimstampen, the system will learn whether or not the user benefits from having audio + visual stimuli, or just the visual stimuli. If the user does a better job remembering facts that were presented in both visual + audio format, new words will also be introduced and tested in this format.
This is done by using an update formula: FactChance += 0.1 * FactChance, with the smallest update value of 0.05.
This update rule kicks in after 5 minutes to make sure participants can familiarize themselves with the experiment and to not give too much weight to words introduced in the beginning.
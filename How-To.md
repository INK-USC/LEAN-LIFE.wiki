# How To Use:

### How to create a Project:

1. Log in using the user you created in step 6 of the set up.
2. Hit the *Create Project* button
3. Fill Project Fields
     * Choose the Project type (NER, RE, SA)
     * Explanation Type (Natural Language or Trigger)
     * Assigned Users
     * Name, Description
4. Upload documents per the presented format (csv and JSON formats supported, JSON is preferred for text parsing reasons, splitting on `,` isn't great)
5. Create the desired labels
6. Set Annotation Settings
     * Recommendation Type (Historical (NER, RE), Noun Phrase (NER))
     * Acquire Size (How many documents should be gotten from the db at a time)
7. (Optional) Upload annotations to be used as recommendations to annotators when appropraite, `Historical` recommendations
8. Start Annotating

### How to create addtional users:
Superuser

1. `cd annotation/src`
2. `python manage.py createsuperuser`

Normal User

1. `cd annotation/src`
2. `python manage.py shell`
     
     (a shell will pop up now, enter these commands)

     ```
     from django.contrib.auth.models import User
     user=User.objects.create_user('fill-username-in',  password='fill-password-in')
     user.save()
     ```

### How to annotate for the NER Task:

* Option 1: Highlight a word/phrase (span) in the presented text and select one of the Project's labels appearing just above the text.

* Option 2: Click on the provided recommendations in the `Recommendation Section`. These recommendations can be for both span detection and the appropriate label for the span (Historical, Explanation Soft Matching), or just span detection (Noun Phrase).

* If you have an explanation type set, the appropriate pop-up will appear to capture the explanation.

![NER](https://github.com/INK-USC/LEAN-LIFE/blob/master/annotation/src/server/static/images/NER_Annotation.gif)

### How to annotate for the RE Task:

* Select two entities, the first entity is the **Subject** of the Relation (the entity that is more central to the relation), while the second entity is the **Object** of the Relation (the entity that is associated with the subject). 
     * Example: **John** (Subject) is born in **May** (Object).

* At this point if recommendations are turned on, recommended labels are highlighted in red. Else just select the appropriate relation label.

* If you have an explanation type set, the appropriate pop-up will appear to capture the explanation.

![RE](https://github.com/INK-USC/LEAN-LIFE/blob/master/annotation/src/server/static/images/RE_Annotation.gif)

### How to annotate for the SA Task:

* If recommendations are turned on, recommended labels are highlighted in red, otherwise simply select a label for the provided text.

* If you have an explanation type set, the appropriate pop-up will appear to capture the explanation.

![SA](https://github.com/INK-USC/LEAN-LIFE/blob/master/annotation/src/server/static/images/RE_Annotation.gif)

### How to provide a Trigger Explanation:

* Triggers can be seen as an extractive form of explanations, where you select spans from the text that informs a person when they make a labeling decision.

* Per annotation we allow for the capture of up to 4 triggers
     * Triggers cannot overlap though

* Per trigger, spans do not have to be consecutive

* If you have selected the Trigger Explanation Type for your Project, the Trigger popup will appear after you make an annotation.
     * If you do not choose to leave an explanation for this annotation, you may hit the `x` button at the top right
     * If you do wish to leave an explanation, select the spans of text that helped you make your labeling decision
     * Once you have completed the first trigger, you can hit the plus button to create a new trigger
     * Distinct phrases/clues should appear as different triggers
          * Ex: "had dinner at", "the food", "spicy" should be three separate triggers for the example text: "I had a fantastic dinner at Xi'an Famous Foods, the food is always fresh and spicy!". These triggers would be associated with the annotation that "Xi'an Famous Foods" is a `restaurant`. 

* Another Example:
     * Text: Louis Armstrong, the great trumpet player, lived in Corona. 
     * Annotation: Corona is a LOC(ation)
     * Trigger: "lived in"

![Trigger](https://github.com/INK-USC/LEAN-LIFE/blob/master/annotation/src/server/static/images/TR_Explanation.gif)

### How to provide a Natural Language Explanation:

* Natural Language Explanations are written out reasons as to why you made a certain labeling decision. These reasons though must be parsable by the [NExT](https://github.com/INK-USC/NExT) parser, but we provide appropriate examples per task to help users write usable explanations.

* Per annotation we allow for the capture of up to 4 NL explanations

* If you have selected the Natural Language Explanation Type for your Project, the NL popup will appear after you make an annotation.
     * If you do not choose to leave an explanation for this annotation, you may hit the `x` button at the top right
     * If you do wish to leave an explanation, look through the available templates and fill in the blanks as you see fit
     * Once you have completed the first explanation, you can hit the plus button to create a new explanation
     * Distinct ideas/clues should appear as different nl explanations
          * If you want to use AND in your explanation, we request that you create another explanation instead

* Example:
     * Text: Louis Armstrong, the great trumpet player, lived in Corona.
     * Annotation: **Louis Armstrong**'s occupation is a **trumpet player**
     * NL Explanation: 
          1. The token  ','  appears between 'Louis Armstrong' and 'trumpet player'
          2. The token ',' appears to the right of 'trumpet player' by no more than 2 words
          3. There are no more than **5** words between 'Louis Armstrong' and 'trumpet player'

![NL](https://github.com/INK-USC/LEAN-LIFE/blob/master/annotation/src/server/static/images/NL_Explanation.gif)

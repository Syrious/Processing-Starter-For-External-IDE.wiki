# Step-by-step instruction on how to build a jar-file from within IntelliJ


Go to Files -> Project Structure

<img width="273" alt="2022-05-29 13_25_01-ProcessingTest" src="https://user-images.githubusercontent.com/8050391/170865971-9aacfd18-38ec-48ee-9e26-bf4761df70a9.png">

***

Find the 'Artifacts'-Tab. Click the + symbol and choose JAR -> 'From modules with dependencies'

<img width="638" alt="2022-05-29 13_26_01-ProcessingTest" src="https://user-images.githubusercontent.com/8050391/170866021-48aa8217-d95d-4f29-ab66-c6c76a2d6c70.png">

***

Click on the folder icon and choose `ProcessingStarter` as your Main class

<img width="878" alt="2022-05-29 13_28_32-Project Structure" src="https://user-images.githubusercontent.com/8050391/170866099-db6e5343-bb66-4019-b6de-5e75519bd194.png">

***

Your window should look like that (except for the path at the bottom)

<img width="431" alt="2022-05-29 13_29_38-Project Structure" src="https://user-images.githubusercontent.com/8050391/170866148-1ee618e0-ac04-4b27-a305-a15781ab75ff.png">

***

Click OK to get back to the Project Structure window. It should look something like that. No changes needed.

<img width="971" alt="2022-05-29 13_30_13-ProcessingTest" src="https://user-images.githubusercontent.com/8050391/170866196-2f58f317-18fe-4c2f-bd42-11cf12433fb1.png">

***

Click OK to close the window. Now head over to Build -> Build Artifacts...

<img width="532" alt="2022-05-29 13_30_39-ProcessingTest" src="https://user-images.githubusercontent.com/8050391/170866256-a2b7accf-13ee-4470-a53c-fd34628b56bd.png">

***

A popup shut open. Choose your jar file and 'Build'

<img width="295" alt="2022-05-29 13_31_11-ProcessingTest" src="https://user-images.githubusercontent.com/8050391/170866286-6d36b506-9d96-4637-bc53-5e6e65f782e2.png">

***

IntelliJ should now build the jar file and put it in your /out/ folder. Navigate to that folder an open a terminal or console

<img width="997" alt="2022-05-29 13_32_25-ProcessingTest_jar" src="https://user-images.githubusercontent.com/8050391/170866337-5e11b9b3-d125-4852-a23b-f375bab22b33.png">

***

Enter `java -jar ./<YOUR-JAR-FILENAME>.jar` 

<img width="926" alt="2022-05-29 13_34_59-ProcessingTest" src="https://user-images.githubusercontent.com/8050391/170866362-eda6061d-8ebe-4f9b-bef9-a1b60fc6aa7f.png">



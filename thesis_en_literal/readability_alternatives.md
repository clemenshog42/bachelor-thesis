# Readability alternatives – English (literal) translation

Every entry shows the **literal** sentence as it currently stands in `thesis_en_literal/` and a **readable alternative**.
The meaning is unchanged; only word order, calques and run-on sentences are fixed.
Entries marked **(DE)** are already hard to read or ungrammatical in the German source, so the German sentence may also be worth fixing.

---

## Kapitel 1 – Introduction (`einleitung.tex`)

1. **Literal:** Outdoor cats bring from time to time prey animals, such as e.g. mice or birds, along into the house, which can be very unpleasant for the owner.
   **Alternative:** From time to time, outdoor cats bring prey such as mice or birds into the house, which can be very unpleasant for their owners.

2. **Literal:** If one tries to solve this problem with pure object detection, pure single frames often prove to be error-prone.
   **Alternative:** When this problem is approached with object detection alone, decisions based on single frames often prove error-prone.

3. **Literal:** Motion blur or occlusions lead to the prey not being able to be detected with the required accuracy.
   **Alternative:** Motion blur and occlusions prevent the prey from being detected with the required accuracy.

4. **Literal:** This bachelor thesis deals with the artificial-intelligence-supported detection of prey animals in the mouth of a cat.
   **Alternative:** This bachelor thesis deals with the AI-based detection of prey in a cat's mouth.

5. **Literal:** …and to spare the cat owner the annoying catching of prey in the living space.
   **Alternative:** …and to spare cat owners the chore of chasing prey through their home.

6. **Literal:** Since the image recognition is, among other things, the heart of this project, I have dealt intensively with various algorithms.
   **Alternative:** Since image recognition is at the heart of this project, I studied various algorithms in depth.

7. **Literal:** YOLO26 achieves a high accuracy while it also remains real-time capable on end devices.
   **Alternative:** YOLO26 achieves high accuracy while still running in real time on edge devices.

8. **Literal:** Subsequently the ByteTrack algorithm comes into use.
   **Alternative:** Next, the ByteTrack algorithm is applied.

9. **Literal:** ByteTrack also ensures that each cat is unique should multiple cats be located on the video frame.
   **Alternative:** If several cats appear in the frame, ByteTrack also ensures that each one keeps a unique identity.

10. **Literal:** …one does not make a decision for every video frame but collects data across multiple video frames and makes a decision for these data as a whole.
    **Alternative:** …the system does not decide on every frame individually; instead, it collects results over several frames and decides on them as a whole.

11. **Literal:** …is a better solution than the pure assessment by single frames.
    **Alternative:** …is a better solution than assessing single frames alone.

## Kapitel 2 – Theoretical Foundations (`grundlagen.tex`)

12. **(DE)** **Literal:** In this chapter the theoretical foundations are explained, these form the foundation of this thesis. Exclusively technologies and algorithms are explained which are used in the final thesis.
    **Alternative:** This chapter explains the theoretical foundations on which this thesis is built. Only technologies and algorithms that are used in the final system are covered.

13. **Literal:** It determines not only the class of the object, but also the exact position at which the object is located.
    **Alternative:** It determines not only the class of the object, but also its exact position in the image.

14. **(DE)** **Literal:** The image is divided into a grid, for each grid cell the network predicts multiple bounding boxes…
    **Alternative:** The image is divided into a grid; for each grid cell, the network predicts multiple bounding boxes…

15. **Literal:** The class probability indicates how probably the detected object belongs to the class cat.
    **Alternative:** The class probability indicates how likely it is that the detected object belongs to the class "cat".

16. **(DE)** **Literal:** This is on the one hand important so that the system remains reliable and the cat does not have to wait too long in front of the flap.
    **Alternative:** Low latency keeps the system reliable and ensures that the cat does not have to wait long in front of the flap.
    *(The German "auf der einen Seite" has no "auf der anderen Seite", so the sentence is incomplete in both languages.)*

17. **Literal:** The model delivers for each detected cat the exact coordinates of its face, which forms the basis for the object tracking.
    **Alternative:** For each detected cat, the model returns the exact coordinates of its face, which form the basis for object tracking.

18. **Literal:** If a cat is located on a video, then each single frame of the video is considered separately. Each detected cat is therefore a new cat.
    **Alternative:** If a video shows a cat, every frame is processed separately, so every detection is treated as a new cat.

19. **(DE)** **Literal:** In this thesis an object detector (in this case YOLO26) generates the bounding boxes, these contain the exact coordinates of the objects, in our case of the face of the cat.
    **Alternative:** In this thesis, an object detector (YOLO26) generates the bounding boxes, which contain the exact coordinates of the objects – here, the cat's face.

20. **(DE)** **Literal:** It tries to assign the new detections to the known ones, should that not be possible a new identity is generated.
    **Alternative:** It tries to match new detections to known ones; if this is not possible, it creates a new identity.

21. **Literal:** In the case of ByteTrack this assigning happens through motion predictions which the Kalman filter makes.
    **Alternative:** ByteTrack performs this matching using motion predictions from a Kalman filter.

22. **(DE)** **Literal:** ByteTrack stands out from classic trackers by also using detections with low confidence value in order to prevent identity switches, so that this does not lead to false alarms, it assigns in the first step the bounding boxes with high confidence values. Subsequently the objects with the low confidence values are compared which could not be assigned in the previous step.
    **Alternative:** ByteTrack differs from classic trackers in that it also uses low-confidence detections to prevent identity switches. To avoid false matches, it first associates the high-confidence bounding boxes. It then matches the low-confidence detections to the tracks that remained unassigned in the first step.

23. **Literal:** Modern YOLO versions, as in our case YOLO26, offer precisely not only the object detection, but also the segmentation.
    **Alternative:** Modern YOLO versions such as YOLO26 support not only object detection but also segmentation.

24. **Literal:** While the object detection shows us where a cat is located, we however do not yet know whether a cat carries prey in its mouth or not.
    **Alternative:** Object detection shows where a cat is, but not whether it is carrying prey in its mouth.

25. **(DE)** **Literal:** This approach has the advantage that the segmentation no longer has to understand the whole image, the model merely receives a crop around the face of the cat, this approach requires a substantially smaller dataset, since the segmentation always receives a similar task with little variance.
    **Alternative:** The advantage of this approach is that the segmentation model does not have to interpret the whole image: it only receives a crop around the cat's face. Because the task always looks similar and varies little, a much smaller dataset is sufficient.

26. **Literal:** The highest confidence value of a crop indicates how probably the cat carries prey.
    **Alternative:** The highest confidence value of a crop indicates how likely it is that the cat is carrying prey.

27. **Literal:** …from which for each object through a weighted combination its own mask arises.
    **Alternative:** …which are combined with per-object weights to form each object's mask.

28. **(DE)** **Literal:** While the object detector and the segmentation deliver snapshots, which can certainly fluctuate, a state machine helps us with the decision. It aggregates the results of detector and segmentation temporally, thereby the result is not strongly influenced by outliers, and becomes more robust against errors.
    **Alternative:** The object detector and the segmentation model deliver snapshots that can fluctuate considerably. A state machine therefore aggregates their results over time, so that individual outliers have little influence and the decision becomes more robust.

29. **Literal:** Through certain events or fulfilling of certain conditions, the current state of the automaton is determined, e.g. if the average confidence value of the last 30 frames lies above 0.3, then the state machine switches to access denied.
    **Alternative:** Events or conditions determine the current state; for example, if the average confidence value of the last 30 frames exceeds 0.3, the state machine switches to "access denied".

30. **Literal:** The transition from a state usually also triggers actions, in our case we would open or close the cat flap.
    **Alternative:** A state transition usually also triggers an action – in our case, opening or locking the cat flap.

31. **Literal:** Condition for the switching is a timer. The action would be the switching of the traffic light.
    **Alternative:** The transitions are triggered by a timer, and the action is switching the light.

32. **Literal:** In our context the state machine serves to smooth inaccuracies of the object detection and segmentation.
    **Alternative:** In our context, the state machine smooths out inaccuracies of the object detection and segmentation.

33. **Literal:** From the number of true positive (TP), false positive (FP) and false negative results (FN) arise
    **Alternative:** Precision, recall and F1 score are computed from the number of true positives (TP), false positives (FP) and false negatives (FN):

## Kapitel 3 – Related Work (`verwandte_arbeiten.tex`)

34. **Literal:** Since only about 3 % of all homecomings of a cat take place with prey, the dataset is strongly imbalanced.
    **Alternative:** Since a cat brings prey home on only about 3 % of its returns, the dataset is highly imbalanced.

35. **Literal:** Hamm presented in 2019 a cat door which, with an AWS DeepLens camera and a model trained in Amazon SageMaker, detects whether their cat carries prey.
    **Alternative:** In 2019, Hamm presented a cat door that uses an AWS DeepLens camera and a model trained in Amazon SageMaker to detect whether the cat is carrying prey.

36. **Literal:** Locked is an existing microchip cat flap, by an additional RFID module disturbing the reading of the chip.
    **Alternative:** The system locks an existing microchip cat flap by using an additional RFID module to interfere with reading the chip.

37. **Literal:** The stated accuracies are therefore comparable neither among each other nor with the results of this thesis.
    **Alternative:** The stated accuracies can therefore be compared neither with each other nor with the results of this thesis.

## Kapitel 4 – Material (`material.tex`)

38. **(DE)** **Literal:** Either datasets were quantitatively or qualitatively too low-grade.
    **Alternative:** The available datasets were either too small or of too low quality.

39. **Literal:** Through this way the YOLO26 model could be trained with sufficient accuracy.
    **Alternative:** In this way, the YOLO26 model could be trained to sufficient accuracy.

40. **(DE)** **Literal:** The training of the models requires, compared to the pure usage, very resource-intensive, therefore I outsourced the training in order to get to results quickly.
    **Alternative:** Training the models is far more resource-intensive than running them, so I moved the training to an external platform to obtain results quickly.
    *(The German sentence is ungrammatical: "benötigt … sehr ressourcenintensiv".)*

41. **(DE)** **Literal:** The later tests were first tested on my local system architecture and subsequently also on a single-board computer, in this case on the Raspberry Pi 5.
    **Alternative:** The system was then tested first on my local machine and afterwards on a single-board computer, the Raspberry Pi 5.

42. **Literal:** …since these are specially optimised for ARM architectures, which is used by our single-board computer.
    **Alternative:** …since this format is optimised for the ARM architecture used by our single-board computer.

## Kapitel 5 – Methodology (`methodik.tex`)

43. **Literal:** In this chapter the conceptual development and technical implementation of the presented detection system of this thesis is explained.
    **Alternative:** This chapter explains the conceptual development and technical implementation of the detection system presented in this thesis.

44. **Literal:** …and then makes a final decision, in which state (e.g. "cat with prey") the tracked objects are located.
    **Alternative:** …and then decides which state (e.g. "cat with prey") each tracked cat is in.

45. **Literal:** Since cats bring their prey into the house not only during the day at optimal exposure, a central requirement on the system is that it also functions at night and in poor exposure.
    **Alternative:** Since cats do not only bring prey home in daylight, a central requirement is that the system also works at night and in poor lighting.

46. **Literal:** So that the neural network does not learn the colour information, all images are converted to grayscale images before the training and the inference.
    **Alternative:** To prevent the network from relying on colour information, all images are converted to grayscale before training and inference.

47. **Literal:** It is the smallest and offers high detection accuracy while it delivers the necessary inference speed for single-board computers.
    **Alternative:** It is the smallest variant and combines high detection accuracy with the inference speed required on single-board computers.

48. **Literal:** For this an algorithm was developed which specifies the width of the box through the ears and the height through the ears and the mouth.
    **Alternative:** For this purpose, an algorithm was developed that derives the box width from the ears and the box height from the ears and the mouth.

49. **Literal:** The fine-tuning of the YOLO26n model took place over 100 epochs and an image resolution of 640x640 pixels and the standard YOLO augmentation. To avoid an overfitting of the model, the training is aborted should in the last ten epochs no more improvement occur.
    **Alternative:** The YOLO26n model was fine-tuned for 100 epochs at a resolution of 640x640 pixels using the standard YOLO augmentation. To avoid overfitting, training stops early if there is no improvement for ten epochs.

50. **Literal:** Cats with prey on the other hand are difficult to get, either they are qualitatively inferior or protected by copyright.
    **Alternative:** Images of cats with prey, on the other hand, are hard to obtain: most are of poor quality or protected by copyright.

51. **Literal:** The images of cats with prey, I therefore had generated by Gemini.
    **Alternative:** I therefore had Gemini generate the images of cats with prey.

52. **(DE)** **Literal:** Since the input of the segmentation model is the output of the detector, both must receive the required information. While the detector works best when it is trained only on the cat face, it also needs the information of what is located below the mouth of the cat face.
    **Alternative:** Since the segmentation model takes the detector's output as input, the crop must contain all the information it needs. The detector works best when trained on the cat face alone, but the segmentation model also needs to see what is below the cat's mouth.
    *(In the German sentence, "er" grammatically refers to the detector, but the segmentation model is meant.)*

53. **Literal:** …in order to make sure that the prey is in the image.
    **Alternative:** …to make sure that the prey is inside the crop.

54. **Literal:** Due to the fact that we are already located in the Ultralytics environment…
    **Alternative:** Since we already work within the Ultralytics ecosystem…

55. **Literal:** Due to the fact that the dataset of the model is relatively small, strong reliance is placed here on data augmentation…
    **Alternative:** Since the dataset is relatively small, training relies heavily on data augmentation…

56. **Literal:** If e.g. the prey is briefly occluded, that would have the consequence that the cat is allowed into the house.
    **Alternative:** If, for example, the prey is briefly occluded, the cat would be let into the house.

57. **Literal:** So that this problem is dampened, the object detection was extended by the ByteTrack algorithm.
    **Alternative:** To mitigate this problem, the object detection was extended with the ByteTrack algorithm.

58. **Literal:** So that now the system decision is not made by the most current frame, … The current state is recomputed at each image, whereby simply the moving average of the history is computed.
    **Alternative:** So that the decision does not depend on the latest frame alone, … With each new frame, the state is recomputed from the moving average of this history.

59. **Literal:** …a part of the region is missing in which the prey would be located.
    **Alternative:** …part of the region where the prey would be is missing.

60. **Literal:** Thereby, among cats without complete history, only those are considered that are visible in the current frame. If the tracker assigns a new identity to a cat, the left-behind, short-lived track thus does not block the unlocking.
    **Alternative:** Cats without a complete history are only taken into account if they are visible in the current frame. As a result, if the tracker assigns a cat a new identity, the abandoned short-lived track does not block unlocking.

## Kapitel 6 – Implementation (`implementierung.tex`)

61. **Literal:** Thereby the paths (absolute or relative) to the models are completed.
    **Alternative:** Both absolute and relative model paths are resolved.

62. **Literal:** Subsequently the object detection is called, through the call of the method `track` with the parameter `tracker='bytetrack.yaml'` the ByteTrack tracker integrated in Ultralytics is activated, which delivers us the bounding boxes together with object IDs.
    **Alternative:** It then runs object detection by calling `track` with the parameter `tracker='bytetrack.yaml'`, which activates the ByteTrack tracker built into Ultralytics and returns the bounding boxes together with their object IDs.

63. **Literal:** Through the extending downwards we ensure that the model receives sufficient information…
    **Alternative:** Extending the box downwards ensures that the model receives enough information…

64. **Literal:** Thereby the manual memory management is completely spared.
    **Alternative:** This removes the need for manual memory management.

65. **(DE)** **Literal:** This forms the heart of the class, it receives a video frame passed as parameter, after that it iterates over all detected cats, whereby for each object the segmentation is carried out. In the last step the state machine is then updated and the visualisations … are drawn onto the image.
    **Alternative:** This method is the core of the class: it receives a video frame, iterates over all detected cats and runs the segmentation for each of them. Finally, it updates the state machine and draws the visualisations (bounding boxes and state) onto the frame.

66. **Literal:** How difficult it is to collect qualitatively high-quality data of cats with prey, was already mentioned in Chapter 4.
    **Alternative:** Chapter 4 already noted how difficult it is to collect high-quality images of cats with prey.

67. **Literal:** Through polymorphism different kinds can be created.
    **Alternative:** Different flap types are implemented as subclasses.

68. **Literal:** The derivation `SimulationCatflap` is used for simulation, the video frames here are delivered by a video, locking and unlocking of the flap is simulated by an output to the console.
    **Alternative:** The subclass `SimulationCatflap` is used for simulation: it reads frames from a video file and simulates locking and unlocking with console output.

69. **(DE)** **Literal:** Furthermore this part is important for testing how many images per second the Raspberry Pi 5 can process.
    **Alternative:** It is also used to measure how many frames per second the Raspberry Pi 5 can process.

## Kapitel 7 – Tests and Analyses (`analysen.tex`)

70. **Literal:** In focus thereby stands the question whether the improvements … are more reliable than…
    **Alternative:** The focus is on whether the improvements … are more reliable than…

71. **Literal:** Particularly interesting thereby are the loss functions, which indicate how many errors happened on the respective dataset (training or validation).
    **Alternative:** The loss curves are particularly interesting, as they show how large the error is on the training and validation sets.

72. **Literal:** The information of the confusion matrices thereby gives insight into how many objects were detected, wrongly detected or invented by the model.
    **Alternative:** The confusion matrices show how many objects were detected correctly, misclassified, or detected where none exist.

73. **(DE)** **Literal:** Since the curve remains flat up to ≈ 0.85, i.e. here no cat is overlooked, it drops > 0.85 strongly.
    **Alternative:** The curve stays flat up to about 0.85, meaning that hardly any cat is missed, and drops sharply above that value.

74. **Literal:** In practice it shows that at a confidence threshold of ≈ 0.75 a good ratio between "cat is not detected" and "a cat is detected where there is none" arises.
    **Alternative:** In practice, a confidence threshold of about 0.75 gives a good balance between missed cats and false detections.

75. **Literal:** The decisive question however is, how does the system behave in practical use and which advantages does the processing pipeline offer compared to the pure detection and segmentation.
    **Alternative:** The decisive question, however, is how the system behaves in practice and what advantages the processing pipeline offers over detection and segmentation alone.

76. **Literal:** The test basis is formed by ten video pairs…
    **Alternative:** The test set consists of ten video pairs…

77. **Literal:** In the context of a cat flap the cat possesses from user perspective the highest priority.
    **Alternative:** From the user's perspective, the cat's well-being has the highest priority.

78. **Literal:** From this the following key figures result:
    **Alternative:** This yields the following metrics:

79. **Literal:** As point in time of the detection counts the beginning of the interval in which the face according to the reference annotation is clearly recognisable.
    **Alternative:** The time of detection is defined as the start of the interval in which the face is clearly visible according to the reference annotation.

80. **Literal:** The border rule additionally prevents frames in which the prey protrudes out of the crop from exonerating the cat.
    **Alternative:** In addition, the border rule prevents frames in which the prey is cut off by the crop from counting in the cat's favour.

81. **Literal:** In the scenes with two cats the tracker (ByteTrack) partially assigns the same cat multiple times a new identity.
    **Alternative:** In the scenes with two cats, the tracker (ByteTrack) sometimes assigns the same cat a new identity several times.

82. **Literal:** Attention! An initial lock is intended:
    **Alternative:** Note that the initial lock is intentional:

83. **Literal:** Individual wrong decisions of the segmentation model affect, without temporal aggregation, the state of the flap directly.
    **Alternative:** Without temporal aggregation, every wrong decision of the segmentation model directly affects the state of the flap.

84. **Literal:** From a time window of 15 frames on, the comfort error lies at thresholds from 0.3 on at 0.0 %.
    **Alternative:** For time windows of 15 frames or more and thresholds of 0.3 or higher, the comfort error is 0.0 %.

85. **Literal:** At the same time with the threshold as a rule the time until locking for cats with prey increases.
    **Alternative:** At the same time, a higher threshold generally increases the time until a cat with prey is locked out.

86. **Literal:** Chosen is the threshold 0.3, since a single false alarm thereby less easily lifts the average over the threshold.
    **Alternative:** The threshold 0.3 is chosen because a single false detection is less likely to push the average above it than at 0.2.

87. **Literal:** Both classes possess equally much data.
    **Alternative:** Both classes contain the same number of images.

88. **Literal:** The single-stage system overlooks with 6.5 % more cats than the face detector of the two-stage system (4.5 %). The clearest difference shows in the comfort error:
    **Alternative:** At 6.5 %, the single-stage system misses more cats than the face detector of the two-stage system (4.5 %). The largest difference is in the comfort error:

## Kapitel 8 – Discussion (`diskussion.tex`)

89. **Literal:** Thereby it is investigated to what extent the research goals were achieved, where the limits of the system lie and which functionalities were decisive for the quality.
    **Alternative:** It examines to what extent the research goals were achieved, where the system's limits lie and which features were decisive for its quality.

90. **Literal:** …whether a processing pipeline of …, enables a more robust prey detection compared to single-frame methods.
    **Alternative:** …whether a processing pipeline of … enables more robust prey detection than single-frame methods.

91. **Literal:** Through the help of the `StateMachine` in combination with ByteTrack this problem is clearly reduced.
    **Alternative:** Combining the `StateMachine` with ByteTrack considerably reduces this problem.

92. **Literal:** Thus it shows on the test data that the state machine is in this use case an essential part and is necessary for the reliability in real operation.
    **Alternative:** On the test data, the state machine thus proves to be an essential component that is necessary for reliable real-world operation.

93. **Literal:** How important these values are showed itself in the switch to the grayscale detector:
    **Alternative:** The importance of these values became apparent when switching to the grayscale detector:

94. **Literal:** From the analysis the limitations of the current system are shown precisely. Thereby the potential for future improvements arises:
    **Alternative:** The analysis reveals the limitations of the current system, which point to opportunities for future improvement:

95. **Literal:** Due to the fact that the camera captures a 2D image it cannot be distinguished how far away an object below the cat mouth is located. From this follows that the model cannot reliably separate the difference between background and prey.
    **Alternative:** Since the camera captures 2D images, it cannot tell how far away an object below the cat's mouth is. As a result, the model cannot reliably distinguish between background and prey.

96. **Literal:** When a cat runs hastily through the flap, very little time remains to make a clear statement. At a runtime of approx. 8 FPS only a handful of frames remain to the system for analysis.
    **Alternative:** If a cat rushes through the flap, there is very little time to reach a clear decision. At approx. 8 FPS, the system only has a handful of frames to analyse.

97. **(DE)** **Literal:** Goal of this thesis was also that the system is designed resource-efficiently in order to ensure that the inference can also operate locally on a single-board computer. Therefore the decision fell on a lightweight architecture…
    **Alternative:** Another goal of this thesis was a resource-efficient design, so that inference can run locally on a single-board computer. This led to the choice of a lightweight architecture…

98. **Literal:** The thereby lost accuracy is justified by the achieved performance (approx. 8 FPS).
    **Alternative:** The resulting loss in accuracy is justified by the achieved speed (approx. 8 FPS).

99. **(DE)** **Literal:** With the help of the model integrated in Chapter 6 for storing images in which the model was uncertain, exactly these gaps in the dataset can be filled.
    **Alternative:** The mechanism described in Chapter 6, which stores images in which the model was uncertain, can be used to fill exactly these gaps in the dataset.
    *(German says "Modell" but means "Mechanismus".)*

## Kapitel 9 – Summary and Outlook (`zusammenfassung.tex`)

100. **Literal:** Through the combination of multi-layered learning (Ger. mehrschichtiges Lernen, Engl. Deep Learning) and temporal aggregation…
     **Alternative:** By combining deep learning with temporal aggregation…

101. **(DE)** **Literal:** To prevent that the possible prey in the mouth of the cat is occluded, the crop of the face is extended by around one face height downwards.
     **Alternative:** To ensure that prey in the cat's mouth is not cut off, the face crop is extended downwards by about one face height.
     *("okkludiert" is the wrong word here: the prey is cut off, not occluded.)*

102. **Literal:** To compensate misclassifications, a cat must prove that it is clean.
     **Alternative:** To compensate for misclassifications, a cat must prove that it is clean.

103. **Literal:** The system wrongly unlocked the flap in no frame with prey and locked out no clean cat.
     **Alternative:** The system never unlocked the flap in a frame showing prey and never locked out a clean cat.

104. **Literal:** Clean cats wait for this on average 2.0 seconds until the flap is unlocked.
     **Alternative:** In return, clean cats wait 2.0 seconds on average until the flap is unlocked.

105. **Literal:** …and runs with on average 8 images per second resource-efficiently on local end devices.
     **Alternative:** …and runs efficiently on local devices at an average of 8 frames per second.

106. **Literal:** This opens up the possibility to identify concrete starting points for future improvements.
     **Alternative:** These point to concrete opportunities for future improvement.

107. **Literal:** To automate this goal, the application has a functionality that stores images in which the image segmentation was uncertain.
     **Alternative:** To automate this, the application includes a feature that stores images in which the segmentation was uncertain.

108. **Literal:** Thereby we can collect more data of the cat in the same time, which would improve the temporal smoothing.
     **Alternative:** This would allow more frames of the cat to be collected in the same amount of time, improving the temporal smoothing.

109. **Literal:** It solves the problem of the unwanted prey entry by cats reliably…
     **Alternative:** It reliably prevents cats from bringing prey into the house…

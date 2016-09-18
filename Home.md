# Welcome to the Thesis-ITS wiki!


***

**Listed below are important parts of the system that are already finished and only needs small fixes or improvemments:**
## Models
### Lessons
* [Lesson](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/domain/lesson/Lesson.java) - base class for all types of lessons and exercises
* [TextLesson](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/domain/lesson/TextLesson.java)
* [VideoLesson](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/domain/lesson/VideoLesson.java)

### Exercises
* [Exercise](https://github.com/robertoguazon/Thesis-ITS/blob/master/Exercise/src/com/westlyf/domain/exercise/Exercise.java) - base class for all type of exercises
* [QuizExercise](https://github.com/robertoguazon/Thesis-ITS/blob/master/Exercise/src/com/westlyf/domain/exercise/quiz/QuizExercise.java)
* [Exam](https://github.com/robertoguazon/Thesis-ITS/blob/master/Exercise/src/com/westlyf/domain/exercise/quiz/Exam.java) - similar to and extends quizzes, nothing new but separated for future enhancements
* [PracticalExercise](https://github.com/robertoguazon/Thesis-ITS/blob/master/RunTimeCompilation/src/main/java/com/westlyf/domain/exercise/practical/PracticalExercise.java) - base class for all types of practical exercises
* [PracticalPrintExercise](https://github.com/robertoguazon/Thesis-ITS/blob/master/RunTimeCompilation/src/main/java/com/westlyf/domain/exercise/practical/PracticalPrintExercise.java) - needs to print a specific output using System.out.println();
* [PracticalReturnExercise](https://github.com/robertoguazon/Thesis-ITS/blob/master/RunTimeCompilation/src/main/java/com/westlyf/domain/exercise/practical/PracticalReturnExercise.java) - needs to make a method that accepts and returns specific parameters and values respectively
* [VideoPracticalExercise](https://github.com/robertoguazon/Thesis-ITS/blob/master/Exercise/src/com/westlyf/domain/exercise/mix/VideoPracticalExercise.java) - mix of Video Lesson and Practical Exercise

### Miscellaneous
* [User](https://github.com/robertoguazon/Thesis-ITS/blob/master/User/src/com/westlyf/user/User.java) - with history (keeps track of lesson views, score of exercises, and contains methods for score percentage)

***
##Databases
* [LessonDatabase](https://github.com/robertoguazon/Thesis-ITS/blob/master/Database/src/com/westlyf/database/LessonDatabase.java)
* [ExerciseDatabase](https://github.com/robertoguazon/Thesis-ITS/blob/master/Database/src/com/westlyf/database/ExerciseDatabase.java)
* [ExamDatabase](https://github.com/robertoguazon/Thesis-ITS/blob/master/Database/src/com/westlyf/database/ExamDatabase.java)

_-you can get the lesson(s), exercise(s), exam(s) or etc. from each specific databases using the following:_
* `LessonDatabase.getTextLessonUsingLID("lid627925056887413");` returns a match (unique id)
* `LessonDatabase.getTextLessonUsingTitle("sample test");` - returns a match (unique title)
* `LessonDatabase.getTextLessonsUsingTagsExactly("sample,test,");` - returns an **ArrayList** of matches (matches all tags)
* `LessonDatabase.getTextLessonsUsingTagsContains("sample", "test");` - returns an **ArrayList** of matches (contains some of the tags)

_-you can store the lesson, exercise, exam or etc. from each specific databases using the following:_
* `LessonDatabase.storeData(textLesson);` or `LessonDatabase.storeData(videoLesson);`
* `ExerciseDatabase.storeData(quizExercise);` or `ExerciseDatabase.storeData(practicalPrintExercise);` - you can store exercises to lesson database since **Exercise.class** extends **Lesson.class**

***

## Views and Controllers
### [Controllers](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/Controllers.java) - class with static methods for working on the controllers

_-sample codes below using Controllers.class_
* `Controllers.loadAll();` - loads all controllers, must be called before using any methods in this class
* `Controllers.getNode(ControllerType.TEXT_LESSON_VIEWER, LessonDatabase.getTextLessonUsingLID("lid627925056887413"));` - getting parent node
* `Controllers.view(ControllerType.TEXT_LESSON_VIEWER, parentNode, lesson[can be null]);` - attaching the node to parentNode. Also, use null only if its a maker and not a viewer as this will set the lesson to the specified viewer.  

_-by the way the links below are directed to their controllers_
### Makers
* [Lesson Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/LessonMakerController.java) - for making text and video lessons ![Text Lesson Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/TextLessonMaker.PNG) ![Video Lesson Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/VideoLessonMaker.PNG)
* [Practical Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/PracticalExerciseMakerController.java) - for making PracticalPrintExercise and PracticalReturnExercise ![Practical Print Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/PracticalPrintExerciseMaker.PNG) ![Practical Return Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/PracticalReturnExerciseMaker.PNG)
* [Quiz Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/QuizExerciseMakerController.java) ![Quiz Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/QuizExerciseMaker.PNG)
* [Video Practical Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/VideoPracticalExerciseMakerController.java) ![Video Practical Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/VideoPracticalExerciseMaker.PNG)

### Viewers
* [Text Lesson Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/TextLessonViewerController.java) ![Text Lesson Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/TextLessonViewer.PNG)
* [Video Lesson Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/VideoLessonViewerController.java) ![Video Lesson Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/VideoLessonViewer.PNG)
* [Quiz Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/QuizExerciseViewerController.java) ![Quiz Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/QuizExerciseViewer.PNG)
* [Practical Print Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/PracticalPrintExerciseViewerController.java) ![Practical Print Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/PracticalPrintExerciseViewer.PNG)
* [Practical Return Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/PracticalReturnExerciseViewerController.java) ![Practical Return Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/PracticalReturnExerciseViewer.PNG)
* Video Practical Exercise Viewer - no controllers are needed for this one. However Video Lesson Viewer controller and Practical Exercise controllers are used. ![Video Practical Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/VideoPracticalExerciseViewer.PNG)

### [Level](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/domain/lesson/Level.java)
_-not finished, sample only_
![Level Dropdown](https://github.com/robertoguazon/Thesis-ITS/blob/master/documentation/pictures/Level_DropDown.PNG)
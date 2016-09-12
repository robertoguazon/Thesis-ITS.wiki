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


### Miscellaneous
* [User](https://github.com/robertoguazon/Thesis-ITS/blob/master/User/src/com/westlyf/user/User.java) - with history (keeps track of lesson views, score of exercises, and contains methods for score percentage)

***
##Databases
* [LessonDatabase](https://github.com/robertoguazon/Thesis-ITS/blob/master/Database/src/com/westlyf/database/LessonDatabase.java)
* [ExerciseDatabase](https://github.com/robertoguazon/Thesis-ITS/blob/master/Database/src/com/westlyf/database/ExerciseDatabase.java)
* [ExamDatabase](https://github.com/robertoguazon/Thesis-ITS/blob/master/Database/src/com/westlyf/database/ExamDatabase.java)

***

## Views and Controllers
### [Controllers](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/Controllers.java) - class with static methods for working on the controllers

_-sample codes below using Controllers.class_
* `Controllers.loadAll();` - loads all controllers, must be called before using any methods in this class
* `Controllers.getNode(ControllerType.TEXT_LESSON_VIEWER, LessonDatabase.getTextLessonUsingLID("lid627925056887413"));` - getting parent node
* `Controllers.view(ControllerType.TEXT_LESSON_VIEWER, parentNode, lesson[can be null]);` - Attaching the node to parentNode. Also, use null if its a maker and not a viewer  

_-by the way the links below are directed to their controllers_
### Makers
* [Lesson Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/LessonMakerController.java) - for making text and video lessons
* [Practical Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/PracticalExerciseMakerController.java) - for making PracticalPrintExercise and PracticalReturnExercise
* [Quiz Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/QuizExerciseMakerController.java)

### Viewers
* [Text Lesson Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/TextLessonViewerController.java)
* [Video Lesson Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/VideoLessonViewerController.java)
* [Quiz Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/QuizExerciseViewerController.java)
* [Practical Print Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/PracticalPrintExerciseViewerController.java)
* [Practical Return Exercise Viewer](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/PracticalReturnExerciseViewerController.java)
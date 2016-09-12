# Welcome to the Thesis-ITS wiki!


***

**Listed below are important parts of the system that are already finished and only needs small fixes or improvemments:**
## Models w/ database push and pull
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

***

## Views and Controllers
### Makers
* [Lesson Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/LessonMakerController.java) - for making text and video lessons
* [Practical Exercise Maker](https://github.com/robertoguazon/Thesis-ITS/blob/master/Lesson/src/com/westlyf/controller/PracticalExerciseMakerController.java) - for making PracticalPrintExercise and PracticalReturnExercise
* 
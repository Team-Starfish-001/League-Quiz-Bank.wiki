## Each day: 
1. First review and merge any outstanding PRs to master (shouldn't be more than one since we are working together via VS Code LiveShare).
2. Review progress from last week.
3. The topic and goals for the day - theoretical and practical.
4. Share link to liveshare on wiki, everyone joins a single users machine.
5. All work for the class happens on a branch created for that day.
6. Person who hosted the class on their machine must push the branch to github and open a PR.

## Milestones:
1. User home Dashboard, 'Create Quiz' UI, login page, saving a new quiz to redux store. (React components, Redux state management, UI/UX/app design, git, eslint, github projects and issues, Continuous Integration with Travis CI)
2. Backend API for submitting a new quiz, fetching a list of quizes, fetching a quiz as a student, submitting an assigned quiz as a student. Frontend integration with api for above use cases. (Nodejs and express, SqlLite database, Sequelize object relational mapping, domain model design, redux-thunk, axios/fetch).  
3. User management (login/registration/roles), Class management (creating a class, adding/removing students), Admin interface (adding/removing teacher, editing quizes not owned). (JWT/OAuth)

## Class topics:
(to be updated according to progress)

**July 21** (with Robbie): Converting the dashboard quiz list to get data from redux.  Start updating CreateQuizView to store quiz data in redux.

**July 28**: Continue moving CreateQuizView state out of the components and into redux.
  1. Action creators: setTitle, setDescription, setLevel, setClass, addQuestion, updateQuestion, removeQuestion, saveQuiz.
  2. Redux case statements for the above actions.  Use the appropriate reducer (quiz, question).  Reducer unit tests.
  3. Begin refactoring TeacherCreateQuizView, incorporating the redux state.  Use connect and mapStateToProps. Try to move away form hard coding the option/answer number for each handler or state property.

**August 4** (with Robbie):  Continue refactoring/moving create quiz state to redux. Focus on adding/editing questions.
  1. Can remove 'form' element, since we will submit with axios/fetch.
  2. Unit testing react components - QuizList, Question component.

Notes from class:
Ollie and Robbie added actions and reducer case statements to handle a simpler Question structure, that just has a prompt and an array of options. Each option is an object that contains a text property and a boolean isAnswer property.  We also connected the teacher view to the store and refactored the TeacherCreateQuizView and CreateQuestionObject to handle receiving the state from redux (rather than storing it locally) and to handle the simplified question structure.  When the user clicks 'Save Quiz', the quiz gets logged to the console.

**August 11**: Finish any simplifying/refactoring work with TeacherCreateQuizView, CreateQuestionObject, and the quiz reducer.  Some suggested tasks are:
  1. There is a bug when calling removeOption and removeQuestion.  There is a bug in the reducer logic. Write a unit test for delete question and delete option, then update the code so that it doesn't delete from the question/option selected to the end of the list.
  2. Make the option add/remove buttons look nice.
  3. Make the input components consistent.  Some are inputs and some are the MaterialUI Text field.
  4. Go through the codebase and see if there are some components we are not using.  Delete those.

**August 18** (with Robbie): Start of work towards second milestone.  Creating nodejs backend endpoints for get quizList and createQuiz
  1. QuizList endpoint returns mock data, createQuiz endpoint prints to backend console
  2. Introduce redux-thunk and axios/fetch. 
  3. Pull quizList from backend and send quiz using async actions.

Notes from class:
Ian, Ollie and Robbie began creating the first async actions for hitting the quiz api.  We installed the redux-thunk library, used applyMiddleware in the createStore call, and created the 3 new actions in the dashboardActions file.  We also added a spinner and a checkbox and fixed some bugs that popped up with updating the isAnswer property on the question options.  

**August 25**: Cleanup the styling in the CreateQuiz view.  Enable submitting the quiz to the saveQuiz endpoint.
  1. Migrate fetchQuizList call to dashboard.  We want the view to be connected to redux, not the QuizList.
  2. Connect the remaining fields (description and class) to redux.
  3. Change the Floating Action Buttons (fab) to regular buttons that have descriptive labels.
  4. Add better margins, spacing and alignments to the different buttons. Align them so that they look consistent ( they should be aligned to the same 'line' as the options input textboxes). 
  5. Create async action to post quizzes to the backend (just need to console out once received).

**September 1** (with Robbie TBD): Add database (SQLite) and create data models for quiz and question.
  1. Save a quiz to DB.
  2. Fetch a list of quizes.
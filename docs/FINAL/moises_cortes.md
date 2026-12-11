Moises Cortes Team 5
My part was organizing the question list and randomizing the answer selection order.
https://github.com/Sunnuke/CS250-PR1/issues/97

pull request https://github.com/Sunnuke/CS250-PR1/pull/114

During this sprint I tested my randomization feature and the quiz history final feature within different browsers to check
compatibility between our new feature and user experience along with checking my own randomization to see
if it fits along side our final feature. 
MC-01- Test
Check for completion of random quiz generated

PR5 acceptance requirements 1. A user can open a completed quiz from quiz history.

Before: Quiz history did not display or capture data.
After: Completed attempts are now in Quiz history and your own attempts are captured.

MC-02 Complete multiple quiz attempts and check for data saved
PR5 acceptance requirements 3. After completing two or more quizzes opening each attempt
shows only your own answered from your attempt.
Before: Answers were not saved and display did not show any results beyond score and not correctly.
After: Answers and there given answer are saved and the user can now check their answers.

Before:
<img width="1920" height="1080" alt="Screenshot (71)" src="https://github.com/user-attachments/assets/4bf12871-e491-4905-af1a-171b188c2b1f" />

After:
<img width="1920" height="1080" alt="Screenshot (109)" src="https://github.com/user-attachments/assets/83e820de-0b3d-423b-99dc-f4e4d5db2cae" />

Full Test suite: All tests were run from main.
Existing tests: 4 passed , 0 failed
My final checks: 3 passed , 0 failed
No failures could be found.

My Risk: 
R3 Current randomization may create conflict with saved data not being the same
as saved answers. No trigger was found however much more testing needs to be done and each test question did match 
the correct answer or the correct answer provided by the user. Risk stays open due to limited testing.
R4: Data saving situations and errors that may occur. Trigger user refreshes the page which causes the quiz
to start over. Status: open.

Ai disclosure: Ai was used to format but was not used for writing.

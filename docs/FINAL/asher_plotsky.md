[Issue](https://github.com/Sunnuke/CS250-PR1/issues/125)

During this sprint I converted the embedded Youtube videos that the previous team used into files stored in the project itself. I downloaded the videos and stored them here, and then I converted how they were displayed from an iframe into a video.

[Pull Request](https://github.com/Sunnuke/CS250-PR1/pull/126)

**Test Critereon:** Video Title does not display when opening question of quiz \
Before fix: Fail ![before](./screenshots/asher_plotsky_test_before.png) \
After fix: Pass ![after](./screenshots/asher_plotsky_test_after.png) \
Full Suite: Pass ![full suite](./screenshots/asher_plotsky_full_suite.png)

**Risk:** [AP-R1] The trigger for the risk did not fire, we did not have anyone to test the quizzes to see their behaviour.  \
To fix the risk, I made it so that the embedded videos in the website came directly from the program rather than youtube so as not to display their titles. \
The risk has been prevented.

I Did not use AI to help me build, test, or debug.
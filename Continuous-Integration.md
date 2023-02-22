Once you pulled the base code into your repository, this also automatically sets up continuous integration using "GitHub Actions".

## 🛠 Continuous integration with GitHub Actions

A continuous integration servers will pull your code and attempt to build it every time you push to your repository. This will help ensure that your code always builds on Linux, even if you work on another platform (e.g. Windows).

To check the latest build status, visit the "Actions" tab in your repository. 
<img src="https://user-images.githubusercontent.com/5487532/108334898-ad548380-71d2-11eb-9820-864505a19770.png" width="75%">

The server will also run a number of tests after each build. You can inspect their result by clicking on a build and inspecting the "Test" dropdown. Initially we run 0 tests, but tests will be added for later homeworks:
<img src="https://user-images.githubusercontent.com/5487532/108335093-e7258a00-71d2-11eb-9af3-cdd7b5e3df02.png" width="75%">

## Build badge

GitHub provides a "badge" which allows you to quickly see the build status of your project from its GitHub page. 
To display the badge, you need to insert the following URL into the repositories readme file:
`![Build status](https://github.com/cs440-epfl/<YOUR REPOSITORY NAME>/workflows/Build/badge.svg)`

<img src="https://user-images.githubusercontent.com/5443860/36486901-f3a88612-171f-11e8-8352-16b30c382a5c.png" width="75%">
<img src="https://user-images.githubusercontent.com/5487532/108337073-045b5800-71d5-11eb-9122-c1191239843c.png" width="75%">

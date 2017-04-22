### Task

Use static code analysis to detect bugs and fix them. 

### Summary of changes

We use SonarQube for static code analysis, since it is quite easy to setup for Gradle projects. We've only had to modify the `build.gradle` and the `gradle.properties` files a little to use the plugin. 

### Contributors

- [bcserna](https://github.com/bcserna)

### Reviewers

- [layven](https://github.com/layven)

### Conclusion

The static analysis proved to be very useful. On the first run, SonarQube revealed 150+ code smells along with a few potential bugs and made them very easy to fix, telling us exactly where the problems are, why they are important, and how to fix them. Most of the fixes took only a few minutes this way. 

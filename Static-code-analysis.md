### Task

Use static code analysis to detect bugs and fix them. 

### Summary of changes

We use Sonarqube for static code analysis, since it is quite easy to setup on gradle projects. We've only had to modify the build.gradle and the gradle.properties files a little to use the plugin. 

### Contributors

- [bcserna](https://github.com/bcserna)

### Reviewers

- [layven](https://github.com/layven)

### Conclusion

The static analysis proved to be very useful. On the first run, sonarqube revealed 150+ code smells along with a few potential bugs and made them very easy to fix, telling exactly where the problems are, how to fix them and why is that important. Most of the fixes took only a few minutes this way. 

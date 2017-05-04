### Task
Create unit tests for the project.

### Summary of changes
Added Mockito to the dependencies in the _build.gradle_ files

Created unit tests for the following classes:
- AnalysisPresenter
- CategoriesPresenter
- CategoryDetailsPresenter
- EnterExpensePresenter
- ExpenseDetailsPresenter
- ExpensesListPresenter
- LoginViewPresenter
- Report

Fixed some bugs revealed by the tests:
- Missing nullcheck in method _getTotalAmount_ in class _Report_
- Missing nullcheck in method _groupByCategory_ in class _Report_

### Contributors
- [essiga2](https://github.com/essiga2)
- [bcserna](https://github.com/bcserna)

### Reviewers
- [zsmb13](https://github.com/zsmb13)

### Conclusion
- Mockito made the implementation of the tests significantly easier. Creating mocks with it couldn't be much simpler and its _captor_ feature made it possible to test arguments passed by the tested class.
- We created some very basic UI tests, however, despite our attempts, we were unable to test anything past the login page (the problem may be related to the fact that we have to wait for authentication after signing in).
- The tests revealed bugs, which we consider a great success.
# Documentation 
- Follow the PEP 8 standard when documenting your code 
- Look for a python linting plugin/lib for your IDE/system 
- Leave commit messages with helpful messages. Try to do a single subject line, followed by more descripiton
- Push to the right branch. Master is already locked so you need to do a pull request before merging into master
	- Try to stick to the Git Workflow [Details here](https://www.atlassian.com/git/tutorials/comparing-workflows)

### Testing 
- Try to write good unit test cases, and cover at least the happy path
- We have [Coverage.py](https://coverage.readthedocs.io/en/coverage-4.5.1/) for line coverage (shoot for 80% or so). 
- Use the standard python Unittest 
- Write your unit tests in the correct ```test.py``` file under the correct app

# Development

For the development of ICoVeR we follow the following development model: http://nvie.com/posts/a-successful-git-branching-model/. Summarizing this means:

* We consider origin/master to be the main branch where the source code of HEAD always reflects a production-ready state.
* We consider origin/develop to be the main branch where the source code of HEAD always reflects a state with the latest delivered development changes for the next release. 

Thus if you want to contribute, make sure to make your pull requests against origin/develop. If you fix a bug in the current stable release, you can create a hot-fix branch with your fix-commit(s) for the addressed bug. This must refer to an open issue on github.

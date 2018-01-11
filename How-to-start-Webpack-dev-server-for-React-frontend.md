The webpack-dev-server is used for development and testing of the application before integration with Django. It can also be used to check the current development status of the application.

### Prerequisites
The following software must be installed to get the webpack-dev-server running.

* [Node.js](http://nodejs.org/)
* npm (comes installed with Node.js)
* [git](https://git-scm.com/)

### How to get the dev-server running
After installing the prerequisite software, [clone](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-clone) the following git repo.

[jobi repo](https://github.com/asamolion/jobi)

```
$ git clone https://github.com/asamolion/jobi
```
Navigate to the jobi folder and checkout branch to `react-frontend`. This branch contains all the code for React.
```
$ cd jobi
$ git checkout react-frontend
$ cd frontend
```
Run npm install 
```
$ npm install
```
Then run the dev-server command
```
$ npm run start
```

This commands should start the local webpack-dev-server on your system. Visit `localhost:3000` to check the application.
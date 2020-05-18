Welcome to the scratch-api wiki! Click on the section you'd like to learn about.

Most functions require an argument called `callback`. Here you need to pass in a function that takes a paramater `err` and another if stated. This function will be called when the action is complete. For example, to print the amount of messages a user has in the console you'll have to pass a function that prints the data, like this:
```javascript
Scratch.getMessages('qucchia', function(err, messages) {
  console.log(messages.count);
});
```

## [Scratch](https://github.com/qucchia/scratch-api/wiki/Scratch)
Retrieve public data from the website, projects and users.
## [Scratch.UserSession](https://github.com/qucchia/scratch-api/wiki/Scratch.UserSession)
Sign in to your account and retrieve private data or perform actions.
## [Scratch.CloudSession](https://github.com/qucchia/scratch-api/wiki/Scratch.CloudSession)
View values of cloud variables and edit them if signed in to the right account.
## UserSession

<a name="UserSession.create"></a>
#### static create(username, password, callback)

Creates a new Scratch session by signing in with the given username and password.

* `username` - The Scratch account username (not case sensitive).
* `password` - The Scratch account password.
* `callback(err, user)`

<a name="UserSession.prompt"></a>
#### static prompt(callback)

Creates a new Scratch session by prompting for the username and password via the command line.

* `callback(err, user)`

<a name="UserSession.load"></a>
#### static load(callback)

Attempts to create a user from a saved .scratchSession file. If one is not found, [`prompt`](#UserSession.prompt) is used instead and a .scratchSession file is created.

* `callback(err, user)`

<a name="UserSession.verify"></a>
### verify(callback)

Verifies that the user session is fresh and is ready to be used.

* `callback(err, valid)`

<a name="UserSession.getProject"></a>
#### getProject(projectId, callback) - alias <a href="#getProject">getProject</a>

<a name="UserSession.setProject"></a>
#### setProject(projectId, payload, callback)

Uploads the given payload object or string to the project with the given ID. The user must own the given project or the request will fail.

* `projectId` - The project's ID.
* `payload` - A JSON object or string. If it is an object, it will be stringified before sent.
* `callback(err)`

<a name="UserSession.getProjects"></a>
#### getProjects(callback) - alias <a href="#getProjects">getProjects</a>

<a name="UserSession.getAllProjects"></a>
#### getAllProjects(callback)

Gets a list of all projects (shared and unshared) belonging to the user.

Note: This does not share the same format as `getProjects` as it uses the internal API.

* `callback(err, projects)`

<a name="UserSession.getBackpack"></a>
#### getBackpack(callback)

Retrieves the signed in user's backpack as a JSON object.

* `callback(err, payload)`

<a name="UserSession.setBackpack"></a>
### setBackpack(payload, callback)

Uploads the given payload to the user's backpack.

* `payload` - A JSON object or a string to be uploaded.
* `callback(err)`

<a name="UserSession.addComment"></a>
#### addComment(options, callback)

Comments on a project, profile, or studio.

* `options` - A JSON object containing options.
  * `project`, `user`, or `studio`: The function checks (in that order) for these values. The user must be a username to post to, and all others must be ids.
  * `parent`: The comment id to reply to. Optional.
  * `replyto`: The user id to address (@username ...). Optional.
  * `content`: The text of the comment to post.
* `callback(err)`

<a name="UserSession.cloudSession"></a>
#### cloudSession(projectId, callback)

Connects to a cloud variable session for the given project.

* `projectId` - The project's ID.
* `callback(err, cloudSession)`
## Scratch
<a name="getNews"></a>
#### Scratch.getNews(callback)

Retrieves a JSON object of the latest Scratch news (that is, the contents of [announcements](https://scratch.mit.edu/discuss/5/)).

* `callback(err, project)`

<a name="getStatus"></a>
#### Scratch.getStatus(callback)
Retrieves a JSON object of the status of the website.

* `callback(err, project)`

### Projects

<a name="getProject"></a>
#### Scratch.getProject(projectId, callback)

Retrieves a JSON object of the given Scratch project, containing data on blocks, variables, lists, editor comments...

* `projectId` - The project's ID.
* `callback(err, project)`

<a name="getProjectAPI"></a>
#### Scratch.getProjectAPI(projectId, callback)

Retrieves a JSON object of the given Scratch project, including the title, owner, instructions, notes and credits, thumbnail, loves, favorites, remixes, views...

* `projectId` - The project's ID.
* `callback(err, project)`

### Users

<a name="getUser"></a>
#### Scratch.getUser(username)

Retrieves a JSON object of the given user, including user ID, profile picture, join date and time, about me, what I'm working on, and if they belong to the Scratch Team.

* `username` - The scratcher's username.
* `callback(err, user)`

<a name="getMessages"></a>
#### Scratch.getMessages(username, callback)

Retrieves a JSON object of the amount of messages a user has (saved in the count property).

* `username` - Username
* `callback(err, messages)`

<a name="getActivity"></a>
#### Scratch.getActivity(username, callback)

Retrieves a list of the latest activity of a given user.

* `username` - Username
* `callback(err, projects)`

<a name="getFavorites"></a>
#### Scratch.getFavorites(username, callback)

Retrieves a list of all favorite projects of a given user.

* `username` - Username
* `callback(err, favorites)`

<a name="getFollowers"></a>
#### Scratch.getFollowers(username, callback)

Retrieves a list of the last 20 followers of a given user.

* `username` - Username
* `callback(err, followers)`

<a name="getFollowing"></a>
### Scratch.getFollowing(username, callback)

Retrieves a list of the latest 20 people a given user is following.

* `username` - Username
* `callback(err, users)`
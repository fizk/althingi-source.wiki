### Resources.
RESTfull services are built up on this consent of resources and allocators to access and identify these resources. Universally unique resource identifiers, or URI, can be what ever, but we tend to uses the _broadest-to-narrowest_ path-like string, separated by forward slashed. Maybe it reminds us of the good old times then web pages were static html files in directories and we would navigate the directory structure with the address bar in our browser. Maybe we use this structure 'cause it's easy to read.

    /bands
    /bands/pink-floyd
    /bands/pink-floyd/albums
    /bands/pink-floyd/albums/darkside-of-the-moon
    /bands/pink-floyd/albums/darkside-of-the-moon/songs/
    /bands/pink-floyd/albums/darkside-of-the-moon/songs/speak-to-me

This is so easy to understand, we go from all *bands* in the world to a single *song* on a single *album*.

#### Item or collection of items.
A resource can be one of two things. It can be a single resource or it can be a collection of resources. `/bands` would allocate all bands in the system, while `/bands/pink-floyd` would allocate a single band resource. OK, maybe that's not true, we have the third option which is _no content at all_. Think what you would return when you delete something. Are you gonna return the resource that you just deleted and is no longer available... maybe, maybe not. And oh yeah, what about error messages. Well we could think of them as collections of errors returned as a resource, or not. But for the most parts, a resource can be a collection or a single collection, with some edge cases.

OK, so now we can identify our resources but we want to do some operations on it. We might want to read it, store a new one, remove or augment it. (See how I didn't use the CRUD metaphor, that's for a good reason). For this we have *verbs*.

### Verbs.
We can attach actions to our resource: GET, POST, PUT and DELETE. Now, these look a lot like the classic **CRUD** actions but there is NOT a one-to-one correspondence between these as I will demonstrate here.

#### Idempotent.
Before we dive into the verbs there is one thing we have to understand. An action can be *idempotent* or not. What this means is that an idempotent verb will always produce the same result how many times it is called. They are then in effect a save (to use without consequences) action.

**GET** is an idempotent verb. It doesn't matter how often we refresh our browser, we will always get the same results and nothing will change on our server. Sure we could have an internal counter or Google analytics that will update every time we call the resource but that is more of a meta-data kinda thing.

**DELETE** is also a idempotent verb, once we have removed something from our server, it is gone. We could hit the delete button over and over again and nothing else will be deleted.

**POST** is an interesting one, it is NOT idempotent so by definition we are required to create a new resource every time you post something to the server. This would mean that if we hit a submit button on a form 10 times, we would have created 10 new resources that are all the same.

Usually when we POST something to the server, we want the server to attach an identifier to that resource and give us back the location in the form of a `Location` HTTP header.

    request:
    POST /band/pink-floyd/comment HTTP/1.1

    comment=Pretty good band

    response:
    HTTP/1.1 201 Created
    Location: /band/pink-floyd/comment/123

Here we post a comment on the band and get a 201 (resource created) and a Location header back. The client now knows that this was a success 'cause the response was in the 2xx family of response codes, and the Location header tells the client where the new resource is located. If we hit submit again we would probable get `Location: /band/pink-floyd/comment/124` back, and then `Location: /band/pink-floyd/comment/125` and so on.

**PUT** is even a more interesting one. It is impotent, stating that it wouldn't matter how often we would hit the submit button, we only create one comment. To be able to post a single comment and have a URI for it, the client would have to be responsible for prividing the server with a full URI for that resource:

    request:
    POST /band/pink-floyd/comment/123 HTTP/1.1

    comment=Pretty good band

    response:
    HTTP/1.1 200 OK

Here we are saying to the server that we have a comment that we want to store at this location. 

If there is a resource at this location we could do two things: We could override the old one, that would be an update operation and that is why PUT has sometimes be mapped to the U in CRUD. We could also say that this URI is occupied and can not be overritten. In that case we would probable return a 409 (conflict) response code and ask the client to maybe provide a new location for this resource.

The PUT verb states that every time we call it, we have to give the FULL resource to store, not just few of it's properties. This is important because the server will completely remove the old resource and PUT another in it's place.

**PATCH** is a new verb. It is imnipotant like most of them. What it allows you to do is to PATCH a resource, replacing parts of it with new values. This is great news if you want to maybe change just a single property of the _Pink Floyd_ resource, for example it's description.

It is therefor quite importand to understand that PUT is not always *update* it can also be *create*. A good example is this:

Every fall, Althingi meets up and starts a new Loggjafarthing. Each Loggjafarthing is labeled with an incremental number. It started with the fist one, labeled *1* and we are currently in *145*. A resource to each would then be `/loggjafarthing/xxx`. The incremental number is a good way to identify each one in our SQL database. But we don't want our SQL database to be responsible for creating that number (int primary auto-increment). We might be testing something and we would create assembly number 146. Now it is fall and Althingi comes together and would expect it's number to be 146. We would have to say Althingi that we are sorry but we have already used that number while we were testing something out during the summer break and they have to make do with the number *147*, That would never fly...

No, what we would do is to PUT a resource at this location `/loggjafarthing/146`. Now we are creating something, but the client is responsible for picking out the full URI. So we don't POST, we PUT the resource in it's right place.

Now the person who is sitting in front of his/her browser and is creating this resource could have drunken one to many coffee that day and would hit the submit button a few times while waiting for the browser to respond. Doesn't matter, only one resource is created, PUT (unlike POST) is an impotant verb.

**OPTIONS** is a verb that is used to ask the server what we can to with a given resource. 

    request:
    OPTIONS /loggjafarthing HTTP/1.1

    response:
    Allow: GET, OPTIONS

This states that for this resource `/loggjafarthing` we can read it and get options on it. But if we ask for options on a single loggjafarthing we get more options.

    request:
    OPTIONS /loggjafarthing HTTP/1.1

    Response:
    Allow: GET, PUT, PATCH, DELETE

**HEAD** is used like GET but it will only return the http headers and not the content. This is mostly used for caching.

Now we have made a request to the server and we want something back. Now we are entering the realm of HTTP headers and response codes.

###Result.
This is a broad topic and best left up to the developer to Google.

###More on resources.
While we have a resource to a collection, we might somethimes want to augment the result coming back. Say we want all bands that were active between 1970 and 1980. It wouldn't make sense to a have a URI like this `/bands/from/1970/to/1980`. If we think of a folder structure that would hold all band resources we wouldn't have a folder inside *band* called *from* which had a folder called *1970* and so on. What we are doing is we are filtering the content in the *bands* directory. For this we have query parameters. `/bands?from=1970&to=1980` would make more sense...right?









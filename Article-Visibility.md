Articles can be public or private. Public articles are visible by anyone, connected or not.
Private articles, so far, are visible only by the members designated as *readers*, *writers* and *owners* of this article (A *writer* is a *reader*, and an *owner* is a *writer* and *reader*). 

Private articles can be written (i.e. updated in CRUD language) by any *writer* (or *owner*).

Private articles can be deleted by any *owner*.

The user creating an article is automatically an *owner*. I guess in the future these rights will be forwardable to other users.

The rights a user has on private articles are handled by the class `Jetlag\Eloquent\Author`
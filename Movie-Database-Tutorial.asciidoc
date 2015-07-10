In this tutorial, we'll create a Codename One client-server application for a movie database.  The application will allow the user to search for movies by title, view and edit movie details, and add new movies.  We will use the CN1RPC library for all communication between the server and the client.

== Prerequisites

Before beginning this tutorial, you should have completed the link:SimpleAdder-Tutorial[SimpleAdder Tutorial] which covers the basics of client-server applications with CN1RPC.  This tutorial will skip over much of the initial project setup details.

== New Concepts

This tutorial will introduce the use of the `@Externalizable` annotation to create POJOs that can be used as parameters and return values for web services.

== Step 1:  Create Projects

Just as we did in the link:SimpleAdder-Tutorial[SimpleAdder Tutorial] we will create two projects: A Codename One project for the client, and a Java Web Application project for the client.  Our structure will be as follows:

----
path/to/movie-database/
    movie-database-client/
        ... the codename one project
    movie-database-server/
        ... the java web project
----

== Step 2: Create Model

We begin by creating "Model" classes for the data that we wish to encapsulate in this application.  Our model will consist of one entity: "Movie".  So we'll create a new POJO class "Movie" as follows (`com.codename1.demos.moviedb.Movie`):

[source,java]
----
package com.codename1.demos.moviedb;

import com.codename1.ws.annotations.Externalizable

@Externalizable
public class Movie {
    String name;
    Date releaseDate;
    String synopsis;
    
    //... add getters and setters here
}
----

Some things to notice about this class:

1. The `@Externalizable` annotation causes serialization code to be generated for this class (or rather a generated subclass of it) so that objects of this type can be used as parameters and return values for methods in a web service.
2. All of the properties have package-level permissions (i.e. not `private`).  This is necessary for the serialization to work.  Private variables won't be included in serialization.

Step 3: Understanding Externalizable Parameters

We saw in the SimpleAdder tutorial that web services can take primitive types like integers and Strings as parameters.  However in this application we are likely to want to pass richer data types between the client and the server.  Take, for example, a "findMovies" method that could be implemented in our server.  Our first instinct might be to implement the API like this:

[source,java]
----
public static Movie[] findMovie(String pattern);
----

But this, unfortunately won't work because web service methods can't return arrays of Externalizable objects.  Only a single Externalizable object.  (Though you can return primitive and string arrays).  However, properties inside Externalizable objects are far more flexible.  You can include Dates, Lists, Maps, Arrays of externalizables, and several other variations.  Because of this, I generally create `Request` and `Response` classes to encapsulate the parameters and return values to web services.  This makes it easier to add information to the requests or response.

E.g.  Suppose we wanted to change the `findMovie()` method to take other search criteria other than just a keyword search.  If you pass a `FindMovieRequest` object instead of a `String`, then it is easy to add criteria without changing the public API at all.

For the next step (designing the WebService API) we will assume Response and Request classes for all inputs and outputs... We'll flesh out the contents of those classes in the next step.

Step 4: Creating the Web Service

Our web service class will look like:

[source,java]
----
com.codename1.demos.moviedb;

@WebService(exports={"../../../movie-database-client"})
public class MovieService {

    public static FindMoviesResponse findMovies(FindMoviesRequest request) {
        return null;
    }

    public static UpdateMovieResponse updateMovie(UpdateMovieRequest request) {
        return null;
    }

    public static InsertMovieResponse insertMovie(InsertMovieRequest request) {
        return null;
    }
}
----




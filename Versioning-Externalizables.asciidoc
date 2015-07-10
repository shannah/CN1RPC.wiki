One problem that occurs in Client-Server application is when the server has different versions of classes than the client.  Suppose your project has a class as follows:

[source,java]
----
@Externalizable
class Person {
    String name;
    int weight;
}
----

Now you deploy your application so that the client and server pass objects of `Person` back and forth.  Now you decide to add some fields to the `Person` class to keep track of their date of birth:

----
@Externalizable
class Person {
    String name;
    int weight;
    Date dob;
}
----

The server is updated and deployed - but what about all of your existing client apps that are still using the old version of `Person`.  The bad news is that the app will break because the client will be sending a different serialization format than the server is expecting to receive. 

=== The Solution: Versioning

The `@Externalizable` annotation supports the `version` attribute.  If it is omitted, then the default version number is `1`.  In addition you can declare `Version` internal classes that define the field structure of your class at a particular version.

So *safe* way to update the `Person` class is as follows:

[source,java]
----
@Externalizable(version=2)
class Person {
    String name;
    int weight;
    Date dob;

    class Version1 {
        String name;
        int weight;
    }
}
----

What this says is:

1. The current version of the class is "2".
2. The `Version1` class specifies what the field structure was like for version "1" of the class so that it knows how deal with data that originated from that version.


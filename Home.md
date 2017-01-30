# Workshop on microservices

This is the second lab for the worshop microservices.

## Create a simple java application to greet people with a certain name.

**Requirements**

* Java 8
* Maven 3
* git

The example code can be found [here](https://github.com/pdincau/name_day_greeter). It is a simple application written in java that exposes
an api for adding a person to the system. It also has an api to greet people with a given
name. The application is already complete and works with an in memory database but for this exercise we will start from scratch.

```sh
$ git clone https://github.com/pdincau/name_day_greeter.git
$ cd name_day_greeter/
$ git checkout 01
```

This time our project has already the needed dependency: the framework ```Apollo``` by Spotify. We already setup for you a couple of routes in the initial class and the configuration file used by Apollo.

The initial class ```src/main/java/Application.java``` exposes a route to create people using post method and just reply with status created.

```sh
import com.spotify.apollo.Environment;
import com.spotify.apollo.RequestContext;
import com.spotify.apollo.Response;
import com.spotify.apollo.httpservice.HttpService;
import com.spotify.apollo.httpservice.LoadingException;
import com.spotify.apollo.route.Route;

import static com.spotify.apollo.Status.CREATED;

public class Application {

    public static void main(String... args) throws LoadingException {
        HttpService.boot(Application::init, "name_day_greeter", args);
    }

    static void init(Environment environment) {
        environment.routingEngine()
                .registerAutoRoute(Route.sync("POST", "/people", Application::addPerson))
                .registerAutoRoute(Route.sync("GET", "/", rc -> "Yet another microservice from XPeppers"));
    }

    private static Response addPerson(RequestContext context) {
        return Response.forStatus(CREATED);
    }

}
```

The configuration file ```src/main/resources/name_day_greeter.conf``` looks like:

```sh
http.server.port = 8080
```

You may notice that the name of the configuration file is bound to the name of the application. Also check the pom.xml: what do you see?

## 1 Let's build an exagonal application (branch 01)##

First of all we need to add a person to the system. We don't want to use a CRUD approach here, instead we want to have acode that can be reused in the future.

The first think we can do is to convert the json representing a person that can be notified into our controller so that we than can pass itto our domain.

We decide that the json will be: ```{"name": "any name", "email": "any email"}```

Let's create a class ```Person.java``` in the package ```domain``` that will represent our object:

```sh
package domain;

public class Person {

    public String name;
    public String email;

    public Person() {
    }

    public Person(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public boolean hasName(String name) {
        return this.name.equals(name);
    }
}
```

Now we need to convert in our controller the json to the object Person. For this task we need to add the dependency ```jackson``` to our dependencies in ```pom.xml```.

```sh
<dependencies>
...
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.8.3</version>
    </dependency>
...
</dependencies>
```

Now we have to adapt our controller in order to get an object of type ```Person```:

```sh
  private static Response addPerson(RequestContext context) {
      String payload = context.request().payload().orElse(ByteString.EMPTY).utf8();
      try {
          Person person = new ObjectMapper().readValue(payload, Person.class);
          return Response.forStatus(CREATED);
      } catch (IOException e) {
          return Response.forStatus(INTERNAL_SERVER_ERROR);
      }
  }
```

As we said before we want to design a code that speaks about the domain and not about
the infrastructure we use to build it. For this reason we introduce in the controller
the collaboration with a new class called ```PeopleService```:

```sh
...
private static PeopleService peopleService = new PeopleService();
...
    try {
        Person person = new ObjectMapper().readValue(payload, Person.class);
        peopleService.add(person);
        return Response.forStatus(CREATED);
    }
...
```

And let's implement the service in ```src/java/domain/PeopleService.java```. The service
will have a simple validation that if not fullfilled will throw an exception:

```sh
package domain;

public class PeopleService {

    public void add(Person person) {
        validate(person);
    }

    private void validate(Person person) {
        if (person.name == null || person.email == null) {
            throw new InvalidDataException();
        }
    }
}
```

The exception is part of our domain and will be place in the same package:

```sh
package domain;

public class InvalidDataException extends RuntimeException {

    public InvalidDataException() {
        super("You can't create a person with these values");
    }
}
```

We need to adapt our controller to handle this exception:

```sh
...
      } catch (InvalidDataException e) {
          return Response.forStatus(BAD_REQUEST).withPayload(e.getMessage());
      }
...
```

Now we really implement the class that will store our people and wire it using ```Dependency
Injection``` into our ```PeopleService```. Since this repository class deals with people as
if they were a collection I think we can create an interface named ```People```.

```sh
package domain;

import java.util.List;

public interface People {

    void add(Person person);

    List<Person> withName(String name);

}
```

And its concrete implementation ```InMemoryPeople.java``` that we will inject into ```PeopleService```:

```sh
package infrastructure;

import domain.People;
import domain.Person;

import java.util.ArrayList;
import java.util.List;

import static java.util.stream.Collectors.toList;

public class InMemoryPeople implements People {

    private List<Person> people = new ArrayList<>();

    @Override
    public void add(Person person) {
        people.add(person);
    }

    @Override
    public List<Person> withName(String name) {
        return people.stream()
                .filter(p -> p.hasName(name))
                .collect(toList());
    }

}
```

## 2 Greet people with a given name (branch 02)##

Now we have our people stored in the repository, so the next step is to expose a route and
implement a way to greet/notify people with a given name.

Let's add a new route into our controller.

```sh
...
    .registerAutoRoute(Route.sync("GET", "/greet", Application::notify))
...
    private static Response notify(RequestContext context) {
        String name = context.request().parameter("name").orElse("");
        peopleService.greetPeopleWithName(name);
        return Response.forStatus(NO_CONTENT);
    }
...
```

This means that we have to add to our ```PeopleService``` a new method that delegates the
greeting responsibility to a new object that does only notification.

```sh
    public void greetPeopleWithName(String name) {
        List<Person> recipients = people.withName(name);
        greeter.sendGreetingsTo(recipients);
    }
```

Let's define the api the objects that do notification should follow to be used into our service:

```sh
package domain;

import java.util.List;

public interface Greeter {

    void sendGreetingsTo(List<Person> recipients);

}
```

This can be implemented trivially as:

```sh
package infrastructure;

import domain.Greeter;
import domain.Person;

import java.util.List;

public class ConsoleGreeter implements Greeter {

    @Override
    public void sendGreetingsTo(List<Person> recipients) {
        for (Person recipient : recipients) {
            System.out.println("recipient email: " + recipient.email);
        }

    }
}
```

Let's build and  run it:

```sh
mvn package
java -jar target/name_day_greeter.jar
```

Let's test it with curl:

```sh
curl -v --data '{"name":"paolo", "email":"email@me.com"}' localhost:8080/people
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> POST /people HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.49.1
> Accept: */*
> Content-Length: 40
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 40 out of 40 bytes
< HTTP/1.1 201 Created
< Date: Sun, 29 Jan 2017 12:11:27 GMT
< Content-Length: 0
< Server: Jetty(9.3.4.v20151007)
<
* Connection #0 to host localhost left intact


curl -v "localhost:8080/greet?name=paolo"
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /greet?name=paolo HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.49.1
> Accept: */*
>
< HTTP/1.1 204 No Content
< Date: Sun, 29 Jan 2017 12:13:51 GMT
< Server: Jetty(9.3.4.v20151007)
<
* Connection #0 to host localhost left intact
```


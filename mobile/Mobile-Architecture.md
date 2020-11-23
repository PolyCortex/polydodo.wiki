- [🧊  Bloclibary suggested architecture](#--bloclibary-suggested-architecture)
- [💡 Our architecture proposal](#-our-architecture-proposal)
- [📁 Example of project structure:](#-example-of-project-structure)
- [📚 Further readings](#-further-readings)

The following proposed architecture is intended to maximize code re-usability between different Dart client applications. Since, we are using a no back-end architecture for our current app, it is specially important to increase code re-usability between all of the client applications.

## 🧊  Bloclibary suggested architecture

A good place to start when talking about app's architecture using the BLoCs library is the [bloclibrary advices on architecture](https://bloclibrary.dev/#/architecture):

![bloclibrary_architecture](bloclibrary_architecture.png)

This architecture is great because it decouples the application and the infrastructure layer. However, this architecture has the disadvantage of coupling the business logic with the rest of the application logic by grouping it within the same layer (in the BLoCs layer). Since BLoCs are, in a way, linked to the view, it will sometime be different between clients (some client may decide to implement a form in different ways for example). Wouldn't it be better if we could have all of the business logic in its own layer. It would increase code re-usability since our bloc could change depending on the client but the business logic would be shared between all of them (and thus, change to our code base would only need to be made once). Just think about some cloud functions that would need to use the same business logic as our mobile and web app. We would not want them to use BLoCs... That is why an independent business logic layer is so important in our case. Also, it will enable us to switch from a client only architecture to a Dart back-end more easily, if we need and want to.

## 💡 Our architecture proposal

This architecture is a mix of different things we found and discussed. It is mainly inspired by some of the DDD patterns and the dependency inversion principle.

![app_architecture](app_architecture.png)

The thing that is better with this one is that the application layer is completely independent from the infrastructure layer since each of them only depend on the domain layer and thus it is possible to change the "implementation details" of the infrastructure layer without affecting other layers of our app. To do so, we typically create interfaces in the domain layer that are implemented by the infrastructure layer and used in the application layer as it is prescribed by the dependency inversion principle.

Like we said having an independent domain layer also makes the business logic more "shareable" between different application layers.

👓 **View**:

- Pure dumb Flutter code without logic (we will try to perform data validation (like form validation) in the domain layer if this validation is linked to business logic rules). The view is specific to the framework and the platform (or can be shared between platform in case of Flutter).

🧠 **Application**:

- BLoCs can be specific to the app or can be shared and reused between Dart based app. In the case of cloud functions, the function correspond to this layer (since we want our function to only be using the domain layer).

💼 **Domain**:
See [EvansClassification](https://martinfowler.com/bliki/EvansClassification.html)...

- Entities:
  - Implements business logic in an object oriented way by creating abstract objects (that belongs to the domain expertise). Every single Entity has its own identity and thus use reference equality.
- ValueObjects:
  - These are things like a phone number, money and email. They implement value equality since two of these objects can be interpreted as the same.
- RepositoryInterfaces:
  - These interfaces implements the requirements for the repositories to meet. They make unit testing more easy to implement as it is easy to mock data providers using these interfaces.

🏗️ **Infrastructure**:

- Repositories:
  - Their responsibility is to implement the interface provided by the domain and to create domain entities from the information returned by the data providers using DTOs. These implementations are simply "injected" in the application layer so they can be used there.
- Data transfer objects:
  - Their role is to serialize/deserialize information (e.g.: serialize a Firebase DocumentSnapshot to DTO with a myDto.fromFirestore(DocumentSnapshot snapshot) and deserialize it to a domain entity object with something like myDto.toDomain()).
- Data providers:
  - Their role is to perform the CRUD operations and perform the link to the data sources (like firestore, SQL data bases, web API, mobile's native functionality, etc.)
  - Often not even from our code base (like the cloud_firestore library or libraries that offer an interface to a phone's native features for example).

🌐 **External services**:

- These are things that do not come from our code base. E.g.: phone native features like camera, file system, geolocation, etc. Web API and databases are also obvious external services.

Such a rigorous layered architecture may seems like a bit exaggerated but remember this enables us to share our code between multiple platforms and framework and that it enables us to not use any kind of back-end for our app.

## 📁 Example of project structure:

(This is just an example, to get the idea...) Let's say we need a folder structure to support Flutter mobile and web with some specific features for the mobile version and some other for the web one.

```
my_app/lib/src/
├── mobile/
│   ├── presentation/
│   │   ├── my_feature_1_form/
│   │   │   └── my_feature_1_form.dart
│   │   └── .../
│   ├── application/
│   │   ├── my_feature_1/
│   │   │   ├── my_feature_1_form_event.dart
│   │   │   ├── my_feature_1_form_state.dart
│   │   │   └── my_feature_1_form_bloc.dart
│   │   └── .../
│   └── infrastructure/    <-- For what is really specific to mobile devices (e.g.: geolocation)
│       ├── my_ressource/
│       │   ├── my_ressource_dto.dart
│       │   └── my_ressource_repository.dart
│       └── .../
├── web/
│   ├── views/
│   └── application/
└── common/
    ├── presentation/
    ├── domain/
    │   └── my_domain_1/
    │       ├── i_my_ressource_repostory.dart   <-- It's an interface to my_ressoure_repository.dart
    │       ├── some_entity.dart
    │       └── some_value_object.dart
    ├── infrastructure/
    └── application/
```

## 📚 Further readings

These were the main sources of inspiration for this architecture:

- the [bloclibrary official documentation](https://bloclibrary.dev/#/architecture)
- our arch is mainly inspired from this [resocoder blog post and video series](https://resocoder.com/2020/03/09/flutter-firebase-ddd-course-1-domain-driven-design-principles/) on domain-driven-design with Flutter, bloclibrary and Firebase
- the [MS docs on DDD and microservices](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/) (it helps me understand some of the concepts behind DDD with concrete examples).
- [The following blog posts](https://martinfowler.com/tags/domain%20driven%20design.html) eloquently explains some of the main principles behind Domain-Driven Design.

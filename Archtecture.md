In this project I ll try to use the clean archtecture. Below are the archtecture that I'm trying to implement

![Arch](https://user-images.githubusercontent.com/54044801/182973501-3376784c-65ff-4a26-8dfb-9f50fc6ed146.png)

A brief resume about each layer:

## Domain Layer

The domain layer is where the definition of the data format and possible manipulations on this data (entities) and the description of the use cases, which will define the format of the use case to be implemented in the data layer.

### Entities

This is where the business rule data model is defined. It can be defined with the type or as a class. If you have a method to be placed inside the entity (such as a validation) use class, otherwise you can use type, which makes it easier to compare jsons for example.

### UseCases

Here, an interface is used that will contain the signature of the method responsible for the use case, in which it will define the type of the parameters and the return

## Data Layer

It is the implementation layer of the use cases. This is where the application's business rules will go.

### Services

For each use case, a service is created. Implements the interface defined in useCases and receives the repository in its constructor, which will bring the data in the expected format

### Contracts

It is a place where the dependencies of the business rules class are. As for example the repositories, which is who takes the data in the correct form for the services.

### Models

it is an abstraction for our entities. Since the repository will be used by the infrastructure layer, it is not a good practice to have direct import of entities into a repository. therefore, an abstraction of the entities is created to be used instead. Often the abstraction ends up having the same format as the entities, so it is enough to make a direct insertion. But sometimes, the data may need to be changed on this layer, so it's easier to have that change inside the model, instead of changing the entities.

## Infra layer

In the infrastructure layer is where we create, for example, the concrete implementation of the repository created inside contracts. This is where we have the data input and output. It is possible to create a separation between what will be used externally, such as, for example, a mongodb folder, another mysql...

### Repositories

This is where the concrete implementation of the repositories defined within contracts in the data layer will be made.

## Presentation Layer

In the presentation layer is where we will have the data input and output. You can use the structure you want. Like for example MVC.

### Controllers

Each control accesses a use case

### Contracts

Defines the default format of Controllers and other definitions such as the format of data passed by controllers

### Viewl-Model

This is where we define the model or data format for the views. For example the JSON format used in the view.

## Main layer

It is the layer where the objects will be composed. Several design patterns come in, such as factorys, builders, adapters. It's where you couple with everyone else to decouple the rest.
The design pattern used in this layer will be the composite root.
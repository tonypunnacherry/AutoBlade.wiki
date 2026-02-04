# Welcome to the AutoBlade wiki!
AutoBlade is a compile-time Java framework that provides developers with an enhanced dependency injection experience. It extends the Dagger 2 Dependency Injection framework from Google.

**Note:** This project is not endorsed or involved with Dagger or Google in any way.

## Why AutoBlade?

### Less code, more logic

AutoBlade aims to automate redundant logic that is common in most applications. It also reduces most of the boilerplate that comes with existing DI frameworks, by fully handling binding, module creation, and componentization for you.

### Simple yet adaptable

While AutoBlade automates many things for you, you are always free to write your own modules and code that overrides AutoBlades automatic actions. AutoBlade will seamlessly integrate with your customizations non-invasively. This also allows for gradual migration if your project is already written in Dagger. AutoBlade offers many options with every annotation to maximize customizability to your development needs.

### Performant

AutoBlade continues Dagger's compile time strategy. There is no reflection when using AutoBlade. AutoBlade only generates code that you would have to write otherwise. AutoBlade's repositories and registries are performant and use state of the art algorithms to ensure maximum performance while avoiding concurrency issues.
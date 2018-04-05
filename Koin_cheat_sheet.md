# Koin Cheat Sheet 

## What is Koin?

Koin is a pragmatic and concise Kotlin dependency injection framework.

Koin is: 

- DSL First: describe your app with a Kotlin DSL (compiled directly from with your code, refactor friendly) 
- Concise: easy API to learn (few DSL keywords and few key API) 
- Pragmatic: match developers need in a simple way

## Gradle

Just setup your app with the needed Gradle dependencies:

```gradle
// Add Jcenter to your repositories if needed
repositories {
	jcenter()    
}

// Core features
compile "org.koin:koin-core:$koin_version"

// Android features
compile "org.koin:koin-android:$koin_version"

// Android Architecture Components ViewModel features
compile "org.koin:koin-android-architecture:$koin_version"

// For JUnit testing
testCompile "org.koin:koin-test:$koin_version"
```

Actual Koin version: `0.9.1`

## Koin DSL

The first thing to do with Koin is declare the components you want assemble and inject with the Koin DSL. An application which uses Koin describes its components trough Koin modules. A Koin module gather your definitions.

### Keywords

A quick recap of the Koin DSL keywords:

* `applicationContext` - create a Koin Module
* `bean` - provide a bean definition
* `factory` - provide a *factory* bean definition
* `get` - resolve a component dependency
* `bind` - additional Kotlin type binding for given bean definition

### Declare a module

To declare a module, just use the `applicationContext` function:

```kotlin
val myModule = applicationContext {
	// components here
} 
```

This function describe a place, where you will declare your components definitions.

### Declare a singleton

A singleton definition, describes a component with a unique instance in Koin.

Given a Kotlin class `class MyComponent()`, let's declare a singleton instance with the `bean` function:

```kotlin
val myModule = applicationContext {
	// A singleton definition for MyComponent
	bean { MyComponent() }
} 
```

### Declare a factory

A factory definition, describes a component which gives you a new instance each time your ask for it.

Given a Kotlin class `class MyPresenter()`, let's declare a factory instance with the `factory` function:

```kotlin
val myModule = applicationContext {
	// A factory definition for MyComponent
	factory { MyPresenter() }
} 
```

Each time you will ask for `MyPresenter` component, you will receive a new instance.
 
### Resolve dependencies with constructor injection

Definitions are described within `bean` and `factory` functions. And then, Koin definitions mostly use class constructor. To link dependencies between definitions, we also use class constructor for constructor dependency injection.

Given two classes, where `ComponentB` needs an instance of `ComponentA`:

```kotlin
class ComponentA()
class ComponentB(val componentA : ComponentA)
```

We use the `get()` function in `ComponentB`'s constructor to resolve needed dependency:

```kotlin
val myModule = applicationContext {
	// Declare a singleton for ComponentA
	bean { ComponentA() }
	// Declare a singleton for ComponentB, with retrieved ComponentA instance
	bean { ComponentB(get()) } // No need to write get<ComponentA>(), Kotlin is smart enough
} 
```

The `get()` function will resolve the needed instance when needed.

### Multiple type binding



### Lazy by nature

All definitions are written within lambdas functions. This implies that all is lazy, 

## Koin Container & runtime



## Koin for Android

### Start

### Retrieve Koin instances with Inject/Get

## Koin for Anddroid Architecture Components

### declare a ViewModel

### share a ViewModel

## Testing with Koin

### JUnit tests with Koin

### Android tests with Koin


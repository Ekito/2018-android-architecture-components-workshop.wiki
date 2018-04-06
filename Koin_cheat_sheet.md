# Koin Cheat Sheet 

## What is Koin?

Koin is a pragmatic and concise Kotlin dependency injection framework.

Koin is: 

- DSL First: describe your app with a Kotlin DSL (compiled directly from with your code, refactor friendly) 
- Concise: easy API to learn (few DSL keywords and few key API) 
- Pragmatic: match developers need in a simple way

## Gradle

Just setup your app with the needed Gradle dependencies (need `jcenter` repository):

```gradle
// for Android features
compile "org.koin:koin-android:$koin_version"
// for Android features and Architecture Components features
compile "org.koin:koin-android-architecture:$koin_version"
// For JUnit testing
testCompile "org.koin:koin-test:$koin_version"
// For Android Testing
androidTestCompile "org.koin:koin-test:$koin_version"
```

Actual Koin version: `0.9.1`. Check also the [Koin website](https://insert-koin.io) for the latest version.

## Koin DSL

The first thing to do with Koin is declare the components you want assemble and inject with the Koin DSL. An application which uses Koin describes its components via Koin modules. A Koin module gather your definitions.

### Keywords

A quick recap of the Koin DSL main keywords:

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

This function describe a Koin module, the place where you will declare your all components.

**Koin is lazy by nature**. A module only declare your definitions. Koin will create an instance of your component only when you will ask for it.

### Declare a singleton

A singleton definition describes a component for a unique instance in Koin.

Given a Kotlin class `class MyComponent()`, let's declare a singleton instance with the `bean` function:

```kotlin
val myModule = applicationContext {

    // A singleton definition for MyComponent
    bean { MyComponent() }
} 
```

### Declare a factory

A factory definition describes a component which gives you a new instance each time your ask for it.

Given a Kotlin class `class MyPresenter()`, let's declare a factory instance with the `factory` function:

```kotlin
val myModule = applicationContext {

    // A factory definition for MyComponent
    factory { MyPresenter() }
} 
```

Each time you will ask for `MyPresenter` component, a new instance will be created.
 
### Resolve dependencies with constructor injection

Definitions are described by `bean` and `factory` functions. To link dependencies between definitions, we use class constructor for **constructor dependency injection**.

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

The `get()` function will resolve the needed instance when needed. That also means that you can use freely use `componentA` inside `ComponentB` class, as it will be injected by Koin.

### Multiple type binding

By default, a definition expose its type only and Koin won't match any parent type. Given a class and its interface:

```kotlin
interface MyInterface
class ComponentA() : MyInterface
```

To make a defintion that match `MyInterface`, we can use the `as` expression either use the `bind` keyword:

```kotlin
val myModule = applicationContext {
    // will match MyInterface type only
    bean { ComponentA() as MyInterface } 
	
    // will match ComponentA and MyInterface types
    bean { ComponentA() } bind MyInterface::class 
}
```


### Linking modules

All definitions are lazy. This means that instances will be resolved at runtime. To assemble modules, just list them when your start Koin. Given modules with respecting definitions:

```kotlin
val moduleA = applicationContext {
    bean { ComponentA() }
} 
val moduleB = applicationContext {
    bean { ComponentB(get()) }
} 
```

To run `moduleB`, you need `moduleA`. Just list them all at start: `startKoin(this, listOf(moduleA,moduleB))`

## Koin for Android

Koin works out of the box with Android world. Just get the needed Gradle dependency and start Koin with your modules 👍

### Just start it

Koin is launched from your Android app with a single line:

```kotlin
class MyApplicatoin : Application() {

    override fun onCreate() {
    	 super.onCreate()

    	 //Start Koin
    	 startKoin(this, /* list of modules */)
    }
}
```

### Retrieve Koin instances

Koin propose you to retrieve your components inside your `Activity` and `Fragment` with `by inject()` or `get()` functions.

Given a declared module, with for `class MyComponent`:

```kotlin
val myModule = applicationContext {
    bean { MyComponent() }
} 
```

<br>

We have two options:

* **lazy injected property** declaration with `by inject()`

```kotlin
val myComponent by inject<MyComponent>()
```

* **eager inject** with `get()` 

```kotlin
class MyActivity : AppCompatActivity() {

    override fun onCreate() {
    	 super.onCreate()

    	 val myComponent = get<MyComponent>()
    }
}
```

Those two functions can also be used in `Fragment` and `Service`.

## Koin for Android Architecture

### Declare a ViewModel

For Android Architecture Components, Koin propose a couple of features to help you create ViewModel instances from Koin and inject it by constructor. Just get the Gradle dependency, start Koin and you're ready 👍

The `koin-android-architecture` module introduce the new `viewModel` keyword to declare a `ViewModel` component.

Given `MyViewModel` a ViewModel class: `class MyViewModel() : ViewModel()`

```kotlin
val myModule = applicationContext {

    // A viewModel definition for MyViewModel
    viewModel { MyViewModel() }
} 
```

### Inject a ViewModel

Given `MyViewModel` ViewModel class with a its `MyRepository` dependency:

```kotlin
class MyRepository()
class MyViewModel(myRepository : MyRepository) : ViewModel()
```

The corresponding Koin module:

```kotlin
val myModule = applicationContext {
    // MyRepository singleton definition
    bean { MyRepository() } 

    // MyViewModel viewModel definition
    viewModel { MyViewModel(get()) }
} 
```

<br>
As for standard injection, you have two ways of retrieving your `MyViewModel` instance:

* **lazy injected property** declaration with `by viewModel()`

```kotlin
val myViewModel by viewModel<MyViewModel>()
```

* **eager inject** with `getViewModel()` 

```kotlin
class MyActivity : AppCompatActivity() {

    override fun onCreate() {
    	 super.onCreate()

    	 val myViewModel = getViewModel<MyViewModel>()
    }
}
```

The `MyRepository` will be injected when retrieving `MyViewModel` instance.

### Shared ViewModel

In `Fragment` classes, if you want to reuse ViewModel instance from parent `Activity`, just use the `by sharedViewModel()` and `getSharedViewModel()` functions.

## Testing with Koin

Koin propose the `koin-test` module to help bring Koin features on your test files.

### JUnit tests

For a JUnit test file, tag it with `KoinTest` interface. Then it will unlock you `by inject()` and `get()` functions:

```kotlin
class WeatherRepositoryTest : KoinTest {

    val repository by inject<WeatherRepository>()

    @Before
    fun before() {
        startKoin(testWeatherApp)
    }
```

### Android instrumented tests

Same as JUnit file, just tag it with with `KoinTest` interface to gain access to Koin fatures and runtimes.

```kotlin
@RunWith(AndroidJUnit4::class)
class WeatherDAOTest : KoinTest {

    /*
     * Inject needed components from Koin
     */
    val weatherDatabase: WeatherDatabase by inject()
    val weatherWebDatasource: WeatherWebDatasource by inject()
    val weatherDAO: WeatherDAO by inject()
    
``

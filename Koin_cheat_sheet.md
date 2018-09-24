# Koin Cheat Sheet 

## What is Koin?

![](./img/koin_banner.png)

Koin is a pragmatic and concise Kotlin dependency injection framework: 

- DSL First: describe your app with a Kotlin DSL (compiled directly with your code, refactor friendly) 
- Lightweight: a small container to run your definitions from everywhere
- Pragmatic: easy API to understand and use (just a few keywords and API functions) 

Below is a cheatsheet to help you use Koin. You can also check the website for online documentation: [https://insert-koin.io](https://insert-koin.io)

## Koin DSL

The first thing to do with Koin is declare the components you want assemble and inject with the Koin DSL. An application which uses Koin describes its components via Koin modules. A Koin module gather your definitions.

A quick recap of the Koin DSL main keywords:

* `module` - create a Koin Module
* `single` - define a *singleton* definition
* `factory` - define a *factory* definition
* `viewModel` - define an Android *ViewModel* definition
* `get` - resolve a component dependency

## Defining your components with modules

Given classes:

```kotlin
class DataRepository()
interface Presenter
class MyPresenter(val repository : Repository) : Presenter
class MyViewModel(val repository : Repository) : ViewModel()
```

Let's define a Koin module:

```kotlin
val myModule = module {

    // Define a singleton for type  DataRepository
    single { DataRepository() }

    // Define a factory for type Presenter (create a new instance each time)
    // Resolve constructor dependency with get()
    factory<Presenter> { MyPresenter(get()) }

    // Define a ViewModel for type MyViewModel
    // Resolve constructor dependency with get() 
    viewModel { MyViewModel(get()) }
} 
```


## Just start it

Koin is launched from your Android app with a single line:

```kotlin
startKoin(this, listOf(myModule))
```

## Inject and retrieve instances

Koin propose you to retrieve your components inside your `Activity` and `Fragment` with `by inject()` or `get()` functions. The `by viewModel()` and `getViewModel()` are dedicated to ViewModel definitions.

```kotlin
class MyActivity : AppCompatActivity() {

    // Lazy injected
    val presenter : Presenter by inject()

    // Lazy injected ViewModel
    val myViewModel : MyViewModel by viewModel()

    override fun onCreate() {
    	 super.onCreate()

    	 // Eager inject
    	 val presenter : Presenter = get()

    	  // eager inject ViewModel
    	 val myViewModel : MyViewModel = getViewModel()
    }
}
```

## Testing with Koin

Koin propose the `koin-test` Gradle module to help bring Koin features on your test files.

For a JUnit test file, tag it with `KoinTest` interface. Then it will unlock you `by inject()` and `get()` functions:

```kotlin
class WeatherRepositoryTest : KoinTest {

    val repository by inject<DataRepository>()

    @Before
    fun before() {
        // Start myModule Koin module
        startKoin(listOf(myModule))
    }
```

For Android test, just tag it with with `KoinTest` interface to gain access to Koin features and runtimes. Koin is already started, as it is in your `Application`.

```kotlin
@RunWith(AndroidJUnit4::class)
class WeatherDAOTest : KoinTest {

    val weatherDatabase by inject<WeatherDatabase>()
    val WeatherDAO by inject<weatherDAO>()
```

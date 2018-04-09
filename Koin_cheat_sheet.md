# Koin Cheat Sheet 

## What is Koin?

Koin is a pragmatic and concise Kotlin dependency injection framework.

Koin is: 

- DSL First: describe your app with a Kotlin DSL (compiled directly with your code, refactor friendly) 
- Concise: easy API to learn (few DSL keywords and few key API) 
- Pragmatic: match developers need in a simple way

## Koin DSL

The first thing to do with Koin is declare the components you want assemble and inject with the Koin DSL. An application which uses Koin describes its components via Koin modules. A Koin module gather your definitions.

A quick recap of the Koin DSL main keywords:

* `applicationContext` - create a Koin Module
* `bean` - provide a bean definition
* `factory` - provide a *factory* bean definition
* `viewModel` - provide an Android *ViewModel* bean definition
* `get` - resolve a component dependency
* `bind` - additional Kotlin type binding for given bean definition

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
val myModule = applicationContext {

    // Define a singleton for type  DataRepository
    bean { DataRepository() }

    // Define a factory for type Presenter (create a new instance each time)
    // Resolve constructor dependency with get()
    factory { MyPresenter(get()) as Presenter}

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
    val presenter by inject<Presenter>()

    // Lazy injected ViewModel
    val myViewModel by viewModel<MyViewModel>()

    override fun onCreate() {
    	 super.onCreate()

    	 // Eager inject
    	 val presenter = get<Presenter>()

    	  // eager inject ViewModel
    	 val myViewModel = getViewModel<MyViewModel>()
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
``

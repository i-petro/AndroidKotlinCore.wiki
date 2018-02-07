# 1. Add dependency
Add MVP core dependency to your *gradle* file:
```groovy
dependencies {
    implementation 'com.androidkotlincore:entityconverter:x.y.z'
}
```
Always use the latest library version is: [ ![Download](https://api.bintray.com/packages/peterilchenko/AndroidKotlinCore/entityconverter/images/download.svg) ](https://bintray.com/peterilchenko/AndroidKotlinCore/entityconverter/_latestVersion)

# 2. Register converters
First of all, create converter's context:
```kotlin
val converter: ConvertersContext = ConvertersContextImpl()
```
Register your entity converters using one of the next possibilities:
> Note! For greater flexibility, follow the next rules:
> * use *input* class *ABSTRACT* as possible
> * use *output* class *CONCRETE* as possible.

## 2.1 Registering via method reference
```kotlin
//method signature:

/**
* @param inClass   input class - abstract as possible
* @param outClass  output class - concrete as possible
* @param converter convert function reference
*/
fun <IN : Any, OUT : Any> registerConverter(
    inClass: Class<IN>,
    outClass: Class<OUT>,
    converter: KFunction3<
                    @ParameterName(name = "input") IN,
                    @ParameterName(name = "token") Any?,
                    @ParameterName(name = "convertersContext") ConvertersContext,
                    OUT>)
//usage:
converter.registerConverter(User::class.java, UserDb::class.java, ::toDb)

//converting method
private fun toDb(input: User, token: Any?, converter: ConvertersContext) = UserDb(input)
```

```kotlin
//method signature:
/**
 * @param inClass   input class - abstract as possible
 * @param outClass  output class - concrete as possible
 * @param converter convert function reference
 */
inline fun <IN : Any, OUT : Any> ConvertersContext.registerConverter(
    inClass: Class<IN>,
    outClass: Class<OUT>,
    crossinline converter: (IN, ConvertersContext) -> OUT)

//usage:
converter.registerConverter(::toDb)

//converting method
private fun toDb(input: User, token: Any?, converter: ConvertersContext) = UserDb(input)

```
## 2.2 Registering via function
```kotlin
//method signature:
fun <IN : Any, OUT : Any> registerConverter(
    inClass: Class<IN>,
    outClass: Class<OUT>,
    converter: (IN, Any?, ConvertersContext) -> OUT)

//usage:
converter.registerConverter(UserRest::class.java, UserDb::class.java) { input, tag, convertersContext -> UserDb(input) }
```

```kotlin
//method signature:
fun <IN : Any, OUT : Any> registerConverter(
    inClass: Class<IN>,
    outClass: Class<OUT>,
    converter: (IN, ConvertersContext) -> OUT)

//usage:
converter.registerConverter(UserRest::class.java, UserDb::class.java) { input, convertersContext -> UserDb(input) }
```


```kotlin
//method signature:
inline fun <reified IN : Any, reified OUT : Any> ConvertersContext.registerConverter(crossinline converter: (IN) -> OUT)

//usage:
converter.registerConverter { input: User -> UserDb(input) }
```

## 2.3 Registering using *ConvertersContextRegistrationCallback*
If you want to delegate converter's registration to the some class, just implement [ConvertersContextRegistrationCallback](https://github.com/i-petro/AndroidKotlinCore/blob/master/entityconverter/src/main/java/com/androidkotlincore/entityconverter/ConvertersContextRegistrationCallback.kt)

```kotlin
class RegistrationCallback : ConvertersContextRegistrationCallback{
    override fun register(convertersContext: ConvertersContext) {
        convertersContext.registerConverter(User::class.java, UserDb::class.java, ::toDb)
    }

    private fun toDb(input: User, token: Any?, converter: ConvertersContext) = UserDb(input)
}
```

# 3. Converting entities
Convert your entity using one of the next possibilities:

## 3.1 Simple entity converting
```kotlin
//method signature:
/**
* Convert single object to another type.
*
* @param input     some object
* @param token     token that will be passed in [ConvertersContext.convert] method.
* @param outClass  class of type you want convert object to
* @return converted object
*/
fun <IN : Any, OUT : Any> convert(input: IN, token: Any?, outClass: Class<OUT>): OUT

fun <IN : Any, OUT : Any> convert(input: IN, outClass: Class<OUT>): OUT = convert(input, Unit, outClass)

//usage:
val userDb1 = converter.convert(userImpl, null, UserDb::class.java)
val userDb2 = converter.convert(userImpl, UserDb::class.java)
```

```kotlin
//method signature:
inline fun <reified OUT : Any> ConvertersContext.convert(input: Any): OUT
inline fun <reified OUT : Any> ConvertersContext.convert(input: Any, token: Any?): OUT

//usage:
val userDb1: UserDb = converter.convert(userImpl)
val userDb2: UserDb = converter.convert(userImpl, token = null)
```
## 3.2 Converting collections of entities

```kotlin
//method signature:
fun <IN : Any, OUT : Any> convertCollection(collection: Iterable<IN>, token: Any?, outClass: Class<OUT>): List<OUT>

fun <IN : Any, OUT : Any> convertCollection(collection: Iterable<IN>, outClass: Class<OUT>): List<OUT> = convertCollection(collection, Unit, outClass)

//usage
val userDbList1: List<UserDb> = converter.convert(listOf(userImpl))
val userDbList2: List<UserDb>= converter.convert(listOf(userImpl), token = null)
```

## 3.3 Converting using mapping functions
You can use mapping converting functions to perform entity converting using RxJava or Streams API
```kotlin
fun <IN : Any, OUT : Any> convertFunc(outClass: Class<OUT>): (input: IN) -> OUT
fun <IN : Any, OUT : Any> convertFunc(outClass: Class<OUT>, token: Any?): (input: IN) -> OUT
fun <IN : Any, OUT : Any> convertCollectionFunc(outClass: Class<OUT>): (input: Iterable<IN>) -> List<OUT>

//usage
Observable.just(userDb1, userDb2, userDb3)
          .map(converter.convertFunc(UserModel::class.java))
```
# 4. Converting entity hierarchy

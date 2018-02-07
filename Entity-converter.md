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
val context: ConvertersContext = ConvertersContextImpl()
```
Register your entity converters using one of the next possibilities:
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
//sample:
context.registerConverter(User::class.java, UserDb::class.java, ::toDb)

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

//sample:
context.registerConverter(::toDb)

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

//sample:
context.registerConverter(UserRest::class.java, UserDb::class.java) { input, tag, convertersContext -> UserDb(input) }
```

```kotlin
//method signature:
fun <IN : Any, OUT : Any> registerConverter(
    inClass: Class<IN>,
    outClass: Class<OUT>,
    converter: (IN, ConvertersContext) -> OUT)

//sample:
context.registerConverter(UserRest::class.java, UserDb::class.java) { input, convertersContext -> UserDb(input) }
```


```kotlin
//method signature:
inline fun <reified IN : Any, reified OUT : Any> ConvertersContext.registerConverter(crossinline converter: (IN) -> OUT)

//sample:
context.registerConverter { input: User -> UserDb(input) }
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


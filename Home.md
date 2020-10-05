# CxConfigProvider
[[Images/cxLogo.PNG]]
<br>[What is it?](#whatisit)
<br>[Quick Start](#quickstart)
<br>[Configuration](#configuration)
<br>

## <a name="whatisit">What is it?</a>
**CxConfigProvider** is a Java library that helps in handling configurations.  
It can read configurations in JSON or YAML formats, and initialises a bean with the configuration.

## <a name="quickstart">Quick Start</a>
1. add cx-config-provider to your build path ( [maven](#maven) , [gradle](#gradle) , or jar)
1. create a bean that matches the configuration
1. in your code get an instance of config provider  

``` java
ConfigProvider configProvider = ConfigProvider.getInstance();
```

4. initialize it with a <code>ConfigReader</code>

``` java
configProvider.init(uid, configReader)
```

5. load the configuration into a bean

``` java
MyConfig myConfiguration = configProvider.getConfiguration(uid, myProperties.CONFIG_PREFIX, MyConfig.class);
```

to see what ConfigProvider can do, look at the [scenarios](https://github.com/checkmarx-ltd/cx-config-provider/tree/master/src/test/resources/cucumber/configprovider)

## <a name="configuration">Configuration Details</a>
You can find published releases on Maven Central.
### <a name="maven"> for maven </a>
add the dependency to your pom.xml
```xml
<dependency>
    <groupId>com.checkmarx</groupId>
    <artifactId>cx-config-provider</artifactId>
    <version>1.0.7</version>
</dependency>
```
run
```
mvn clean install
```

### <a name="gradle"> for gradle </a>
add dependency to build.gradle
```bash
dependencies {
    compile("com.checkmarx:cx-config-provider:1.0.7")
}
```
run
```
gradlew clean build
```
# Introduction #

Settings provider is a library for loading .properties file and construct an immutable java object specified with interface and initialized with data from the .propertires file.

## Library depencies ##
  * [Apache commons lang3](http://commons.apache.org/proper/commons-lang/)
  * [Apache commons logging](http://commons.apache.org/proper/commons-logging/)
  * [Javassist](http://sourceforge.net/projects/jboss/files/Javassist/)

To start using Service Provider just add sjpu-service-provider.jar and depencies to your project.

# Simple usage #

Let's load a proxy server properties from resource proxy.properties:
```
# proxy.properties file content
proxy.host=example.org
proxy.port=80
proxy.user=example
proxy.password=org
```

For the first, an interface should be declared for accessing to values:
```
public interface IProxySettings {
  public String getProxyHost();

  public int getProxyPort();
 
  public String getProxyUser();

  public String getProxyPassword();
}
```

Next and the last step - load values from the properties file:
```
  final IProxySettings proxySettings;
  try {
    proxySettings = Config.use("/proxy.properties").get(IProxySettings.class);
  } catch (SettingsException e) {
    // Somewhy the propertires file could not be loaded or parsed
    return;
  }

  System.out.println("Use proxy [host = " + proxySettings.getProxyHost() + 
                              ", port = " + proxySettings.getProxyPort() +
                              ", user = " + proxySettings.getProxyUser() +
                              ", pass = " + proxySettings.getProxyPassword()
                     ); 

```

## How it works ##
### Names matching ###

Method name and property name matching:
Property name is splitted by dots and clue capitalized parts. Allowed prefixes for methods are 'get' and 'is'.

Examples:
very.long.property.name could be matched to the following methods:
  * veryLongPropertyName
  * getVeryLongPropertyName
  * isVeryLongPropertyName

It is possible to link any property name to a method with annotation @PropertyName :
```
public interface IProxySettings {
  @PropertyName("proxy.host")
  public String myProxyHost();

  public int getProxyPort();
}
```

### Data types supported ###
Allowed data types to be used as return values are:
  * primitives (boolean, long, int, short, byte, char, double, float)
  * Wrappers for primitives (Boolean, Long, Integer, Short, Byte, Character, Double, Float)
  * Strings
  * Enums
  * Arrays, lists, sets and maps of the listed before types.
  * Map with string keys and interface as values for loading named groups of settings

Parsing data rules:
  * Strings are passed 'as is'.
  * For booleans allowed following values: 'on', 'yes', 'true' as true and 'off', 'no', 'false' for false
  * For primitives and primitive wrappers a Type.parseType is used (for example: Integer.parseInt(string value))
  * For enums a case-insensitive search of enum names is used.
  * Values for arrays, lists, sets and maps key-value pairs delimited with coma (','). Default delimiter could be overridden with @Delimiter annotation
  * Key and value are delimited with semicolon (':'). The delimiter could be overridden with 'splitter' attribute of @MapOf annotation

Elements data types for lists, sets and maps should be specified with @ListOf, @SetOf and @MapOf annotations respectively. See [ComplexSettings.java](https://code.google.com/p/simple-java-project-utilites/source/browse/settings-provider/test/java/org/xblackcat/sjpu/settings/ComplexSettings.java) and [complex.properties](https://code.google.com/p/simple-java-project-utilites/source/browse/settings-provider/test/res/source/complex.properties) for examples.

By default null values are not permitted for values and all properties listed in holding interface should be specified.
There is an ability to specify a default value for missing property in file with @DefaultValue annotation.

For the settings holder
```
public interface IOptionalSettings {
  @DefaultValue("80")
  int getHttpPort();
}
```
if there a 'http.port' property is specified in a .properties file the settings will return the value. If the property 'http.port' is not set a 80 will be returned.

To allow return null for a property mark method with @Optional annotation: if a property is not exist a null value will be returned. @Optional annotation can not be used with primitive types of properties.

### More examples ###
[SettingsProviderExamples](https://github.com/xBlackCat/sjpu-settings-provider/wiki/SettingsProviderExamples)
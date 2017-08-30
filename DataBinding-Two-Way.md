##### The basic setup for Two-Way DataBinding is the same as described for One-Way: [example](https://github.com/mpnsk/CookbookAndroid/commit/87b13b01e4bd7dae4d453fbba694bb7d592e9609)

To enable DataBinding the *other* way, you need your Data to be able to be observable

The official Android docs describe how to write it either as [Observable Object](https://developer.android.com/topic/libraries/data-binding/index.html#observable_objects) or as having [ObeservableFields](https://developer.android.com/topic/libraries/data-binding/index.html#observablefields)

Then you need to set your observable Object to the variable in your view through the *Binding class:
```java
ActivityMainBinding binding = ...
binding.setMyData(new MyObservableObject());
```
and in your xml layout:
```xml
<data>
    <variable 
        name="myData" 
        type="com.paunoski.manuel.databinding_two_way.MyObservableObject" />
</data>
```
where `myData` may be any camelCased name


___

note that you can't change bound Views directly once they are bound 
```java
binding.editText.setText("this doesn't work any more");
```
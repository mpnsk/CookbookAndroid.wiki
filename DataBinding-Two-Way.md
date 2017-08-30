##### The basic setup for Two-Way DataBinding is the same as described for One-Way: [example](https://github.com/mpnsk/CookbookAndroid/commit/87b13b01e4bd7dae4d453fbba694bb7d592e9609)

##### After this comes a relevant example commit for [observable objects](https://github.com/mpnsk/CookbookAndroid/commit/cfb0cf41b9e5d1647402582b1fef2c876ddc5f92) and [observable fields](https://github.com/mpnsk/CookbookAndroid/commit/78bafd6bd6f769d90350a1780d588904126b9fe9)


To enable DataBinding the *other* way, you need your Data to be able to be observable

The official Android docs describe how to write it either as [Observable Object](https://developer.android.com/topic/libraries/data-binding/index.html#observable_objects) or as having [ObeservableFields](https://developer.android.com/topic/libraries/data-binding/index.html#observablefields)

Now when you create a variable in your xml layout:
```xml
<data>
    <variable 
        name="myData" 
        type="com.paunoski.manuel.databinding_two_way.MyObservableObject" />
</data>
```
you can connect your observable Object to it through the method your *Binding class generates:
```java
ActivityMainBinding binding = ...
binding.setMyData(new MyObservableObject());
```

where `myData` may be any camelCased 


here is a [list](https://stackoverflow.com/documentation/android/111/data-binding-library/6634/built-in-two-way-data-binding#t=201708301221039469685) from Stack overflow of elements that now can be bound to sync back data changes from the ui

*note again that in contrast to One-Way Binding you bind them with a `@={}` instead of a simple `@{}`*
___

note that you can't change a Views content directly through the View once it is bound 
```java
binding.editText.setText("now this doesn't work any more");
```
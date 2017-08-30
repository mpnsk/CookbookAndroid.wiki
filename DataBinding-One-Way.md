One Way Binding setup can be illustrated in one simple [commit](https://github.com/mpnsk/CookbookAndroid/commit/4304b2004ce30a4fece71768ab15aa57b7e33cb2)

The important parts are

* enable DataBinding in gradle
* move the XML namespace android prefix attribute (`xmlns:android`) to a all embracing top-level `<layout>` tag, create one if need be
* *build the project once!*
* get the newly generated PascalCased XxYyBinding class from `DataBindingUtil.setContentView(this, layout)`. *Not* its super class ViewDataBinding! The XxYyBinding class gets its name from the snake_cased xx_yy.xml layout
* have access to every view identified by id in your layout from said Binding
* introduce your data objects to your xml as `<variable>` and access their fields with `text="@{variableName.field}"`
* connect your data to the binding though a the generated method `binding.setVariableName(myData);` 
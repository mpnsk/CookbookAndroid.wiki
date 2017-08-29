One Way Binding setup can be illustrated in one simple [commit]()

The important parts are

* enable DataBinding in gradle
* move the XML namespace android prefix attribute (`xmlns:android`) to a all embracing top-level `<layout>` tag, create one if need be
* *build the project once!*
* get the newly generated PascalCased XxYyBinding class from `DataBindingUtil.setContentView(this, layout)`. *Not* its super class ViewDataBinding!
* have access to every widget with an id in your layout from said Binding class
One Way Binding setup can be illustrated in one simple [commit]()

The important parts are

* enable DataBinding in gradle
* move the XML namespace android prefix attribute (`xmlns:android`) to a all embracing top-level `<layout>` tag, create one if need be
* get the newly generated PascalCased Binding class from DataBindingUtil. *Not* its super class ViewDataBinding!

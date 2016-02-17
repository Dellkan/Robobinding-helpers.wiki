# Introduction
## What does it do? What is it for?
Robobinding, in essence, replaces the LayoutInflater with its own variant, and by doing so add a metric ton of customizability to the inflated .xml files. When you build layouts from xml files, robobinding will ask you for a model. 

Inside the layout file, you'll have access to a new namespace: `bind:<attribute>`. The aforementioned attribute is completely customizable, and can be set up through creating annotated classes which handles the transition back and forth between the view, and your model. Examples of such a bindings can be found [here](https://github.com/Dellkan/Robobinding-helpers/tree/master/robobinding-helpers-common/src/main/java/com/dellkan/robobinding/helpers/common/viewattributes)

What this library attempts to do is to add utility to your robobinding workflow, and remove some of the boilerplate robobinding typically forces you through. 

### It has a bunch of typical sensible bindings
Robobinding itself adds the option to create viewbindings, but being sparse, it provides very few pre-built ones. To prevent you from having to create bindings for all the typical views, robobinding-helpers provides many commonly used ones through the optional `com.dellkan.robobinding.helpers.common` package. 

### It allows you to skip almost all of the netbean boilerplate

Without library:

```Java
class MyClass {
    String title;
    public String getTitle() {
        return this.title;
    }
    public void setTitle(String title) {
        this.title = title;
    }
}
```

With library:
```Java
class MyClass {
    @GetSet
    String title;
}
```

It also has `TwoStateGetSet`, which you can use on boolean values. It generates `isPropertyActive` and `isPropertyInactive` which you can use directly in your templates, for instance on `RadioButton`

### It adds optional validation to your models
Robobinding-helpers packs in a bunch of validation-related annotations you can put on your model-fields.

_(I'll add some examples of this later)_

### It adds export to your models`
Add `@AddToData` to all the fields on your model that you want exported. (See [@AddToData source](https://github.com/Dellkan/Robobinding-helpers/blob/master/robobinding-helpers-api/src/main/java/com/dellkan/robobinding/helpers/modelgen/AddToData.java) for info and options)

Then try running this:

```Java
new JSONObject(mymodel.getData())
```
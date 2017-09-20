The following is a step-by-step guide on how to implement custom components (models, adapters, and fragments) for personal purposes.
At the end of this section, we want to show
 1. a list containing items with one line of text (+image), and
 2. an expandable list containing group items with three lines of text (+image) and child items with one line of text (+image)

## Models
We start by creating a model class `OneLineDummy` extending the `OneLineImageItem` for the list view containing just items with only one line of text (+image).

```java
public class OneLineDummy extends OneLineImageItem {
    public OneLineDummy() {
        super(0, "First line", R.drawable.ic_android);
    }
}
```

For the expandable list, we add a `ThreeGroupOneChildItem` extending the `ThreeLineImageGroupItem` class and pass to it our `OneLineDummy` which we created previously.

```java
public class ThreeGroupOneChildItem extends ThreeLineImageGroupItem<OneLineDummy> {
    public ThreeGroupOneChildItem(List<OneLineDummy> children) {
        super(0, "First line", "Second line", "Third line", R.drawable.ic_android_blue, children);
    }
}
```

As we only consider to have fixed item IDs, images, and texts for each line in this example, we just create the default constructors for both models and call `super()` inside.

## Adapters

## Fragments
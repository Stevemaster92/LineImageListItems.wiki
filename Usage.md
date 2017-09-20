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

For the expandable list, we add a group item `ThreeGroupOneChildItem` extending the `ThreeLineImageGroupItem` class and pass to it our `OneLineDummy` as child item object which we created previously.

```java
public class ThreeGroupOneChildItem extends ThreeLineImageGroupItem<OneLineDummy> {
    public ThreeGroupOneChildItem(List<OneLineDummy> children) {
        super(0, "First line", "Second line", "Third line", R.drawable.ic_android_blue, children);
    }
}
```

As we only consider to have fixed item IDs, images, and texts for each line in this example, we just create the default constructors for both models and call `super()` inside.

## Adapters
For the first list, we can use the [`OneLineImageItemAdapter`](https://github.com/Stevemaster92/LineImageListItems/blob/master/lili/src/main/java/at/haselwanter/android/lili/adapters/OneLineImageItemAdapter.java) already provided by the library.
However, the expandable list  requires an `ExpandableListAdapter`. Therefore, we create our `ThreeGroupOneChildItemAdapter` from the `ExpandableListAdapter` and pass to it both model classes which we want to see in the list later on. Note, the first parameter of `ExpandableListAdapter<G, C>` indicates the group item object and the second the child item object.

```java
public class ThreeGroupOneChildItemAdapter extends ExpandableListAdapter<ThreeGroupOneChildItem, OneLineDummy> {
    public ThreeGroupOneChildItemAdapter(Context context, List<ThreeGroupOneChildItem> groups,
                                         ListFragment.OnListItemActionListener childListener) {
        super(context, new ThreeLineImageGroupItemAdapter<>(context, groups), childListener);
    }

    @Override
    protected ListAdapter<OneLineDummy> getChildAdapter(Context context, List<OneLineDummy> children) {
        return new OneLineImageItemAdapter<>(context, children);
    }
}
```

As a good advice, we slightly adapt the constructor of `ThreeGroupOneChildItemAdapter` such that we just have to pass the list of group items later on. Therefore, we create our preferred group item adapter inside the constructor. Here, we use the [`ThreeLineImageGroupItemAdapter`]((https://github.com/Stevemaster92/LineImageListItems/blob/master/lili/src/main/java/at/haselwanter/android/lili/adapters/ThreeLineImageGroupItemAdapter.java)) which is passed to the parent adapter via `super()`.
For the child items, we simply use the `OneLineImageItemAdapter`.

Additionally, each `ExpandableListAdapter` uses a `ListFragment.OnListItemActionListener` which triggers events when interacting with the child list items. This action listener can be omitted (by passing `null` as `childListener` argument) if no action should be performed at all.

## Fragments
As we want to show a list containing `OneDummy` items, we create a new fragment (`OneItemFragment`) which extends the `ListFragment<OneLineDummy>`. 

```java
public class OneItemFragment extends ListFragment<OneLineDummy> {
    @Override
    public String getFragmentTag() {
        return "one_item_fragment";
    }

    @Override
    protected ListAdapter<OneLineDummy> getAdapter() {
        return new OneLineImageItemAdapter<>(getContext(), list);
    }

    @Override
    protected List<OneLineDummy> loadData() {
        List<OneLineDummy> list = new ArrayList<>();

        for (int i = 0; i < MainActivity.NUMBER_OF_ITEMS; i++)
            list.add(new OneLineDummy());

        return list;
    }

    @Override
    protected void onNoDataLoaded() {
        // Here, a useful error message should be displayed indicating something went wrong.
    }
}
```

Our list adapter is the `OneLineImageItemAdapter` returned by `getAdapter()` which uses the `list` inherited from `ListFragment`. In this example, we just return a static list of ten `OneLineDummy` items in `loadData()`. But, the list items can be loaded from another source as well (e.g. database, file, network). `onNoDataLoaded()` is left empty as there is no error message to display.
Each model class obtains its own list adapter class.
The grandfather adapter of all items is the [`ListAdapter`](https://github.com/Stevemaster92/LineImageListItems/blob/master/lili/src/main/java/at/haselwanter/android/lili/adapters/ListAdapter.java) which provides basic adapter methods.
It follows the `ViewHolder` pattern where further custom list adapters override `prepareViewHolder()` and `populateView()` to initialize the views of the list items the adapter is responsible for.  

Basic adapters for each `LineImageItem` and `GroupItem` are already implemented and can be used right off the bat (e.g. [`OneLineImageItemAdapter`](https:/github.com/Stevemaster92/LineImageListItems/blob/master/lili/src/main/java/at/haselwanter/android/lili/adapters/OneLineImageItemAdapter.java), [`TwoLineImageGroupItemAdapter`](https://github.com/Stevemaster92/LineImageListItems/blob/master/lili/src/main/java/at/haselwanter/android/lili/adapters/TwoLineImageGroupItemAdapter.java)).
For the group item adapters, a custom group indicator from a resource XML file is used instead of the standard group indicator provided by Android. The standard animation when clicking a group list item is triggered by `toggleChildren()` and simply flips the arrow icon of the group indicator.
But, one can easily implement his/her own toggle action for it by overriding this method.

The [`ExpandableListAdapter`](https://github.com/Stevemaster92/LineImageListItems/blob/master/lili/src/main/java/at/haselwanter/android/lili/adapters/ExpandableListAdapter.java) is a placeholder for all list adapters used by an `ExpandableListView`.
It contains a `GroupItemAdapter` which is responsible for the group list items and a list of `ListAdapter`s which populate the views of the groups' child list items.
When extending this class, one has to pass the preferred `GroupItemAdapter` to the constructor and define the `ListAdapter` used for each child in `getChildAdapter()`, e.g.

```java
public class OneGroupOneChildItemAdapter extends ExpandableListAdapter<OneGroupOneChildItem, OneLineDummy> {
    public OneGroupOneChildItemAdapter(Context context, List<OneGroupOneChildItem> groups, ListFragment.OnListItemActionListener childListener) {
        super(context, new OneLineImageGroupItemAdapter<>(context, groups), childListener);
    }

    @Override
    protected ListAdapter<OneLineDummy> getChildAdapter(Context context, List<OneLineDummy> children) {
        return new OneLineImageItemAdapter<>(context, children);
    }
}
```

Additionally, each `ExpandableListAdapter` uses a `ListFragment.OnListItemActionListener` which triggers events when interacting with the child list items. This action listener can be omitted (by passing `null`) if no action should be performed at all.

## ViewHolder
As already mentioned above, each adapter class follows the `ViewHolder` pattern. One simply implements/overrides `prepareViewHolder()` and `populateView()` for initializing the `ViewHolder` and the view of each list item.
In `prepareViewHolder()`, we store the `ViewHolder` object in the tag of the list item's view which we access in `populateView()` in the next step. Since we also get the current list item by calling `getItem()` we can initialize each view held by our `ViewHolder`.

```java
@Override
protected void prepareViewHolder(View v) {
    v.setTag(new ViewHolder(v));
}

@Override
protected void populateView(View v, int position) {
    ViewHolder holder = (ViewHolder) v.getTag();
    T item = getItem(position);

    // Initialize views held by 'holder'.
    holder.firstLine.setText(item.getFirstLine());
    holder.image.setImageResource(item.getDrawableRes());
}

protected static class ViewHolder {
    public TextView firstLine;
    public ImageView image;

    public ViewHolder(View itemView) {
        firstLine = (TextView) itemView.findViewById(R.id.first_line);
        image = (ImageView) itemView.findViewById(R.id.image);
    }
}
```

The advantage of this approach is, when extending the adapter's functionalities, one can easily inherit and reuse the attributes from the parent's `ViewHolder` as the class is visible to all its child classes.
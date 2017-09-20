Besides the base [`TagFragment`](https://github.com/Stevemaster92/LineImageListItems/blob/master/lili/src/main/java/at/haselwanter/android/lili/fragments/TagFragment.java), the [`ListFragment`](https://github.com/Stevemaster92/LineImageListItems/blob/master/lili/src/main/java/at/haselwanter/android/lili/fragments/ListFragment.java) is the root fragment for all further list fragments and defines default methods for handling and loading list data.
Speaking of data loading, the fragment contains a `LoadDataTask` inner class extending the asynchronous task `LoadWithProgressBarTask` which loads data in the background while displaying a progress bar during this process.
The task gets its data from the abstract method `loadData()` which is implemented by each list fragment and returns the result as a list.
On finishing, the task updates the content of the list with the new data by calling the `ListFragment`'s `updateList()` method.
If no new data is available or could not be loaded, `onNoDataLoaded()` is called where, i.e. one can show an error message to the user.

```java
    ...
    
    private class LoadDataTask extends LoadWithProgressBarTask<Integer, Void, List<T>> {
        ...

        @Override
        protected List<T> doInBackground(Integer... params) {
            ...

            List<T> items = loadData();

            if (items == null)
                onNoDataLoaded();

            return items;
        }

        @Override
        protected void onPostExecute(final List<T> result) {
            ...
            updateList(result);
            ...
        }
    }
```

The `ListFragment` uses its own `OnListItemActionListener` for handling different actions when interacting with the list items.
At the moment, it only supports `onListItemSelected` events which are triggered via `AdapterView.OnItemClickListener.onItemClick()` if one specific list item is selected by the user.
In addition, one can set an `AbsListView.OnScrollListener` to fire events whenever the user scrolls the list up- or downwards.

```java
    @Override
    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
        if (position >= list.size())
            return;

        if (listener != null)
            listener.onListItemSelected(position, adapter.getItem(position));
    }
    
    ...
    
    public interface OnListItemActionListener {
        <T extends OneLineImageItem> void onListItemSelected(int position, T item);
    }
```

The [`ExpandableListFragment`](https://github.com/Stevemaster92/LineImageListItems/blob/master/lili/src/main/java/at/haselwanter/android/lili/fragments/ExpandableListFragment.java) extends the `ListFragment` and maintains an `ExpandableListView`.
Therefore, an `ExpandableListAdapter` has to be defined in `getExpandableAdapter()` in order to use the list view and its data correctly; the `getAdapter()` method is ignored.
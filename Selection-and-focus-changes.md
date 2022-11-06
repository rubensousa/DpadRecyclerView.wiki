It's important to distinguish between a selection event and a focus event.

You can change the selection state of a `DpadRecyclerView` while focus is in a completely separate view.

However, when the focus changes to different ViewHolders inside `DpadRecyclerView` (due to DPAD navigation for example), this will automatically fire a selection event.

## Focus changes

Your `ViewHolder` itemViews must be focusable, otherwise they won't be selected when the user presses the key events.

Do this either in XML or after `onCreateViewHolder`:

```kotlin
itemView.isFocusable = true
itemView.isFocusableInTouchMode = true
```

To observe focus changes, simply use a `OnFocusChangeListener`:

```kotlin
itemView.setOnFocusChangeListener { _, hasFocus ->
    if (hasFocus) {
        // React to focus gain
    } else {
        // React to focus loss
    }
}
```

## Selection changes

You can observe selection changes using the following:

```kotlin
recyclerView.addOnViewHolderSelectedListener(object : OnViewHolderSelectedListener {
    override fun onViewHolderSelected(
        parent: RecyclerView,
        child: RecyclerView.ViewHolder?,
        position: Int,
        subPosition: Int
    ) {}

    override fun onViewHolderSelectedAndAligned(
        parent: RecyclerView,
        child: RecyclerView.ViewHolder?,
        position: Int,
        subPosition: Int
    ) {}
})
```

If your ViewHolder implements `DpadViewHolder` you can also get these events automatically:

```kotlin
class ExampleViewHolder(view: View) : RecyclerView.ViewHolder(view), DpadViewHolder {

    override fun onViewHolderSelected() {}

    override fun onViewHolderDeselected() {}

}
```

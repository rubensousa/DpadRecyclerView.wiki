## Interopability 

`DpadRecyclerView` is also compatible with Leanback and can be used together in the same view hierarchy.

You can combine `DpadRecyclerView` with `BaseGridView` as follows:

* `DpadRecyclerView` as the parent RecyclerView and `BaseGridView` for the nested lists
* `BaseGridView` as the parent RecyclerView and `DpadRecyclerView` for the nested lists


## Themes

`DpadRecyclerView` does not require any theme like `Theme.Leanback`.

## VerticalGridView & HorizontalGridView

Instead of using `VerticalGridView` or `HorizontalGridView`, use `DpadRecyclerView` and set the orientation either via XML or programmatically :

```xml
<com.rubensousa.dpadrecyclerview.DpadRecyclerView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/recyclerView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
```
```kotlin
dpadRecyclerView.setOrientation(RecyclerView.VERTICAL)
// or
dpadRecyclerView.setOrientation(RecyclerView.HORIZONTAL)
```

## Window Alignment

BaseGridView:

```kotlin
recyclerView.windowAlignment = BaseGridView.WINDOW_ALIGN_NO_EDGE
recyclerView.windowAlignmentOffset = 0
recyclerView.windowAlignmentOffsetPercent = 100f
```

DpadRecyclerView:

```kotlin
recyclerView.setParentAlignment(
    ParentAlignment(
        edge = ParentAlignment.Edge.NONE,
        offset = 0,
        offsetRatio = 1f
    ),
    smooth = true
)
```

Edge alignment:

* `BaseGridView.WINDOW_ALIGN_NO_EDGE` -> `ParentAlignment.Edge.NONE`
* `BaseGridView.WINDOW_ALIGN_LOW_EDGE` -> `ParentAlignment.Edge.MIN`
* `BaseGridView.WINDOW_ALIGN_MAX_EDGE` -> `ParentAlignment.Edge.MAX`
* `BaseGridView.WINDOW_ALIGN_BOTH_EDGE` -> `ParentAlignment.Edge.MIN_MAX`

## Item Alignment

BaseGridView:

```kotlin
recyclerView.itemAlignmentOffset = 0
recyclerView.itemAlignmentOffsetPercent = 100f
recyclerView.isItemAlignmentOffsetWithPadding = true
```

DpadRecyclerView:

```kotlin
recyclerView.setChildAlignment(
    ChildAlignment(
        offset = 0,
        offsetRatio = 1.0f,
        includePadding = true
    ),
    smooth = true
)
```

## Selection changes

BaseGridView:

```kotlin
recyclerView.addOnChildViewHolderSelectedListener(object : OnChildViewHolderSelectedListener() {
    override fun onChildViewHolderSelected(
        parent: RecyclerView,
        child: RecyclerView.ViewHolder?,
        position: Int,
        subposition: Int
    ) {}

    override fun onChildViewHolderSelectedAndPositioned(
        parent: RecyclerView,
        child: RecyclerView.ViewHolder?,
        position: Int,
        subposition: Int
    ) {}
})
```

DpadRecyclerView:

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

## ItemAlignmentFacet or FacetProviderAdapter

This was typically used for configuring sub position alignment. Check this guide for sub positions: https://github.com/rubensousa/DpadRecyclerView/wiki/Customize-View-Alignment#subposition-alignment

If you were using `FacetProviderAdapter` for anything else, just write your own logic in the `RecyclerView.Adapter` and expose those events to the `ViewHolders` directly

## Item spacing

Item spacings are not supported by `DpadRecyclerView`. Please use the standard `RecyclerView.ItemDecoration` API for this.

This library provides some that might be helpful: https://github.com/rubensousa/Decorator/

## Presenters

These will still work out of the box with `DpadRecyclerView`, but feel free to use any other RecyclerView framework in case you want to get rid completely of the leanback dependency
## Parent Alignment

The parent alignment is the first configuration required for aligning views in `DpadRecyclerView`.
This configuration will take care of calculating the anchor position for your ViewHolders.

Consider the following example for a **vertical** `DpadRecyclerView`:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/10662096/200148271-a0a4cb4c-d134-4d08-a146-f35e468f79dd.png">

The red circle is centered both horizontally and vertically and serves as the anchor for all ViewHolders.

To create this configuration, you would do the following:

```kotlin
ParentAlignment(offsetRatio = 0.5f)
```

You can also create a top anchor:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/10662096/200148312-8f7a698e-226f-467e-8c57-f077839baf2e.png">

In this case, the configuration would be:

```kotlin
ParentAlignment(offset = resources.dpToPx(16), offsetRatio = 0.0f)
```

Both `offset` and `offsetRatio` start counting from the minimum edge of the `DpadRecyclerView`. For horizontal orientations, this would be the start and for vertical orientation this would be the top.

This is configurable via `dpadRecyclerView.setParentAlignment` or XML attributes.

### Alignment for the edges

By default, the views at the minimum and maximum edges won't be aligned to the keyline position specified by `ParentAlignment`. If you want to change this behavior, you need to change the `edge` argument of `ParentAlignment`:

```kotlin
ParentAlignment(edge = ParentAlignment.Edge.MIN_MAX)
```

* To align every view: `ParentAlignment.Edge.NONE`
* To align every view except the ones at the minimum edge: `ParentAlignment.Edge.MIN`
* To align every view except the ones at the maximum edge: `ParentAlignment.Edge.MAX`
* To align every view except the ones at the minimum edge and maximum edge (default behavior): `ParentAlignment.Edge.MIN_MAX`

## Child Alignment

The `ChildAlignment` class will take care of calculating the anchor position for your `ViewHolder` views.

Consider the following example for a **horizontal** `DpadRecyclerView`:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/10662096/200148250-72ddb35f-c9e9-46a8-b7ba-0d28286eaeee.png">

The red circle shows the keyline position defined by `ParentAlignment` and the green circles shows the anchor position of each child.

In this case, the combined configuration would be:

```kotlin
ParentAlignment(offset = resources.dpToPx(16), offsetRatio = 0.0f)
ChildAlignment(offsetRatio = 0.0f)
```

Example of centering views in a vertical `DpadRecyclerView`:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/10662096/200148368-8d09094d-0703-466b-9568-cd2c4f81a2e2.png">

```kotlin
ParentAlignment(offsetRatio = 0.5f)
ChildAlignment(offsetRatio = 0.5f)
```

### Padding

In case you want to include padding for the alignment position, set the `includePadding` to true:

```kotlin
ChildAlignment(offsetRatio = 0.0f, includePadding = true)
```

<img width="600" alt="image" src="https://user-images.githubusercontent.com/10662096/200148453-c629fd46-f37a-42c7-91ea-4dc24d7c4c02.png">

Padding will only be considered in the same orientation of the `DpadRecyclerView` and when the ratio is either `0.0f` or `1.0f`:

* start/top padding for horizontal/vertical when `offsetRatio` is 0.0f
* end/bottom padding for horizontal/vertical when `offsetRatio` is 1.0f


## SubPosition Alignment

You can define custom sub positions for every `ViewHolder` to align its children differently.
Each sub position alignment is essentially an extension of `ChildAlignment`.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/10662096/200148760-7af0b610-b24e-4b9f-9c4b-f5ba54b83234.png">

In this example, the sub positions 1 and 2 are both aligned by the first view and not themselves.

To achieve this, make sure your `ViewHolder` implements `DpadViewHolder` and return the configuration in `getAlignments`:


```kotlin
class ExampleViewHolder(view: View) : RecyclerView.ViewHolder(view), DpadViewHolder {

    private val alignments = ArrayList<ViewHolderAlignment>()

    init {
        alignments.apply {
            add(
                ViewHolderAlignment(
                    offsetRatio = 0.0f,
                    alignmentViewId = R.id.firstView,
                    focusViewId = R.id.firstView
                )
            )
            add(
                ViewHolderAlignment(
                    offsetRatio = 0.0f,
                    alignmentViewId = R.id.firstView,
                    focusViewId = R.id.secondView
                )
            )
            add(
                ViewHolderAlignment(
                    offsetRatio = 0.0f,
                    alignmentViewId = R.id.firstView,
                    focusViewId = R.id.thirdView
                )
            )
        }
    }

    override fun getAlignments(): List<ViewHolderAlignment> {
        return alignments
    }

}
```
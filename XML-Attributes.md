## Alignment attributes

```xml
<attr name="dpadRecyclerViewChildAlignmentOffset" format="dimension" />
<attr name="dpadRecyclerViewChildAlignmentOffsetRatio" format="float" />
<attr name="dpadRecyclerViewChildAlignmentOffsetRatioEnabled" format="boolean" />
<attr name="dpadRecyclerViewParentAlignmentEdge" format="enum">
    <enum name="none" value="0" />
    <enum name="min" value="1" />
    <enum name="max" value="2" />
    <enum name="min_max" value="3" />
</attr>
<attr name="dpadRecyclerViewParentAlignmentOffset" format="dimension" />
<attr name="dpadRecyclerViewParentAlignmentOffsetRatio" format="float" />
<attr name="dpadRecyclerViewParentAlignmentOffsetRatioEnabled" format="boolean" />
```

To understand what exactly each attribute changes, please check this page: https://github.com/rubensousa/DpadRecyclerView/wiki/Customize-View-Alignment


## Focus attributes

```xml
<attr name="dpadRecyclerViewFocusOutFront" format="boolean" />
<attr name="dpadRecyclerViewFocusOutBack" format="boolean" />
<attr name="dpadRecyclerViewFocusOutSideFront" format="boolean" />
<attr name="dpadRecyclerViewFocusOutSideBack" format="boolean" />
<attr name="dpadRecyclerViewSmoothFocusChangesEnabled" format="boolean" />
<attr name="dpadRecyclerViewFocusableDirection" format="enum">
    <enum name="standard" value="0" />
    <enum name="circular" value="1" />
    <enum name="continuous" value="2" />
</attr>
```

For more information, check this page: https://github.com/rubensousa/DpadRecyclerView/wiki/Selection-and-focus-changes

## Layout attributes

These default attributes from other ViewGroups are supported:

```xml
<attr name="spanCount" />
<attr name="reverseLayout" />
<attr name="android:gravity" />
<attr name="android:orientation" />
```


## Styling Example

You can apply a default style in your theme:

```xml
<style name="Theme.App" parent="Theme.MaterialComponents.NoActionBar">
    <item name="dpadRecyclerViewStyle">@style/DpadRecyclerViewStyle</item>
</style>

<style name="DpadRecyclerViewStyle">
   <!-- Attributes here -->
</style>
```

Or create individual styles:

```xml
<style name="HorizontalStartDpadRecyclerView">
    <item name="android:orientation">horizontal</item>
    <item name="dpadRecyclerViewChildAlignmentOffset">@dimen/list_margin_start</item>
    <item name="dpadRecyclerViewChildAlignmentOffsetRatio">0.0f</item>
    <item name="dpadRecyclerViewParentAlignmentEdge">min_max</item>
    <item name="dpadRecyclerViewParentAlignmentOffsetRatio">0.0f</item>
</style>

<style name="VerticalCenterDpadRecyclerView">
    <item name="android:orientation">vertical</item>
    <item name="dpadRecyclerViewChildAlignmentOffsetRatio">0.5f</item>
    <item name="dpadRecyclerViewParentAlignmentEdge">min_max</item>
    <item name="dpadRecyclerViewParentAlignmentOffsetRatio">0.0f</item>
</style>
```
Simple and User Friendly
***
# Legends
> _Actions by machine_

> **Actions by human**

> `UI elements`

# `Sellable` `Order` (Entry Point)

## Main workflow
1. _List available items for sales in `cell`s_
2. _Generate new `ID#` for order_
3. _Clear `amount` for each `cell`_
4. _Set `total` to 0_
5. **Input `guest` name** (optional)
6. **Swipe `cell`s and adjust `amount` in favorite `cell`s to select items**
7. _Recalculate `total` while `amount` in any `cell` is changed_
8. **Tap `pay`**
9. _Generate order for items in `cell`s with more than 1 `amount`_
10. _Transit to `Pay`_
11. **Come back** (see `Pay`)
12. _Restart from beginning_

## Alternative workflow: Empty selection in any time
1. **Tap `Empty`**
2. _Clear `amount` for each `cell`_
3. _Set `total` to 0_

## Alternative workflow: Discard current order and create new order in any time
1. **Tap `Discard`**
2. _Generate new `ID#` for order_
3. _Clear `amount` for each `cell`_
4. - _Set `total` to 0_

## Alternative workflow: Modify item in any time
1. **Tap `(i)`**
2. _Transit to `<item name>`_
3. **Come back** (see `<item name>`)
4. _Update `cell` for item_
5. _Update `total` if `amount` and/or `price` of cell is changed_

## Alternative workflow: Remove item in any time
1. **Swipe to right on `cell`**
2. _Display `Delete` in `cell`_
3. **Tap `Delete`** (tap other location to abort this workflow)
4. _Item in `cell` is moved to `Unsellable`_
5. _Delete `cell`_

# `Unsellable` `Out of Stock` (Any time)
## Main workflow
1. _List available items for sales in `cell`s_
2. **Swipe `cell` to browse all items**

## Alternative workflow: Modify item in any time
1. **Tap `(i)`**
2. _Transit to `<item name>`_
3. **Come back** (see `<item name>`)
4. _Update `cell` for item_

## Alternative workflow: Remove item in any time
1. **Swipe to right on `cell`**
2. _Display `Delete` in `cell`_
3. **Tap `Delete`** (tap other location to abort this workflow)
4. _Item in `cell` is removed_
5. _Delete `cell`_

# `New` `New Item` (Any time)
## Main workflow
1. _Display default value for new item_
2. **Input `Name` for item**
3. **Select `Category` from `picker` for item or input while `User Defined` is selected**
4. **Input `price` for item** (optional)
5. **Tap `Photo` to select photo for item from `Photo Albums` or tap `Camera` to take a photo using camera**
6. **Tap `Enter`**
7. _Insert new item_
8. _Reset default value in all `Controls` for preparing next new item_

## Alternative workflow: Reset all input and selection in any time
1. **Tap `Reset`**
2. _Display default value in all `Controls` for new item_

## Alternative workflow: Clear `image` for item (Any time)
1. **Tap `Clear`**
2. _Replace selected image with blank image_

# `Monthly Report` `History` (Any time)
## Main workflow
1. _Display all sales order list grouped by each month in `section`_
2. _Daily revenue and number of orders is shown in each `cell`_
3. **Swipe and tap favorite `cell`**
4. _Transit to `Daily Report`_

# `<item name>` `Order`|`Out of Stock` (from `Unsellable` and `Sellable`)
## Main workflow
1. _Display item name in `title`_
2. _Display `Category` for this item_
3. _Display `Price` for this item_
4. _Display `image` for this item_
5. **Input new `price` for this item** (optional)
6. _Save new price for this item while editing is end_
7. **Select new `image` for this item** (optional, see `New Item`)
8. _Save new image for this item_
7. **Tap `Unsellable` or `Sellable` to go back** (see `Unsellable` and `Sellable`)

## Alternative workflow: Toggle item to be sellable or unsellable in any time
1. **Tap `Sell` or `Unsell`** (depending on transition from `Unsellable` or `Sellable`)
2. _Move item to `Sellable` or `Unsellable`_
3. _Go back to `Sellable` or `Unsellable`_ (depending on transition from `Sellable` or `Unsellable`)

# `Daily Report` `History` (from `Monthly Report`)
## Main workflow
1. _Display year and month in `title`_
1. _Display all sales order list of this month grouped by each day in `section`_
2. _Display id, guest name and total price for each order in one `cell`_
3. **Swipe and tap favorite `cell`**
4. _Transit to `Order Info`_
5. _Come back from `Order Info`_ (see `Order Info`)

## Alternative workflow: go back to `Monthly Report` in any time
1. **Tap `back`**
2. _Go back to `Monthly Report`_

# `Order Info` `History` (from `Daily Report`)
## Main workflow
1. _Display `ID#`, `Guest`, `Total` of this order_
2. _Display unit price, amount and subtotal for each item in one `cell`_
3. _Display also current price and subtotal/total calculated by this price in the same `cell` for comparison_
4. **Swipe favorite `cell`**

## Alternative workflow: go back to `Daily Report`
1. **Tap `back`**
2. _Go back to `Monthly Report`_

# Miscellaneous
## `Tab Bar` in bottom
1. Any time tap one of `Order`, `Out of Stock`, `New Item` and `History` buttons will transit to corresponding view. See the above workflows.
2. Last contents will be kept in background and display again while transit to it again.

## `Save` button on top
1. `Save` button will be enabled once some contents are changed such as inserting, deleting, moving, updating.
2. Tap `Save` to commit these changes into persistent store, and then `Save` button will be disabled again.
3. It is unnecessary to tap `Save` in every change. While application is terminated, all pending changes will be committed into persistent store automatically. Users should not lose data incidentally.

===
**_End_**
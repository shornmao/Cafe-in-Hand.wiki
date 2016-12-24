Simple and User-friendly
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
_to be continued_
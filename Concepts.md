# Concepts

ServerSideGuiLib (SSGL) is used by extending `Menu`, then specifying and opening your menu in `open()`. Here, you
create a `MenuBuilder` of your chosen size such as `make9x3()`, and populate its slots with `addButton(int, Button)`.
Finally, once your menu is ready you open it for the player using `builder.open(player)`.

## Menu

A base class that defines your menu in `open()`. Not technically needed, however provides convenience being that you can
return to the same builder and save menu state.

If making your own utility submenus, then consider extending `ReturnableMenu`, which can be used for "popup" menus,
or `SucceedableMenu`,
which comes with a callback that can either succeed with a result or fail (`CancellableCallback`).

SSGL comes with a set of common utility menus in `Menus`, such as `selector()` for selecting out of a set of options,
and
text/number input fields using the anvil menu.

## MenuBuilder

Builder object for constructing your menu; normally run in your Menu's `open()` method. There are currently 8 different
sized menus available: 5x1 (i.e. Hoppers), 3x3 (i.e. Dispensers/Droppers), and 9x1 through 9x6.

Once obtained, you can add Buttons using `addButton(slotIndex, button)`. You can use a negative `slotIndex` to start
from
the end of the menu, or `AbstractContainerMenu#SLOT_CLICKED_OUTSIDE` = `-999` to click off the side of the menu (like
you were dropping an item).

## Input

Inputs are records defining the type of input given to a slot. Usually, you use `instanceof` to check the type, and
optionally pattern match any variables. For more information, check the [Inputs](https://github.com/JackFred2/ServerSideGuiLib/wiki/Inputs) page.

## Buttons

Buttons are a combination of a `Label` (see below), and a callback where you handle the given Input - this is where you'd
update the menu's state or perform an external action. Buttons don't actually need to carry out an action 
(see `Button#display`), nor do they need to have a label (see `Labels#EMPTY`).

## Labels

Labels are the cosmetic part of buttons - the item stack to display (or multiple), the animated interval, the name of the
stacks, any hints or input hints and so on.

Labels are created either using the `Label#builder` builder chain, or one of the convenience `Label#item` methods. When
using the builder, you have various methods to customize the label:
* `name(Component | String)` - Gives a custom name to a Label
* `hint(Component | String)` - Adds a hint in the label's lore; use this for e.g. context on what this button would do, 
  or a list of information on a display label.
* `inputHint([String,] Input)` - Adds a hint to the label showing what button to press to trigger the given `Input` - this
  renders the player's keybind if applicable, and so is recommended to use this method. You can optionally add a prefix
  String to tell the player depending on what this input would do.
* `item(ItemStack | Item)` - Use this item stack (or a new stack if passed an item). Can be called multiple times to
  create an animated label.
* `keepLore()` - If using an existing item stack, the vanilla lore will be hidden by default. This can be overridden with
  this method.
* `interval(int)` - If multiple items are used, then the Label becomes animated; use this method to change the interval.

Once built, you can use `build()` to return a `Label` to use in your `Button`s.
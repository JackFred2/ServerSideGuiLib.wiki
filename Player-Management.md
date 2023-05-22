# Making a Player Management GUI

In this example, we'll create a menu that lets server operators visually manage online players, and perform
certain actions on them - kick, ban, or change their gamemode.

## 0. Add as a dependency

See [Adding to your project via Gradle](https://github.com/JackFred2/ServerSideGuiLib/wiki#adding-to-your-project-via-gradle)

## 1. The Command

First, we will then create a command using Fabric API's `CommandRegistrationCallback` which will open a list of all online players,
and ask the operator to pick one:

```java
@Override
public void onInitialize() {
    
    // can be anywhere in your mod's initializer
    CommandRegistrationCallback.EVENT.register((dispatcher, registryAccess, environment) -> {
        dispatcher.register(Commands.literal("playerManagement")
            // make sure the player is an admin, and not a command block/server console
            .requires(stack -> stack.hasPermission(Commands.LEVEL_ADMINS) && stack.isPlayer())
            .executes(ctx -> {
                openPlayerSelector(ctx.getSource().getPlayerOrException());
                return 0;
            }));
    });
}

// In a separate function, so we can return to the player list later
public static void openPlayerSelector(ServerPlayer operator) {
    // create a list of options to show on the selection menu
    var options = new HashMap<Label, ServerPlayer>();
    for (var onlinePlayer : operator.server.getPlayerList().getPlayers())
    options.put(Label.playerHead(onlinePlayer).build(), onlinePlayer);
    
    // open the selection menu
    Menus.selector(operator, Component.literal("Player Management"), options, CancellableCallback.of(selectedPlayer -> {
        // open our management menu
        Sounds.interact(operator);
        new PlayerManagementMenu(operator, selectedPlayer).open();
    }, () -> {
        // close our menu
        Sounds.failure(operator);
        operator.closeContainer();
    }));
}
```

We will then create our menu class by class extending `Menu`:

```java
import net.minecraft.server.level.ServerPlayer;
import red.jackf.serversideguilib.api.menus.Menu;

public class PlayerManagementMenu extends Menu {
    private final ServerPlayer selectedPlayer;

    public PlayerManagementMenu(ServerPlayer player, ServerPlayer selectedPlayer) {
        super(player);
        this.selectedPlayer = selectedPlayer;
    }

    @Override
    public void open() {

    }
}
```

## 2. Populating our Menu

To start, lets add a display for the player we're editing, and a return button:

```java
public void open() {
    // Create our builder
    var builder = MenuBuilder.make9x1(Component.literal(player.getGameProfile().getName()));

    builder.addButton(0, Button.display(Label.playerHead(selectedPlayer).build()));
    builder.addButton(1, Button.display(Labels.DIVIDER));
    
    // return to the main menu
    builder.addButton(-1, Button.close(() -> {
        Sounds.failure(player);
        PlayerManagementExample.openPlayerSelector(player);
    }));

    builder.open(player);
}
```

Now, if we run `/playerManagement`, we can see the players online, and select one to bring up a menu:

[[media/PlayerManagement1.png|alt=9x1 Menu showing the selected player and a close button]]

## 3. Kick/Ban

Lets start with a kick button:

```java
// before builder.open(player)
builder.addButton(2, Button.leftClick(Label.builder().item(Items.ANVIL)
        .name("Kick Player")
        .inputHint(new Input.LeftClick(false)).build(), () -> {
    Sounds.success(player);
    selectedPlayer.connection.disconnect(Component.translatable("multiplayer.disconnect.kicked"));
    // player isn't here anymore, so close the menu
    player.closeContainer();
}));
```

Works well, but now say we wanted to let the operator give a reason. We can do this using `Menus#string`, one of the built-in string
input helpers:

```java
builder.addButton(2, Button.leftClick(Label.builder().item(Items.ANVIL)
        .name("Kick Player")
        .inputHint(new Input.LeftClick(false)).build(), () -> {
    Sounds.interact(player);
    Menus.string(player, Component.literal("Add a disconnect reason"), null, "Kicked by operator", CancellableCallback.of(reason -> {
        Sounds.success(player);
        selectedPlayer.connection.disconnect(Component.literal(reason));
        // player isn't here anymore, so close the menu
        player.closeContainer();
    }, () -> {
        // cancel the kicking
        Sounds.failure(player);
        open();
    }));
}));
```

Feature complete. It's mostly the same for banning people, but we may also want to add an expiry date. We can use another
provided input menu, `Menus#boundedInteger`:

```java
builder.addButton(3, Button.leftClick(Label.builder().item(Items.BARRIER)
        .name("Ban Player")
        .inputHint(new Input.LeftClick(false)).build(), () -> {
    Sounds.interact(player);
    Menus.string(player, Component.literal("Add a ban reason"), null, "Banned by operator", CancellableCallback.of(reason -> {

        Sounds.interact(player);
        // we can use the "additional" parameter to add a label in the menu for additional context
        var additional = Label.builder().name("A duration in hours")
                .hint("A duration of -1 means no expiration")
                .item(Items.PAPER)
                .build();
        Menus.boundedInteger(player, Component.literal("Add a duration"), additional, -1, -1, Integer.MAX_VALUE, CancellableCallback.of(duration -> {

            Sounds.success(player);
            // add the ban to the server
            var expiryDate = duration == -1 ? null : DateUtils.addHours(new Date(), duration);
            var banEntry = new UserBanListEntry(selectedPlayer.getGameProfile(), null, player.getGameProfile().getName(), expiryDate, reason);
            player.server.getPlayerList().getBans().add(banEntry);
            // remove the player
            selectedPlayer.connection.disconnect(Component.literal(reason));
            // player isn't here anymore, so close the menu
            player.closeContainer();
        }, () -> {
            // cancel the ban
            Sounds.failure(player);
        }));
    }, () -> {
        // cancel the ban
        Sounds.failure(player);
        open();
    }));
}));
```

Now, our operators can kick or ban players.

## 4. Switching Gamemodes

We could have a separate button for each game mode, but we can also use another helper built in: a Switch Button. This
lets us create a button that iterates over an enum:

```java
// create a mapping of gamemodes to labels
var labels = new HashMap<GameType, Label>();
labels.put(GameType.SURVIVAL, Label.item(Items.STONE_PICKAXE, Component.translatable("selectWorld.gameMode.survival")));
labels.put(GameType.CREATIVE, Label.item(Items.DIAMOND_BLOCK, Component.translatable("selectWorld.gameMode.creative")));
labels.put(GameType.ADVENTURE, Label.item(Items.GOLDEN_SWORD, Component.translatable("selectWorld.gameMode.adventure")));
labels.put(GameType.SPECTATOR, Label.item(Items.GLASS_BOTTLE, Component.translatable("selectWorld.gameMode.spectator")));

builder.addButton(4, SwitchButton.ofEnum(Component.literal("Select Gamemode").withStyle(Label.NORMAL), GameType.class, selectedPlayer.gameMode.getGameModeForPlayer(), labels, newMode -> {
    Sounds.interact(player);
    selectedPlayer.setGameMode(newMode);
    open();
}));
```

And it's done: we can change a player's game mode by left or right-clicking.

(you may notice that if you change your own game mode to spectator, you can't interact with the menu anymore - this is
a vanilla limitation).

## 5. Final Product

[[media/PlayerManagement2.png|alt=Final product, showing the selected player and options for kicking, banning and changing gamemode]]

```java
public class PlayerManagementExample implements ModInitializer {
    @Override
    public void onInitialize() {
        CommandRegistrationCallback.EVENT.register((dispatcher, registryAccess, environment) -> {
            dispatcher.register(
                    Commands.literal("playerManagement")
                            // make sure the player is an admin, and not a command block/server console
                            .requires(stack -> stack.hasPermission(Commands.LEVEL_ADMINS) && stack.isPlayer())
                            .executes(ctx -> {
                                openPlayerSelector(ctx.getSource().getPlayerOrException());
                                return 0;
                            }));
        });
    }

    public static void openPlayerSelector(ServerPlayer operator) {
        // create a list of options to show on the selection menu
        var options = new HashMap<Label, ServerPlayer>();
        for (var onlinePlayer : operator.server.getPlayerList().getPlayers())
            options.put(Label.playerHead(onlinePlayer).build(), onlinePlayer);

        // open the selection menu
        Menus.selector(operator, Component.literal("Player Management"), options, CancellableCallback.of(selectedPlayer -> {
            // open our management menu
            Sounds.interact(operator);
            new PlayerManagementMenu(operator, selectedPlayer).open();
        }, () -> {
            // close our menu
            Sounds.failure(operator);
            operator.closeContainer();
        }));
    }
}

public class PlayerManagementMenu extends Menu {
    private final ServerPlayer selectedPlayer;

    public PlayerManagementMenu(ServerPlayer player, ServerPlayer selectedPlayer) {
        super(player);
        this.selectedPlayer = selectedPlayer;
    }

    @Override
    public void open() {
        // Create our builder, we don't need a large menu
        var builder = MenuBuilder.make9x1(Component.literal(player.getGameProfile().getName()));

        builder.addButton(0, Button.display(Label.playerHead(selectedPlayer).build()));
        builder.addButton(1, Button.display(Labels.DIVIDER));

        // return to player selector
        builder.addButton(-1, Button.close(() -> {
            Sounds.failure(player);
            PlayerManagementExample.openPlayerSelector(player);
        }));

        builder.addButton(2, Button.leftClick(Label.builder().item(Items.ANVIL)
                .name("Kick Player")
                .inputHint(new Input.LeftClick(false)).build(), () -> {
            Sounds.interact(player);
            Menus.string(player, Component.literal("Add a kick reason"), null, "Kicked by operator", CancellableCallback.of(reason -> {
                Sounds.success(player);
                selectedPlayer.connection.disconnect(Component.literal(reason));
                // player isn't here anymore, so close the menu
                player.closeContainer();
            }, () -> {
                // cancel the kicking
                Sounds.failure(player);
                open();
            }));
        }));

        builder.addButton(3, Button.leftClick(Label.builder().item(Items.BARRIER)
                .name("Ban Player")
                .inputHint(new Input.LeftClick(false)).build(), () -> {
            Sounds.interact(player);
            Menus.string(player, Component.literal("Add a ban reason"), null, "Banned by operator", CancellableCallback.of(reason -> {

                Sounds.interact(player);
                // we can use the "additional" parameter to add a label in the menu for additional context
                var additional = Label.builder().name("A duration in hours")
                        .hint("A duration of -1 means no expiration")
                        .item(Items.PAPER)
                        .build();
                Menus.boundedInteger(player, Component.literal("Add a duration"), additional, -1, -1, Integer.MAX_VALUE, CancellableCallback.of(duration -> {

                    Sounds.success(player);
                    // add the ban to the server
                    var expiryDate = duration == -1 ? null : DateUtils.addHours(new Date(), duration);
                    var banEntry = new UserBanListEntry(selectedPlayer.getGameProfile(), null, player.getGameProfile().getName(), expiryDate, reason);
                    player.server.getPlayerList().getBans().add(banEntry);
                    // remove the player
                    selectedPlayer.connection.disconnect(Component.literal(reason));
                    // player isn't here anymore, so close the menu
                    player.closeContainer();
                }, () -> {
                    // cancel the ban
                    Sounds.failure(player);
                }));
            }, () -> {
                // cancel the ban
                Sounds.failure(player);
                open();
            }));
        }));

        var labels = new HashMap<GameType, Label>();
        labels.put(GameType.SURVIVAL, Label.item(Items.STONE_PICKAXE, Component.translatable("selectWorld.gameMode.survival")));
        labels.put(GameType.CREATIVE, Label.item(Items.DIAMOND_BLOCK, Component.translatable("selectWorld.gameMode.creative")));
        labels.put(GameType.ADVENTURE, Label.item(Items.GOLDEN_SWORD, Component.translatable("selectWorld.gameMode.adventure")));
        labels.put(GameType.SPECTATOR, Label.item(Items.GLASS_BOTTLE, Component.translatable("selectWorld.gameMode.spectator")));
        builder.addButton(4, SwitchButton.ofEnum(Component.literal("Select Gamemode").withStyle(Label.NORMAL), GameType.class, selectedPlayer.gameMode.getGameModeForPlayer(), labels, newMode -> {
            Sounds.interact(player);
            selectedPlayer.setGameMode(newMode);
            open();
        }));

        builder.open(player);
    }
}
```

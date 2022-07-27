It will be placed at plugin folder, and It is named config.yml

example
```.yml
#language
#Chinese: zh-CN
#English: en-WW
Language: en-WW

#Game related settings
Game:
  #The maximum number of each potion can be held at the same time, the minimum is 1, and the maximum is 64
  MaxMoveTools: 30
  #The number of corresponding potions to be given when eating the food of the reward potion, the minimum is 0, the maximum is 64
  ToolsPerFood: 5
  #The initial number of potions when starting the game, the minimum is 1, the maximum is 64
  InitialTools: 10

#Sound related settings
Sound:
  #Whether to play the sound of eating food
  PlayEatSound: true
  #Whether to play the sound of hitting wall
  PlayLossSound: true
  #Whether to play countdown sound
  PlayCountDownSound: true

#The following commands are global commands
#If there is a separate command for an arena, the global command will be overwritten; if there is no separate setting, the global command will be used
#If no command is required, enter [null]
#When executing the command, [player] will be automatically replaced with the player's name
#Don't use the give command and other commands that directly give the player items. At the end of the game, the player's inventory will be returned to the state before joining.
#If you need to give the player items, please use commands like mailboxes or give a chance to get a gift pack
#There are some examples below, you can refer to:
Command:
  GlobalWinCommand: [null]
# GlobalWinCommand: artitem send [player] SnakeWinGift
  GlobalLossCommand: [null]
# GlobalLossCommand: tell [player] gg lol
```
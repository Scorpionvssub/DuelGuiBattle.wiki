`Settings:
#Block commands from being used that aren't related to /duel ?
#Adviced is to leave this true so people don't use /warp shop or other ways to attempt to enter disallowed places.
#Those with permission: duel.command.override can still use commands.
  block-commands: true
#
#Below you can choose wether or not to use the gui for players to make their own match.
#
#If false stakes are not possible.
  use-gui: true
#
#
#=======================================================================================================================
#This section will be expanded as needed.
#
#stop-fights:
#There should be no reason to turn this to false.
#Use this option to allow overall battles basically disabling the plugin.
#This overrides all other settings when false.
#People can still do /duel and region + world are checked in similar fashion
#But any setting below will have no effect unless stated here otherwise.
  stop-fights: true
#stop-mob-player-damage: is used to either allow or disallow other non player's which means entities(skeleton zombie etc)
#to damage the player during a duel.
#Adviced is to leave this setting to false as to not create a god-mode like battle in which players can start a duel and not finish it.
#For example to mine inside a mineshaft or mine a spawner without taking any damage from the spawning mobs.
#For players they can only be damaged by the one they are in a duel with.
  stop-mob-player-damage: false
#
#stop-duel-on-death: is ignored when the player's duel partner kills the player himself.
#This function is used to determine wether or not the duel should be cancelled if a player dies from other sources
#Sources include: Mob -> Player Killing. Lava and falling amongst many others.
  stop-duel-on-death: true
#
#allow-mob-damage: is used to allow or disallow any mob to be killed by the player during a duel.
#Setting this to true will allow the duelling partners to kill skeletons trying to kill them
#while setting this to false and stop-mob-player-damage makes for a very hard duel.
  allow-mob-damage: true
#
#This section will be expanded as needed.
#=======================================================================================================================
#
#
#here you can specify in which area/region duels are not allowed.
#This will also prevent them from entering these regions during battles.
#Those with permission duel.region.all can still enter all regions.
#Those with duel.region.<name> can only enter specific regions
Regions:
- spawn
- shop
- market
#- __global__
#
#Here you can disable worlds completely
#Only list those that do not allow duels to take place whatsoever by this plugin.
#Any transports to these worlds through portals tp's etc(i.e by an admin using /tphere) will cancel the active duel.
Worlds:
- world_nether
- world_the_end
#- world
#
#
Gui:
#Special should only be used ones and shows a skull with info about the battle.
#The setup may be confusing but with a little patience you will figure it out.
#else you can always ask for help :)
#Available Custom item types:
#special - Returns a skull where name: is the owner of the skull.
  info:
    item: 'special'
    name: '%player%' #Optionally you can use %user% to display the match setter instead
    display: '&6Details' #Only valid here
    lore:
    - 'Pre-Fight information'
    - 'Challenging: %challenger%'
    - 'Stake Battle: %stake%'
    - 'Staked: %staked%'
    slot: 13
  safesetting:
    item: 'diamond_sword'
    name: '&bStake Setting'
    data: 0
    lore:
    - 'Click this slot to'
    - 'determine how much'
    - 'money you wanna invest'
    slot: 20
  stakesetting:
    item: 'paper'
    name: '&eItem Staker'
    data: 0
    glow: true
    lore:
    - '&4Currently unavailable'
    slot: 22
  ideas:
    item: 'name_tag'
    name: '&9Idea''s'
    data: 0
    glow: true
    lore:
    - 'Got duel idea''s?'
    - 'Let us know!'
    slot: 24
  ready:
    item: 'wool'
    data: 13
    name: '&2Ready'
    lore:
    - 'When ready click this'
    - 'Your opponent will need to accept first'
    slot: 38
  cancel:
    item: 'wool'
    data: 14
    name: '&4Cancel Duel'
    lore:
    - 'Click here to cancel'
    - 'the duel'
    slot: 42
#
AcceptGui:
  items:
    accept:
      material: 'wool'
      data: 13
      name: '&2Accept rules'
      slot: 2
      lore:
      - '&4Hitting this will also'
      - '&4start the fight!'
    info:
      material: 'sign'
      name: '&6Duel Info'
      slot: 4
      glow: true
      lore:
      - 'Rules of engagement'
      - 'Challenging: %challenger%'
      - 'Stake Battle: %stake%'
      - 'Staked: %staked%'
      - '&4You cannot alter these!'
    deny:
      material: 'wool'
      name: '&4Cancel Duel'
      data: 14
      slot: 6
      lore:
      - '&cClick here to deny'
      - '&cthis Battle'
#The gui to accept a battle consists of 3 items.
#1 to accept
#1 to deny
#1 to see the details
#There should be no reason to alter it but you can.
  6:
    action: 'deny'
  2:
    action: 'accept'

changeActions:
#This list corresponds to an action from a slot.
#Simply match the slots above for an action.
#Unspecified slots will simply not return.
#For instance, we want stakesetting in slot 20 to change the safety features for the fight
#First we specify the slot, followed by the action it has to perform.
  20:
    action: 'stake'
  38:
    action: 'readyup'
  42:
    action: 'cancel'`
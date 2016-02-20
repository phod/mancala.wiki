**Currently under discussion**

We want suitable abstractions to handle the following:

* The board state
* Enforcing game logic
* Player turns and actions
* Networking
* A.I.

***

# Proposed Architecture

## Overview
![](http://i.imgur.com/B2lge4X.jpg)

## BoardData
* Contains board state, i.e. Pieces in each hole
* Operations include removing and adding pieces on a **single** hole
* Is operated on, does not operations itself

## BoardController
* Receives requests to act on a particular hole
* Contains game rules, moving pieces appropriately
* Acts on BoardData instance

## BoardProxy
* Converts general TurnActions into BoardActions
* Players turn affects the BoardAction selected

### TurnAction
* The action that a player does on the UI
* There are only 6 holes available for user, so only 6 actions needed in UI
* GameController passes TurnAction and player information to BoardProxy
* Converted into BoardAction for operation on BoardData

### BoardAction
* The action to do on BoardData
* Player agnostic, is only told which hole to act on, 12 available instead of 6 in TurnAction

## GameController
* Enforces game rules
* Sends Events to UI/A.I/Network to act.
* Throws exceptions on player attempting to make a move inappropriately (turn or position)
* Handles knowing whose turn it is.
* In client-mode, the GameController requests additional data from server GameController 
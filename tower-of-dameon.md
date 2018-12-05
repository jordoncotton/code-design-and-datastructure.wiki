# Tower of Dameon

``Lodis, TK, Micheal, Jordon``

``s188044``

``Code Design and Data Structure``

``Prog101``

## Requirements Documentation

**1**. Description of Problem

**Name**: Tower of Dameon

**Problem statement**:

- Design a project with your team using bootstrap and what you've already learned from pass lessons.

**Problem Specification**:

- This assessment requires you to demonstrate your knowledge of various complex data structures and algorithms used within games and simulation industries by implementing and testing each technique.
- You will then take part in a play-testing session with your peers.  You are to design a set of tests for your peers to perform on your game to ensure it functions correctly.  You will gather feedback from your peers for your game while also testing your peers’ games to give them feedback.
- Your game project must be maintained within Version Control software, such as Git or Perforce.  The game must make use of loaded image assets and include graphical components, responding to input from various input devices (i.e., mouse and/or keyboard).

## 1.1 Input Information

-The input will be there stats as a sum up including the defense, health, accuracy, and strength.

## 1.3 Output Information

- The output will have a Hero and will go through different enemies called a ladder after the game ends the hero will be asked to play again. If hero chooses yes there old previous hero will be placed at the top of the ladder.

## 1.4 User Interface Information

- Source of Interaction would be to use "WASD" as the move controls when the hero is in the shop.  As for as the game when the hero will go to battle the user will use the mouse to choose there move and what they will do.

gif empty

## Design Documentation

### **2**. Information about the objects

#### *Class Information*

- **Name**: Hero

- **Description**: Takes in data for hero and data for the enemy.

- **Base Class**: Our base classes are the class Hero : public character, class shop, class enemy : public enemy, class character, class unorderList : public list<[h]>, class iterator, class nodeType, class list, and class game.

## Class Attributes

- **Name**: mHealth

-- **Description**: Allows the hero to have health has he battles through the ladder against different enemies and that hero can also have buy health upgrades.

- **Type**: int

- **Range of Acceptable Values**: int values

- **Name**: mStrength

-- **Description**: Allows the Hero to have the ability to do damage against the enemy.  Strength can also be bought.

- **Type**: int

- **Range of Acceptable Values**: int values

- **Name**: mName

-- **Description**: The Heros name

- **Type**: const char

- **Range of Acceptable Values**: char Values

## Class Operations

- **Prototype**:

- **Description**:

- **Pre-conditions**:

- **Post-conditions**:

- **Visibility**:

- **Name**:

-- **Description**:

- **Base Class**:

## Class Attribute

- **Name**:

-- **Description**:

- **Type**:

- **Range of Acceptable Values**:

- **Name**:

-- **Description**:

- **Type**:

- **Range of Acceptable Values**:

**File**: Continue.h

    Description: Continue is a class that contains a switch statement used for the hero to go to different parts of the game such as the shop and battle.

   **Attributes**
       Name: choicestate
            Description: Used to switch the user into different game states such as the shop, battle,end, or start.
            Type: enum
            Visibility: Public
       Name: continueStage
            Description: Stores the texture of the continue background.
            Type: Texture*
            Visibility: Public

   **Operations**:

       Name: draw
            Description: Used to draw text and sprites to the screen.
            Arguments: Renderer2D,int,Font*,Hero*
            Type: void
            Visibility: Public
       Name: drawtext
            Description: Used to draw text to the screen.
            Arguments: Renderer2D,int,Font*,Hero*
            Type: void
            Visibility: Public
       Name: subtractGold
            Description: subtracts gold from the player if they have enough to continue after dying.
            Arguments: Hero*
            Type: bool
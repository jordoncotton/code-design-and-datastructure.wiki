# Binary Tree

``Jordon Cotton``

``s188044``

``Code Design and Data Structure``

``prog 101``

## *I. Requirements Documentation*

**1**. Description of problem

**Name**. Binary Tree

**Problem statement**:

- For this exercise you must create a binary tree class, plus a small application to test your implementation.

**Problem Specification**:

```cpp

- The tutorial for the session on Binary Trees walks through the creation of a Linked Binary Tree class (in which pointers are used to store the left and right branches).

- For this assessable task you may either complete the Linked Binary Tree class that you started in this tutorial or create an Arrayed Binary Tree (which is also briefly mentioned in this tutorial).

- Your Binary Tree class must include functions for inserting a new value, finding a value, and removing a value from the tree.

- The Binary Tree class should be contained in its own source files (i.e., it is not appropriate to write your entire program within main.cpp)

- You will also need to create a program to visualize and test your binary tree. The program must allow the user to insert and remove values from the tree, and display all values in the tree.

- You are free to incorporate other elements or add additional features as you see fit.

```

## *1.1 Input Information*

- N/A

## *1.3 Output Information*

  ```cpp

- The only source interaction the user needs is to remove, insert and find. When user inserts it doesn't continue to insert a number.  It stops at inserting a circle and when user tries to remove it throws a expeception error in TreeNode.h on ****bool hasLeft() {return (m_left != nullptr); }**** Also when trying to  add a node then then add the number of that node inside the circle the program freezes and have to force close the program.

```

## *1.4 User Interface Information*

![User Interface gif](https://media.giphy.com/media/2aGOCTlqIiwKYQmWW3/giphy.gif)

![User Interface gif](https://media.giphy.com/media/kEoZJnNWA6fellcYZU/giphy.gif)

## *Design Documentation*

### **1**. System Architecture Description

![alt text](https://i.imgur.com/QwSOddy.gif)

### **2**. Information about the objects

#### *Class Information*

- **Name**: ``startup``

- **Description**: calls startup on the system font and 2dRenderer for bootstrap.

- **Type**: ``virtual bool``

## Class Attributes

- **Name**: ``shutdown``

- **Description**: Allows the system to shutdown after font function isn't being used anymore.

- **Type**: ``virtual void``
  
```c++

- Name: update(float deltaTime)

- Description: Calls update on adding or equal to deltaTime.

- Type: virtual void

```

- **Name**: ``draw``

- **Description**: Update would also be called on draw too and then it will go into clearscreen then beginnning and ending the 2dRenderer.

- **Type**: ``virtual void``

## Class Operations

- **Prototype**: ``isEmpty``

- **Description**: isEmpty calls an if statement to set the root to nullptr and return true or false, if nothing is in the tree.

- **Pre-conditions**: Emptying the nodes.

- **Post-conditions**: nothing will be in the circle(number) it will either return as that or with something there.

- **Visibility**: ``public``
  
```c++

- Prototype: insert(int a_nValue)

- Description: insert allows things to be set to each other of currentNode and set right and left to nullptr. This will allow the currentNode to get its left and right so when you insert you either will set a negative to the left and a positive to the right.

- Pre-conditions: inserting nodes intp a current place.

- Post-conditions: insert a node to connect to another node.

- Visibility: public

```

- **Prototype**: ``remove(int a_nValue)``

- **Description**: remove comes in when a parentNode thats connected to a third or fourth currentNode it will allow you to insert that number past a certain currentNode and remove it.

- **Pre-conditions**: removing nodes from there curent place.

- **Post-conditions**: taking the node from one spot and putting it in another if wanting to remove.

- **Visibility**: ``public``
  
```c++

- Prototype: draw(aie::Renderer2D* renderer, TreeNode* slelected = nullptr)

- Description: draw is the function to set the sizes for the renderer.

- Pre-conditions: size

- Post-conditions: renderer

- Visibility: public

```

- **Prototype**: ``findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent)``

- **Description**: Allows to make a draw on current to root and have to current get right or left and then search and return current or parentNode.

- **Pre-conditions**: draw current node  from root.

- **Post-conditions**: find the parents node and current.

- **Visibility**: ``private``
  
```c++

- Prototype: draw(aie::Renderer2D* renderer, TreeNode*, int x, int y, int horizontalSpacing, TreeNode*selected = nullptr)

- Description: This draw sets the colour of the renderer and the lines from one node to the next.  Also for coordinates of line spacing and where they should be seen on the debug.

- Pre-conditions: finds where the node shoould be placed.

- Post-conditions: coordinates for the nodes placement.

- Visibility: private

```

```c++

- Prototype: hasLeft { return (m_left != nullptr); }

- Description: Lets the system know that a node has a left set and will return left thats not equal to nullptr.

- Pre-conditions: checks to see if theres a left.

- Post-Conditions: no left it will return m_left and will not be equal to nullptr.

- Visibility: public

```

- **Prototype**: ``hasRight { return (m_right != nullptr); }``

- **Description**:Lets the system know that a node has a right set and will return right thats not equal to nullptr.

- **Pre-conditions**: checks to see if theres a right.

- **Post-Conditions**: no right it will return m_right and will not be equal to nullptr.

- **Visibility**: ``public``

```c++

- Prototype: getData {return m_value; }

- Description: Gets data from the left and right then returns it to the value.

- Pre-conditions: Gets the data from finding the data.

- Post-Conditions: values data

- Visibility: public

```

- **Prototype**: ``setData(int value) { m_value = value; }``

- **Description**: Sets data from the left and right then m_value is equal to the value.

- **Pre-conditions**: Gets data to set it to left and right.

- **Post-Conditions**: Sets the data of the value when finding the nodes.

- **Visibility**: ``public``

```c++

- Prototype: setLeft(TreeNode* node) {m_left = node; }

- Description: Sets data from the left and right then uses TreeNode as a pointer to node and m_left to set it assigned to node.

- Pre-conditions: Sets left to get left

- Post-Conditions: Node set to another node to then remove or add to that node.

- Visibility: public

```

- **Prototype**: ``setRight(TreeNode* node) {m_right = node; }``

- **Description**: Sets data from the right and right then uses TreeNode as a pointer to node and m_right to set it assigned to node.

- **Pre-conditions**: sets right to get right

- **Post-Conditions**: node set to another node to then remove or add to that node.

- **Visibility**: ``public``

```c++

- Prototype: draw

- Description: Uses to draw the coordinates for the renderer.

- Pre-conditions: coordinates

- Post-Conditions: renderer

- Visibility:public

```

- **Prototype**: ``m_value``

- **Description**: Could also be a pointer to another object.

- **Pre-conditions**: pointer

- **Post-Conditions**: another object

- **Visibility**: ``private``
  
```

```

**Application2D.cpp**

```c++

#include "Application2D.h"
#include "Texture.h"
#include "Font.h"
#include "Input.h"
#include "TreeNode.h"
#include "BinaryTree.h"
#include "CDDSBinaryTreeApp.h"

CDDS_BinaryTreesApp::CDDS_BinaryTreesApp()
{

}

CDDS_BinaryTreesApp::~CDDS_BinaryTreesApp()
{

}

aie::Font* g_systemFont = nullptr;

bool CDDS_BinaryTreesApp::startup()
{
	m_2dRenderer = new aie::Renderer2D();
	g_systemFont = new aie::Font("./font/consolas.ttf", 32);
	return true;
}

void CDDS_BinaryTreesApp::update(float deltaTime)
{
	m_timer += deltaTime;

	// input example
	aie::Input* input = aie::Input::getInstance();

	static int value = 0;
	ImGui::InputInt("Value", &value);

	if (ImGui::Button("Insert", ImVec2(50, 0)))
	{
		m_binaryTree.insert(value);
		m_selectedNode = m_binaryTree.find(value);
	}

	if (ImGui::Button("Remove", ImVec2(50, 0)))
	{
		m_binaryTree.remove(value);
	}

	if (ImGui::Button("Find", ImVec2(50, 0)))
	{
		m_selectedNode = m_binaryTree.find(value);
	}

	//exit the application
	if (input->isKeyDown(aie::INPUT_KEY_ESCAPE))
	{
		quit();
	}
}

void CDDS_BinaryTreesApp::draw()
{
	//wipe the screen to the background colour
	clearScreen();

	//begin drawing sprites
	m_2dRenderer->begin();

	//draw your stuff here!
	m_binaryTree.draw(m_2dRenderer, m_selectedNode);

	//output some text
	m_2dRenderer->drawText(g_systemFont, "Press ESC to quit", 0, 0);

	//done drawing sprites
	m_2dRenderer->end();
}

```

**Application.h**

```c++

#pragma once

#include "Application.h"
#include "Renderer2D.h"

class Application2D : public aie::Application 
{

public:

	Application2D();
	virtual ~Application2D();

	virtual bool startup();
	virtual void shutdown();

	virtual void update(float deltaTime);
	virtual void draw();

protected:

	aie::Renderer2D*	m_2dRenderer;
	aie::Texture*		m_texture;
	aie::Texture*		m_shipTexture;
	aie::Font*			m_font;

	float m_cameraX, m_cameraY;
	float m_timer;
};

```

**BinaryTree.cpp**

```c++

#include "BinaryTree.h"


BinaryTree::BinaryTree()
{
	m_pRoot = nullptr;
}

BinaryTree::~BinaryTree()
{
}

bool BinaryTree::isEmpty() const
{
	if (m_pRoot == nullptr)
	{
		return true;
	}
	return false;
}

void BinaryTree::insert(int a_nValue)  
{
	if (isEmpty())
	{
		m_pRoot = new TreeNode(a_nValue);
		m_pRoot->setLeft(nullptr);
		m_pRoot->setRight(nullptr);
		return;
	}
	TreeNode* currentNode;
	TreeNode* parentNode;
	currentNode = m_pRoot;
	parentNode = m_pRoot;

	while (currentNode != nullptr)
	{
		if (a_nValue < currentNode->getData())
		{
			currentNode->getLeft();
			continue;
		}
		if (a_nValue > currentNode->getData())
		{
			currentNode->getRight();
			continue;
		}
		if (a_nValue == currentNode->getData())
		{
			break;
		}
	}
	if (a_nValue < parentNode->getData())
	{
		currentNode = currentNode->getLeft();
	}
	else
	{
		currentNode = currentNode->getRight();
	}
}

void BinaryTree::remove(int a_nValue)
{
	//created two nodes that are set to the root
	TreeNode* currentNode = m_pRoot;
	TreeNode* parentNode = m_pRoot;

		//created two nodes pointers that are set to the nodes we just created
		TreeNode** ptrCurrentNode = &currentNode;
		TreeNode** ptrParentNode = &parentNode;

		//checks to see if the node you are finding exist
		if (findNode(a_nValue, ptrCurrentNode, ptrParentNode))
		{
			//checks if the current node has a right node
			if (currentNode->hasRight())
			{
				//creates two Iterating nodes set to the node pointers
				TreeNode* IterCurrent = (*ptrCurrentNode);
				TreeNode* IterParent = (*ptrParentNode);
			}
			//checks of the Iterating currents node has right node
			if (currentNode->hasRight())
			{
				//points Iterator currents node to its right
				//while making Iterator parents node point to Iterator currents node
				parentNode = currentNode;
				currentNode = currentNode->getRight();
			}
			//runs while the Iterator currents node has left node 
			while (currentNode ->hasLeft())
			{
				//points Iterator currents node to its left
				//while making Iterator parents node point to Iterator currents node
				parentNode = currentNode;
				currentNode = currentNode->getLeft();
			}

			//sets the current nodes data to the iterating currents node data
			currentNode->setData(currentNode->getData());

			//checks if the Iterating parents nodes left eqauls the Iterator currents node
			if (parentNode->getLeft() == currentNode)
			{
			//sets Iterator parents left node is set to Iterator currents right node 
			parentNode->setLeft(currentNode->getRight());
			}

			//checks if the Iterating parents nodes right eqauls the Iterator currents node
			else if (parentNode->getRight() == currentNode)
			{
				//sets Iterator parents right node is set to Iterator currents right node 
				parentNode->setRight(currentNode->getRight());
			}
			delete currentNode;
		}

	else
	{
		//checks if the parents nodes left eqauls the currents node
		if (parentNode->getLeft() == currentNode)
		{
			//sets parents left node is set to currents right node 
			parentNode->setLeft(currentNode->getLeft());
		}

		//checks if the parents nodes right eqauls the currents node
		else if (parentNode->getRight() == currentNode)
		{
			//sets parents right node is set to currents right node 
			parentNode->setRight(currentNode->getLeft());
		}

		//checks if the root equals the currents node
		else if (m_pRoot == currentNode)
		{
			//sets the root to the current nodes left
			m_pRoot = currentNode->getLeft();
		}
		delete currentNode;
	}
}

TreeNode* BinaryTree::find(int a_nValue)
{
	if (isEmpty())
	{
		m_pRoot->setData(a_nValue);
	}
	TreeNode* currentNode;
	TreeNode* parentNode;
	currentNode = m_pRoot;
	parentNode = m_pRoot;

	while (currentNode != nullptr)
	{
		if (a_nValue < currentNode->getData())
		{
			currentNode->getLeft();
			continue;
		}
		if (a_nValue > currentNode->getData())
		{
			currentNode->getRight();
			continue;
		}
		if (a_nValue == currentNode->getData())
		{
			break;
		}
	}
	if (a_nValue < parentNode->getData())
	{
		currentNode = currentNode->getLeft();
	}
	else
	{
		currentNode = currentNode->getRight();
	}

	return nullptr;
}

void BinaryTree::draw(aie::Renderer2D* renderer, TreeNode* selected)
{
	draw(renderer, m_pRoot, 640, 680, 640, selected);
}

bool BinaryTree::findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent)
{
	TreeNode* currentNode = m_pRoot;

	while (currentNode != nullptr)
	{
		if (a_nSearchValue == currentNode->getData())
		{
			return currentNode;
			return ppOutParent;
		}
		else if (a_nSearchValue < currentNode->getData())
		{
			currentNode = currentNode->getLeft();
		}
		else
		{
			currentNode = currentNode->getRight();
		}
	}
	return false;
}

void BinaryTree::draw(aie::Renderer2D* renderer, TreeNode* pNode, int x, int y, int horizontalSpacing, TreeNode* selected)
{
	horizontalSpacing /= 2;

	if (pNode)
	{
		if (pNode->hasLeft())
		{
			renderer->setRenderColour(1, 0, 0);
			renderer->drawLine(x, y, x - horizontalSpacing, y - 80);
			draw(renderer, pNode->getLeft(), x - horizontalSpacing, y - 80, horizontalSpacing, selected);
		}
		if (pNode->hasRight())
		{
			renderer->setRenderColour(1, 0, 0);
			renderer->drawLine(x, y, x + horizontalSpacing, y - 80);
			draw(renderer, pNode->getRight(), x + horizontalSpacing, y - 80, horizontalSpacing, selected);
		}
		pNode->draw(renderer, x, y, false, (selected == pNode));
	}
}

```

**BinaryTree.h**

```c++

#pragma once
#include "BinaryTree.h"
#include "TreeNode.h"

class BinaryTree
{
	struct Node;
public:
	BinaryTree();
	~BinaryTree();

	bool isEmpty() const;
	void insert(int a_nValue);
	void remove(int a_nValue);
	TreeNode* find(int a_nValue);
	void draw(aie::Renderer2D* renderer, TreeNode* selected = nullptr);

private:
	//Find the node with the specified value.
	bool findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent);
	void draw(aie::Renderer2D* renderer, TreeNode*, int x, int y, int horizontalSpacing, TreeNode* selected = nullptr);

	//The root node of the tree
	TreeNode* m_pRoot;
};

```

**CDDS_BinaryTreeApp.cpp**

```c++

void CDDS_BinaryTreesApp::shutdown()
{
	delete m_2dRenderer;
}

Application2D::Application2D()
{

}

Application2D::~Application2D()
{
}

bool Application2D::startup()
{
	return false;
}

void Application2D::shutdown()
{
}

void Application2D::update(float deltaTime)
{
}

void Application2D::draw()
{
}

```

**CDDS_BinaryTreeApp.h**

```c++

#pragma once

#include "Application.h"
#include "Renderer2D.h"
#include "BinaryTree.h"
#include <Input.h>
#include <imgui.h>
#include <Font.h>

class CDDS_BinaryTreesApp : public aie::Application 
{

public:

	CDDS_BinaryTreesApp();
	virtual ~CDDS_BinaryTreesApp();

	virtual bool startup();
	virtual void shutdown();

	virtual void update(float deltaTime);
	virtual void draw();

protected:

	aie::Renderer2D*	m_2dRenderer;
	BinaryTree m_binaryTree;
	TreeNode* m_selectedNode;

	float m_cameraX, m_cameraY;
	float m_timer;
};

```

**TreeNode.cpp**

```c++

#include "Application2D.h"
#include "TreeNode.h"
#include <iostream>

extern aie::Font* g_systemFont;

TreeNode::TreeNode(int value)
{
	m_value = value;
	m_left = nullptr;
	m_right = nullptr;
}

TreeNode::~TreeNode()
{

}

void TreeNode::draw(aie::Renderer2D *renderer, int x, int y, aie::Font* g_systemFont, bool selected)
{
	static char buffer[10];

	sprintf_s(buffer, "%d", m_value);

	renderer->setRenderColour(1, 1, 0);
	renderer->drawCircle(x, y, 30);

	if (selected == true)
	{
		renderer->setRenderColour(.5, .5, 0);
	}
	else
	{
		renderer->setRenderColour(0, 0, 0);
		renderer->drawCircle(x, y, 28);

		renderer->setRenderColour(1, 1, 1);
		renderer->drawText(g_systemFont, buffer, x - 12, y - 10);
	}
}

```

**TreeNode.h**

```c++

#pragma once
#include "TreeNode.h"
#include "Application2D.h"

class TreeNode
{
public:
	TreeNode(int value);
	~TreeNode();

	bool hasLeft() { return (m_left != nullptr); }
	bool hasRight() { return (m_right != nullptr); }

	int getData() { return m_value; }
	TreeNode* getLeft() { return m_left; }
	TreeNode* getRight() { return m_right; }

	void setData(int value) { m_value = value; }
	void setLeft(TreeNode* node) { m_left = node; }
	void setRight(TreeNode* node) { m_right = node; }

	void draw(aie::Renderer2D*, int x, int y, aie::Font* g_systemFont, bool selected = false);

private:
	//this could also be a pointer to another object if you like
	int m_value;

	//node's children
	TreeNode* m_left;
	TreeNode* m_right;
};

```

**main.cpp**

```c++

#include "Application2D.h"
#include "CDDSBinaryTreeApp.h"

int main() 
{
	
	// allocation
	auto app = new CDDS_BinaryTreesApp();

	// initialise and loop
	app->run("AIE", 1280, 720, false);

	// deallocation
	delete app;

	return 0;
}

```
## Tree Anatomy
> I think that I shall never see	 
> A poem lovely as a tree.	 
> A tree whose hungry mouth is prest	 
> Against the earth's sweet flowing breast; 
> A tree that looks at God all day,	
> And lifts her leafy arms to pray; 
> A tree that may in summer wear	 
> A nest of robins in her hair; 
> Upon whose bosom snow has lain; 
> Who intimately lives with rain.	 
> Poems are made by fools like me,	 
> But only God can make a tree. 
>
> _-Joyce Kilmer_

* Root - the top node, the tree's beginning

* Left and Right child - the split from the root, left and right

* Edge - (I need to ask on this) a link between 2 nodes, the branch

* Leaf - a node w/out kids, the terminus of the tree--root to leaf

* Height - how many branches deep a tree is from the root to the highest leaf


## How to climb a tree... like a programmer

### A. Depth First
This means climbing the height of the tree. We can go about this at least three ways: start at the root and climb each side root to leaf; start on one side, back to the root, and hit the other; or start at the leaves and work in to the root. In other words: 
1. **Preorder** Root, Left, Right

2. **Inorder** Left, Root, Right

3. **Postorder** Left, Right, Root

WAT? 

Picture:
![cf tree](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/depthTraversal.PNG)

PRE: a-b-d-e-c-f

IN: d-b-e-a-f-c

POST: d-e-b-f-c-a

### 2. Breadth First


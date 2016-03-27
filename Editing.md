# Editing

## General Guidelines

1. Edit only what you need to.

2. Remove unnecessary syntax.

3. Follow standardized conventions.

## Process

### Systems

For editing systems, everything occurs in `.txt` files. These are individualized files for each specific entity, property, and state. Controllers do not need one because it is just a class function. Everything else besides controllers used in the game is initialized in this method. Therefore, the `.txt` files are of utmost importance. Following syntax formatting and process creation is necessary.

#### Formatting

Naming: There is a general format of systemNameIdName. For example, an entity with an id of Box (Ids should be capitalized, one word, with CamelCase) would be entityBox. It is a simple format.

Contents: There is a general format of contents too. It is:

    id ;

    contents ;

The ';' act as a signal character. That is why there is the space between the last data word and the ';'. The program reads in the files as strings, so it looks for a lone ';' string. That tells it to move to the next line and do another process with the data. Also, each file name has to go into the file `file.txt`. Otherwise, it cannot be located.

For specifics, Here are the specified formatting for each system.

Properties:

    id ;

    type ;

    value value ;

There can be an unlimited number of values, but only one row.


Entities:

    id ;

    propertyId ;

    propertyId value value ;

There can be an unlimited amount of properties. Here I just used two in order to show the two options. The first propertyId is what is called linking. It links a property to the entity and uses the data put in the property initialization. It is also the method to how multiple entities use the same properties. The second is a cloning method. It takes the existing property and duplicates it, clears the data and pushes back the new data.


States:

    id ;

    idNumber ;

This is all that is included in the states. The way to change what a state has in it is to change a state flag property. It flags which states to be included in for each entity. The idNumber is a number which corresponds with game flow. It makes state transversing easier. The id is helpful when moving out of game flow.

---

#### Handling

Besides the `.txt` files, the data in the text files have to be able to be handled in proper manners. Otherwise, *bad stuff will happen*. This is because error handleing is nonexistent in this area. Just do it right! So, how to do it right: changes happen in `StateLoading`, `StateReInit` and the class it is , for these are the ones that handle the `.txt` files. In each of them you will find a switch statement for the specific systems. Here is what is in these specifically:

Properties:

There are two if/else statements in the states which handles the typing. One is in the properties part of the switch statement. The other is a part of property handleing in the entity branch. These need to be checked for compatibility. Additionally, the class `Property` needs to be checked for compatibility.

Entities:

Nothing of interest.

States:

Nothing of interest.

---

#### Process Creation

To explain how this method works, here is an example: I want to make a box. To do this, I am going to make an entity for the box. Here is the basic file:

    entityBox.txt

    Box ;

There are no properties associated with it, but of course, this is not a box yet. It needs a height, width, and depth. So, I have two options: inline or separate file. If I do inline, a basic file will have to be created for the property, since the type is not included in the inline format. If I do a separate `.txt` file for the property, there is no need for the basic file refered in the inline format. The separate `.txt` file becomes that basic file. I have decided to use the separate file format. Here is my height property file:

    propertyHeight.txt

    Height ;

    int ;

    5 ;

This box now has a height of 5 units. If I did this for the others, All I would have to do is copy "Width" and "Depth" for "Height" and change the value after `int ;`.

Then, in `entityBox.txt`, I would do this to give the box that property:

    entityBox.txt

    Box ;

    Height;

If I chose to use the inline format, this is how the basic file would look:

    propertyHeight.txt

    Height ;

    int ;

    0 ;

Then, in `entityBox.txt`, I would do this:

    entityBox.txt

    Box ;

    Height 5 ;

Here is the beauty of this system. There is another method to approach this problem. Instead of three separate properties for height, width, and depth, one property called dimensions could be used for all three. Here is what its property file would look like:

    propertyDimensions.txt

    Dimensions ;

    int ;

    5 4 3;

Another thing is that `5 4 3` can be in the order of height, width, and depth; width, height, and depth; or height, depth, and width. The meaning is determined by the user. That is how to use the system in a basic understanding. A more complicated version is entities as properties, but it is the same idea. I think you can figure out how to do it: just change the type, decide what to include, and link the properties. The same process, but on a higher level.

## Usage Conventions

It is important to have everything link up. C++ is a case sensitive language, so it is important to be consisitant. Ultimately, it does not matter how you capitalize characters, but I recommend doing a Capital First Letter and camelCase after that for ids. This is important especially with linking properties to entities. If there is a linkage error, I have no clue what it will do.
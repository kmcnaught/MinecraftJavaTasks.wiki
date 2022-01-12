This task does not take place in Minecraft, it is a small self-contained project to tackle specific learning outcomes.

In this task you will practise:
- navigating Eclipse code with new shortcuts
- using `static` (or not) with class variables
- using `static` (or not) with class methods

Later we can modify this code to practise more concepts, such as data structures and algorithms. 

# Setup 
- Update the Optikey Coder keyboards with the keyboards here: 
[keyboard_update_02_eggs.zip](files/keyboard_update_02_eggs.zip)
- Download the code folder and import into eclipse (you may wish to start a new workspace or import into an existing project, but best not to use the Minecraft workspace):  
[code_02_eggs.zip](files/code_02_eggs.zip)
- Open `Program.java` in Eclipse - this contains our `main` method
- You will use the new navigation shortcuts in Optikey Coder - you get to these via the 🗺️ map key

# Tasks
## A - Explore existing code
Your first task is to navigate and read my code to figure out the class hierarchy. For this task you should use the specific shortcut keys requested to learn new ways to navigate (these skills will be particularly helpful in larger projects such as `MinecraftByExample`)

1. Put a breakpoint near the start of the `main` method and step through line-by-line with the debugger. Look at the console messages to see the output. Run through the whole program until it is complete.
2. Let's take a look at the class hierarchy for our eggs, starting from where they are instantiated in the `main` function. Select the word `ChickenEgg` on line 20 (place the cursor anywhere in the word)
3. Use the **"Declaration"** key to open `ChickenEgg.java` automatically and jump straight to the constructor definition. 
4. Now select `Egg` from `extends Egg` and use **"Declaration"** again to see the base class definition.
5. This is an `abstract` class. What does that mean in this situation? What does it prevent you from doing?
6. Take a look at the `numberOfUnhatchedEggs` variable. What do you think this is doing? The variable is `static` - why?
7. Keep pressing the **"back"** arrow in the navigation keyboard until you get back to the `main` function in `Program.java`

## B - Modifying the code
1. Currently there is a coin toss to decide whether an egg is hatched. Change this so all eggs are hatched instead. Check the console output again.
2. Why is there still an unhatched egg afterward? Step into each of the `egg[i].hatch()` calls to find out, looking at the value of `numberOfUnhatchedEggs` each time.

## C - Understanding `static` variables
1. What happens if you remove the `static` modifier from `numberOfUnhatchedEggs`? Does this make sense to you? 
   - Put `static` back in afterward.
2. What do you think would happen if you made the egg's `colour` variable `static`? Write down your prediction and then try it out. Look carefully at the console output as you run through the program again. 
   - Remove `static` afterward. 

## D - more navigation practise - and a bug!
(use the specified shortcut keys to do this)
1. Uncomment the last chunk of code. Run through the program. Something is broken with `numberOfUnhatchedEggs` !
2. To investigate, we will look in the `Egg` class. Use the **"Open type"** key and type "Egg" to open the file (this may seem like a lot of effort here but will be invaluable in a big Minecraft project)
3. In `Egg.java`, select the `numberOfUnhatchedEggs` variable (place the cursor anywhere in the variable name). Press `References` on the navigation keyboard to find all the places in the project where the variable is referenced. Look in the Eclipse "Search" window - you may need to expand the hierarchy, then double click any of the references to jump right there. Where is the bug?

![references shown in search window](images/eclipse_search_references.PNG)
![screenshot showing EmojiEntity.java file in project hierarchy](images/emoji_entity_file.PNG)

3. Fix the bug by removing the line of code where this is set to `-999` 
4. Do you think it's weird that an unrelated utility function could change the `numberOfUnhatchedEggs`? What could have been done differently in the `Egg` class definition to prevent this? Make this change if you can. 

## E - More `static` usage
1. The `UtilityFunctions` class only contains `static` methods. Why is this?
2. Remove the `static` modifier on `SayHello`. This will create a compile error in `Program.java`. Can you change the code so you can still call the `SayHello()` function? Which version do you think is better?



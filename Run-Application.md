# How to run application:

1. Download windows executable file [here](https://github.com/vascoreves44818/PS_G35_2021/releases/tag/1.0.0).

2. Install executable file and follow instructions.

The application is now ready to use. More instructions on how to use application [here](#How-to-use-application).

Instructions on how to generate new installation files for your OS can be found [here](#Generate-new-installation-files).

# Generate new installation files

1. Clone or download the repository to your machine.  

In the [app](https://github.com/vascoreves44818/PS_G35_2021/tree/main/app) folder:

2. Run command **npm install** to install all dependencies.
3. Run command **npm run build**

The executable will be available in the build folder.

# How to use application

When oppening the app, on the side menu we can see 3 different types of inputs.

The first you can insert a tree information directly in newick or nexus and visualize only the tree.

Clicking the button 'New dataset' we can create a new dataset by inserting the name and 3 input files:

. Tree file (.txt)

. Profile Data File (.txt / .tab)

. Isolate Data File (.txt / .tab)

Test files can be found [here](https://github.com/vascoreves44818/PS_G35_2021/tree/main/Docs).

When visualizing a dataset, if you press the button 'save' a JSON file with the graphic information will download to your computer.

In the third input you can insert this JSON file and visualize the graphic from where you previously left.


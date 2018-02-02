The goal of this example is the assembly shown below: a two digit mechnical counter, ready to be 3D-printed.

![InsightCAE ISCAD Counter exploded](iscad_counter_exploded.png) 

For a more detailed description of the principle, e.g. have a look here: [http://woodgears.ca/counter/](http://woodgears.ca/counter/) .

## The Components

We will start by creating models of the components of the mechanism. Then we will combine them into an assembly and add the housing on the assembly level.

### Trigger Gear

Create a new model by right-clicking in the file tree view on the left of the main window and select "Create new file...". Enter the name "trigger_gear.iscad".
A new tab for the just created model will open and we can enter the model script in the editor widget right of the 3D display widget.

The first entries are the definitions of some parameters that are need later in expressions. All ISCAD statements end with a semicolon ";". Like in an interpreter language, symbols are created through assignments. The type of each symbol is recognized from the right hand expression. A comment is everything from a hash symbol "#" until the line end or everything enclosed by the C-style comment symbols "/\*" and "\*/".
If an assignment is made with "?=" instead of "=", its RHS value can be overriden by some other script which loads the current script through the "loadmodel" command (This will be used later in this example).

	modul ?= 1; 	# gear module
	t ?= 3; 		# gear thickness
	dw ?= 2;		# shaft hole diameter
	tovl ?= 1.5;	# depth of the recess

	sg1=SpurGear(modul, 20, t);
	sg_ang=2*M_PI/20;

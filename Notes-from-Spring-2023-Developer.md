My name is Pete, and I worked on Furious Atoms from January to April in 2023. These are my notes from that time, including tips for new developers and suggestions for features or fixes. 

Last master commit before I joined the team: 
`git checkout a2efbc1ac537b8be12e251eefca8a83370c10725`


<h4>To start developing:</h4>
<ul>
    <li>Download the development version of FURY. Check with the team to know what commit this is on.</li>
    <li>Install everything from requirements.txt</li>
    <li>Run `python ./bin/furious-atoms` to start the program. You can add a file path at the end of this to launch the program with a structure. </li>
    <li>Consider downloading Ovito and/or VMD to see how competitor software works</li>
</ul>

<h4>What I worked on:</h4>
<ul>
    <li>Parsing & saving of 4 file formats: PDB, LAMMPS, GROMACS, and XYZ.</li>
    <li>Drag & drop files to load them in</li>
    <li>Load in files remotely</li>
    <li>Element lookup</li>
    <li>Profiling with line_profiler</li>
    <li>Test cases for parsing, saving, element lookup </li>
    <li>Validation to prevent very long bonds or out-of-index bonds from appearing.</li>
    <li>Revision of all pre-built structures (graphyne, graphene, nanotube, nanorope, multi-wall nanotube, and fullerenes) to remove MDAnalysis.</li>
    <li>Support for saving structures with deleted bond/atoms</li>
    <li>Command-line arguments to launch the program with a structure.</li>
</ul>

<hr/>
<h3>Ideas for future features & improvements:</h3>
<ol>
    <li>Implement the ability for users to select which column in their file has which type of information. For example: Did you mean "atom type" in column 1?</li>
    <li>Allow undos and redos. This can be done with the Command Pattern, which is a way to create objects that record everything changed by one user's action. Each object, or command, has a method to execute() (or redo) the action as well as undo() the action. All of the commands are pushed onto a stack for undoing actions. </li>
    <li>
	The Command Pattern can also be used to run actions without needing to click on the UI. 
	<ul>
	    <li>For example, if the user types "Create nanostructure" in the Help menu, it should search through the features and return "Create graphyne" as one of the options. When clicked, this would run the OpenGraphyneMenu object's execute() method, which would ultimately open the popup window that the user wants. </li>
	    <li>Similarly, a user could write "Delete atoms" in the Help menu, and it would run the right command.</li>
	</ul>
	</li>
    <li>Consider multithreading (e.g. for file reading)</li>
    <li>Add an option for higher bond resolution</li>
    <li>Support languages besides English</li>
    <li>Ability to select multiple bonds & atoms at once</li>
    <li>Ability to draw structures like Avogadro</li>
    <li>Electrolyte creator does not give many hints, and it can result in empty structures if a person does not know what they are doing. </li>
    <li>Add a button to automatically set the box size that matches the structure perfectly</li>
    <li>Add more controls to bond guessing. A user should be able to turn off bond guessing, adjust the threshold (fudge factor) at which atoms form bonds, and turn off connections with unknown elements like "NZ", "L", or "G" (Note: "NZ" is treated differently because it looks like nitrogen "N"). </li>
    <li>Add double, triple, and hydrogen bonds. As of 4/29/23, both file parsers and the bond guesser assume every bond is single. </li>
	    <li>Double bonds share two pairs of electrons and triple bonds share three pairs of electrons. Bonds sharing more than one pair of electrons are called multiple covalent bonds. It may be best to add another array inside MolecularStructure for the bond type. </li>
</ol>

All of these ideas are just things that might be nice to have. At the time of writing, we do not know which of these chemists actually want in their software. I recommend conducting interviews with potential end users to understand their needs. 
<hr/>


<h4>Known bugs:</h4>
<ul>
    <li>Particle resolution sometimes becomes too large or too small. Try the changing the size to 0.9, 0.1, 0.6, 0.65, 0.655, then 0.99.</li>
</ul>


<h4>Recommended development environment:</h4>
<ul>
    <li>Install line_profiler for Python with pip. Here's how to use it:</li>
	<ul>
	    <li>kernprof -l -v .\bin\furious-atoms </li>
	    <li>or </li>
	    <li>kernprof -l -v .\furiousatoms\filename</li>
	    <li>Be sure to add `@profile` above the method</li>
	</ul>
    <li>Whitespace removal plugin for VSCode</li>
    <li>PEP8 corrections plugin for VSCode</li>
</ul>
	

<h4>File format-unique attributes:</h4>
<ul>
<h5>GROMACS</h5>
<ul>
    <li>res name "MOL"</li>
    <li>res ID/num "2"</li>
</ul>
<h5>PDB</h5>
<ul>
    <li>res name "MOL"</li>
    <li>chain identifier "X" <--filler; use default</li>
    <li>iCode "1"</li>
    <li>occupancy "1.00"</li>
    <li>temperature factor "0.00"</li>
    <li>charge <-- can be blank</li>
</ul>
<h5>LAMMPS</h5>
<ul>
    <li>num. dihedrals, angle types, etc.</li>
    <li>low/hi of box size</li>
    <li>Angles section</li>
    <li>Dihedrals section</li>
    <li>Improper types section</li>
    <li>charge (required), default 0</li>
</ul>
</ul>


You can use a `launch.json` file in VSCode to make running the program easier:
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Furious Atoms: Empty",
            "type": "python",
            "request": "launch",
            "program": "./bin/furious-atoms",
            "args": [],
            "console": "integratedTerminal",
            "justMyCode": true
        },
        {
            "name": "CB18 (PDB)",
            "type": "python",
            "request": "launch",
            "program": "./bin/furious-atoms",
            "args": ["C:\\path\\to\\your\\file.pdb"],
            "console": "integratedTerminal",
            "justMyCode": true
        },
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "justMyCode": true
        }
    ]
}
```
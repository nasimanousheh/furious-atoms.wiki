Imagine that you want to add a new file format called FOOBAR, abbreviated FOO.

1. Add a new <b>parser</b> FOOBARParser that extends BaseParser. Implement the abstract methods.
    - When parsing, your goal is to build a MolecularStructure that has at least a `box_size`, positions (`pos`), `bonds`, and `atom_types`. In some cases, the bonds can be left empty. 

2. Add a new <b>saver</b> FOOBARSaver that extends BaseSaver. Implement the abstract methods.
    - You <u>cannot use</u> `structure.bonds` when saving. Instead, use `self.corrected_bonds`, which has updated bond IDs according to deleted atoms & bonds. Why? For example, if a user deletes atom #5, then the bond 7-to-11 now needs to point from 6-to-10. This is already done for you in BaseSaver.
    - In `_save_to_file(...)`, your goal is to preserve any data that was not read by the parser by copying it over from the original file.
    - Every time you save an atom or bond, you must check `if not self.is_atom_deleted(...)` or `if not self.is_bond_deleted(...)`.

3. In io.py, make sure that the file extension (e.g. ".foo") will create a FOOBARParser or FOOBARSaver during file loading/saving.

4. In mainwindow.py, ensure that the filter to select which file format to use when saving contains your format. At the time of writing, there is a line that reads:
`new_path, _ = QtWidgets.QFileDialog.getSaveFileName(self, self.tr('Save'), filter= 'LAMMPS (*.data);;PDB (*.pdb);;GROMACS (*.gro);;XYZ (*.xyz)')`. You would need to add `;;FOOBAR (*.foo)` near the end. Although this line may change in future commits, there may still be this string filter. 

5. Write tests for each method in your parser and saver, particularly `parse(...)` and `parse_line(...)`.
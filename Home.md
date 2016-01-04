Welcome to Engarda Wiki. (Public version) 
## Content:
1. Old project of Engarda - engarda_0
2. New project of Engarda - engarda_1, which is split into 3 separate KiCAD projects: ESU, Cookie and Catalyst 
3. All 3 projects use the same set of libraries: Engarda_schem_lib
4. design_rules.txt - this file contains a set of rules which all contributors are obliged to follow in order to keep the project clear. 
5. ds directory, which contains datasheets of ICs used in the project. 

**OLD** **OLD** **OLD** **OLD** **OLD** **OLD** **OLD** **OLD** **OLD**
1. KiCAD project called engarda_0. 
2. cirtical_parts_list.txt - this file contains a list of most important parts (practically all ICs) considering ways to obtain this parts and their cost. 
3. design_rules.txt - this file contains a set of rules which all contributors are obliged to follow in order to keep the project clear. 
4. signals.xlsx - this is a list of electrical signals used in engarda_0 which are connected with the use of labels. **THIS FILE SHOULD NOT BE UPDATED**, it will be recreated in Google Docs.
5. ds directory, which contains datasheets of ICs used in the project. 
6. library_pack_engarda - set of all libraries used in engarda_0 located in engarda_0 directory, this should never be relocated or changed without notifying other developers. 

***

## Way to go: 
1. Read design rules and follow them. 
2. If you want to change a schematic sheet that is not assigned to you notify its manager first. It might require merging with current version before you can access it.  
3. You are free to change the content of schematic sheets assigned to you or add new sheets lower in hierarchy than the sheet you add them to as long high-level sheets are yours.  
4. After making significant changes of the schematic remember to check it and update public repository ASAP. 



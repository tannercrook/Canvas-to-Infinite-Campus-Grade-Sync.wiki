This overview hopefully will dive deeper into the technical explanation of the process that should take place with the scripts. 

## Canvas


## Infinite Campus
The Infinite Campus portion of the process starts is contained within the PowerShell script `scripts/processToIC.ps1`.
1. Create a `TRANSACTION` to create an 'all-or-none' situation.
2. Deletes all of the data from the temporary import tables (ie XImportCategory)
3. Imports the data from the CSV files:
    1. Categories
    2. Assignments
    3. Scores
4. Process the data and merge into the actual IC tables:
    1. Categories
        1. Merge into `XCanvasCategory`
        2. Match data in `XCanvasCategory` to IC keys
        3. Clean data in `XCanvasCategory`
        4. Merge into IC table `LessonPlanGroup`
    2. Assignments 
        1. Merge into `XCanvasAssignment`
        2. Match data `XCanvasAssignment` to IC keys
        3. Merge into IC table `IMLearningObject`
        4. Merge into IC table `IMLearningObjectSchedulingSet`
        5. Merge into IC table `IMLearningObjectSection`
        6. Merge into IC table `LessonPlanGroupActivity`
        7. Clean data
    3. Scores
        1. Merge into `XCanvasScore`
        2. Match data in `XCanvasScore` to IC keys
        3. Clean data in `XCanvasScore`
        4. Merge into IC table `LessonPlanScore`
5. Create entries in `XCanvasDelete` for records that were deleted in Canvas that we want reflected
6. Delete entries from IC Tables using the data from `XCanvasDelete`
7. `COMMIT` the `TRANSACTION` if there were no errors.


Below shows a diagram of the default IC tables that are used in relation to Section. (Gives a general idea about how IC structures categories, assignments, and scores)
![IC Gradebook Structure Diagram](http://db.tannercrook.com/wp-content/uploads/2019/12/ICGradebookStructure.png)

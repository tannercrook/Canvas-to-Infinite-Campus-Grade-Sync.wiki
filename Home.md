Welcome to the Canvas-to-Infinite-Campus-Grade-Sync wiki!

We will do our best to document the resource, but as you know, each org is using different requirements that will require different changes and so we will do our best to record the workflow so customization can be made. An effort to keep the code as generic and easy to alter as possible is one of the main goals!

## Overview
This project was designed to transfer category, assignment, and scores from Canvas LMS to Infinite Campus SIS. It does this by using Python scripts to utilize Canvas API to pull and process data into delimited files which can then be processed and imported using PowerShell into the MS SQL Server database for Infinite Campus. The scripts can create, update, and delete data in Infinite Campus which means that teachers don't need to do any manual entry besides the occasional checking of grades.


## History
Lincoln County School District #2 in Afton, Wyoming switched to Infinite Campus in the summer of 2017. When switching, both Canvas and Infinite Campus had promised that grade passback would be a possibility in the very near future. Here we are, much later and still waiting for a working solution.

We built the sync in 2017 and have been working on it in house since. With interest, we decided to make the source available for others here, and hope that others can contribute to make it even better.

## Acknowledgements
### Repository Founders:

**Tanner Crook (@tannercrook)** - SQL guy

**Bernt Jenkins (@brjinx)** - Canvas guru


### Huge Helps:

**Jesse Cole** - Wizard in all things computing

**Kyle Weber** - LCSD#2 Tech Directory (Great Boss)

**LCSD#2** - The school district that treats IT well



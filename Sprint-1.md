
Software Engineering Group B 

Sprint 1

Place and Time: Engineering Library Room N 5pm 4/2/15

In attendance: 	
* Ian Howell
* Ryan Iffrig
* Timothy Laidlaw
* Jackson Nowotny
* Jake Parham
* Larwence Williams
* Brendon Tiszka

Overview: For the first sprint our main focus was setting up all of the development tools. This mainly included openshift, github, and laravel. This required a decent amount of time and effort to complete. So far we have successfully created our application with openshift with the app running on the url: http://sweworkspace-jpvc4.rhcloud.com. We also successfully set up a github page and successfully linked it with the git for openshift. And we successfully installed laravel on openshift and github. The one problem we are currently working on is getting the app to work on our individual git branches locally. Currently some of us are having trouble getting this to work so the only way to view our changes is to push to the master branch and view on the main url. This is something we are working and will fix soon. For the first sprint everybody has been mainly focused on openshift, github, and laravel and getting them to work. Everbody has been working on and contributing to that. Some other people have also made progress on some other tasks like the database work, form rendering, and documentation.

Sprint milestone targets:

General
* Target: Sprint Documentation
  * Lead: Jackson
  * Drill-down tasks:
     * review what needs to be done - everyone
     * review how to accomplish those things - everyone
     * decide what additional aspects to work on and how - everyone
     * record everything - everyone
  * Link: https://github.com/lawgorithm/swe-group-b/wiki/Sprint-1/
  * Hash: 0c76d3cfe332ff60870ee7a2dacb2ae2e572877d
* Target: Complete setup of OpenShift
  * Lead: Jake
  * Drill-down tasks:
     * create accounts - Jake
     * create group application - Jake
     * create public ssh keys - everyone
     * connect accounts to open shift with ssh keys - everyone
     * clone application - everyone
  * Link: https://openshift.redhat.com/app/console/application/551d95a2e0b8cdd6890001a0-sweworkspace
* Target: Organize GIT repo
  * Lead: Lawrence
  * Drill-down tasks:
     * create git repo for group - Lawrence, Jake
     * generate ssh keys for each user - everyone
     * connect to openshift for each user - everyone
     * make branches for each user - everyone
  * Link: https://github.com/lawgorithm/swe-group-b
   
Database
* Target: Finalize ERD
  * Lead:  Timothy, Ryan, Lawrence
  * Drill-down tasks:
     * decide what the entities will be - Timothy, Ryan, Lawrence
     * decide what entity attributes will be - Timothy, Ryan, Lawrence
     * figure out what entity relationships will be - Timothy, Ryan, Lawrence
     * compose ERD with entities, attributes, and relationships - Timothy, Ryan, Lawrence
* Target: Creation DDL
  * Lead: Timothy, Ryan, Lawrence
  * Drill-down tasks:
     * identify necessary fields for insert - Timothy, Ryan, Lawrence
     * script necessary inserts - Timothy, Ryan, Lawrence
  * Link: https://github.com/lawgorithm/swe-group-b/blob/master/TAAPP.sql
  * Hash: a05e9f044b6a2a97d383b9a7dbd1d490e4e82764
* Target: Implement DB, seed data for development
  * Lead: Timothy, Ryan, Lawrence
  * Drill-down tasks:
     * figure out how to get into database - Timothy, Ryan, Lawrence
     * create tables for database - Timothy
     * seed dummy data in database through insert statements - Timothy
  * Link: https://github.com/lawgorithm/swe-group-b/blob/master/TAAPP.sql
  * Tim Laidlaw Hash:
     * Branch: 8300e8e70f10148e6e758896c628903562416c92
     * Initial commit: f9c5b7ce05d88e0a42a1091916e079b0fd6e8590
     * Spelling & Comments: 65fffd3481faf6e97c5b8d5adfbd58e7110f97eb
     * Fixed Conflicts: a05e9f044b6a2a97d383b9a7dbd1d490e4e82764

User Interface
* Target: Render Application form complete
  * Lead: Brendon
  * Drill-down tasks:
     * observe TA application - Brendon
     * figure out what needs to represented from application in form and how - Brendon
     * implement form with application aspects - Brendon
  * Live-Link: http://sweworkspace-jpvc4.rhcloud.com/
  * Link: https://github.com/lawgorithm/swe-group-b/tree/master/resources/views
  * Link: https://github.com/lawgorithm/swe-group-b/tree/master/app/Http/Controllers
  * Hash: 0cbd8c2dd959b7d59042f39752019228d5fd95f2
* Target: Create layout documentation for website
  * Lead: Brendon
  * Drill-down tasks:
     * figure out how many pages we need and what they are - Brendon
     * figure out how pages are linked - Brendon
     * figure out what data each page gets and sends - Brendon
     * decide general design and layout for pages - Brendon
     * document information - Brendon
  * Link: https://github.com/lawgorithm/swe-group-b/wiki/Web-UI-Layout
  * Hash: 89164aad975f5379cfaf842eebdbb6c21d460da1

Testing
* Target: Develop testing scenarios
  * Lead: Jackson
  * Drill-down tasks:	
     * figure out various testing scenarios - Jackson
     * create wiki documenting testing scenarios - Jackson
  * Link: https://github.com/lawgorithm/swe-group-b/wiki/Testing-Scenarios
  * Hash: d241247f0da4f593da3f8153d750db3ba81c5b6c
* Target: Create error checking list for application form
  * Lead: Jackson
  * Drill-down tasks:
     * figure out what error checking is needed for each input for application form - Jackson
     * create documentation with information - Jackson
  * Link: https://github.com/lawgorithm/swe-group-b/wiki/Error-Checking-List
  * Hash: 54ab3e59a0be7c48b838e690cae0a69479fe252a

Documentation
* Target: Develop testing scenarios
  * same as above
* Target: Create error checking list for application form
  * same as above
* Target: Create layout documentation for website
  * same as above
Software Engineering Group B

Sprint 2

Place and Time: Engineering Library Room G 2pm 4/9/15

In attendance:

* Ian Howell
* Ryan Iffrig
* Timothy Laidlaw
* Jackson Nowotny
* Jake Parham
* Larwence Williams

Not in attendance:
* Brendon Tiszka (Job interview)

Sprint milestone targets:

General
* Target: Sprint Documentation
   
Database
* Target: Re-Initialization DML

    Ryan - Develop queries to pull data from the application form and insert them into the database.
    
    Rmixv8-sprint2: [03773b4b670f8d96581564a2d9d2bdc602e6eb45](https://github.com/lawgorithm/swe-group-b/commit/03773b4b670f8d96581564a2d9d2bdc602e6eb45#diff-93bc3c03503d8768cf7cc1e39ce16fcb)
    
    Tim - Added to database seeding, adding diversity, creating seed data for relevant test cases. Work on DDL and queries.
    
    laidlawt_sprint2: [ff13cc1724a40aece114d8002cf6ce8f92f34595](https://github.com/lawgorithm/swe-group-b/commit/ff13cc1724a40aece114d8002cf6ce8f92f34595#diff-ea76d332682cd97dc7eb9ac31748a8b4)
    [f2ef6e935380ba8cd68cc7ab1f9e3d5bc4e5f68e](https://github.com/lawgorithm/swe-group-b/commit/f2ef6e935380ba8cd68cc7ab1f9e3d5bc4e5f68e#diff-3807f72c50457447a4482e665f4b82dc)

User Interface
* Target: UI elements for admin - ranking page
   * Lead: Jackson
   * jn9qc_sprint2 link and hash: [b895e8afd3f9db7224d17123a27448615815aee5](https://github.com/lawgorithm/swe-group-b/commit/b895e8afd3f9db7224d17123a27448615815aee5#diff-042d8d2ecffabdfb1e97adc61e6907d7)
   * Drill-down tasks
      * add route for rank - Jackson
      * add controller rank - Jackson
      * add html view for rank - Jackson
      * add css for rank - Jackson
      * add javascript for rank - Jackson
* Target: UI elements for basic form
  * Lead: Brendon
  * bjt2p3_sprint2: [981a0b39713e4794d9e5cd2db1ffedf515b8a717](https://github.com/lawgorithm/swe-group-b/commit/981a0b39713e4794d9e5cd2db1ffedf515b8a717)
  * Drill-down tasks:
     * Accept post request from form - Brendon
     * Input validation and checking - Brendon
     * Clean up form style - Brendon
     * Add CSRF token to form- Brendon

* Target: Authentication/Redirection of pages
  *Lead: Jake
  *jpvc4_sprint2: [d8ed60f4b8d721f40a37d9cd7137f1b4b5d3e82c] (https://github.com/lawgorithm/swe-group-b/commit/d8ed60f4b8d721f40a37d9cd7137f1b4b5d3e82c)
  * Drill-down task:
     * Implement laravel authentication system
     * Redirect header tabs to appropriate page
     * Fixed multiple tabs opening when clicking

Testing
* Target: Add basic tests for all routes
  * Lead: Brendon
  * bjt2p3_sprint2: [b9b1ff242254e60f003e617ec0aecacc6d1da216](https://github.com/lawgorithm/swe-group-b/commit/b9b1ff242254e60f003e617ec0aecacc6d1da216)
  * Drill-down tasks:
     * Test Form get and post - Brendon
     * Test Rank get - Brendon & Jackson
  * Link: https://github.com/lawgorithm/swe-group-b/blob/master/tests/FormTest.php
  * Link: https://github.com/lawgorithm/swe-group-b/blob/master/tests/RankTest.php

Documentation
* Target: Update Web design page
   * Lead: Jackson
   * Hash Link: [74ff4bbb829c3b175e7ac0d5ec25d4a14742efd5] (https://github.com/lawgorithm/swe-group-b/wiki/Web-UI-Layout/74ff4bbb829c3b175e7ac0d5ec25d4a14742efd5)
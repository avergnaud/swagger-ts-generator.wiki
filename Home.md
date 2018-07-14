**Description**

We iterate through all the swagger.json entries. When we detect an object with both a label and name array entries we zip those arrays and create an enum like object in enum.ts

For the data model , we follow the classical system

**TODO**
* Create a warning system able to contact a slack channel
* Warn in case of duplicate 
* Warn in case of unbalenced enum key/value pair
* Correctly escape the apostrophe with \' not &#x27;

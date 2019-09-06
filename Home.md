# Welcome to the tool_navdb wiki!

**NOTE**: this plugin is still under construction. It will be published soon at moodle plugins page.

Database Navigation (tool_navdb) is a database browsing plugin for [Moodle](https://moodle.org). This plugin is designed especially for Moodle's DB structure and adds some practical tools.

One of the main limitations of Moodle DB structure is that there are no foreign keys. With tool_navdb the first things you'll notice is that, when a DB table content is shown, some fields have hyperlinks to navigate between tables like a standard foreign key. Some examples of this kind of auto-links are:

* userid goes to a specific entry in mdl_course table
* courseid goes to mdl_user
* contextid goes to mdl_context
* instance ids in tables like mdl_course_modules and mdl_context goes directly to related table
* etc.

The same happens with the visualisation of fields that Moodle uses in a non standard ways. The plugin add some extra information when you move a mouse over some elements. For example:
* timestamps stored as integer instead of a proper date format show a human date
* contextlevel shows a human readable format
* roleid show a role shortname

Futhermore, some tables like mdl_user, mdl_course, mdl_course_modules... has a dropdown menu on every record entry with useful options for that specific row. Some examples of these are:
* mdl_user entry: login as, view profile, delete user, go to user's mdl_role_assignments DB records...
* mdl_course: view course, settings, delete course, go to mdl_role_assignments for this course DB records...

## Dynamic table list

[[images/Selection_003.png]]

## Assisted SQL filter generator

[[images/Selection_004.png]]

## Smart record visualization

[[images/Selection_006.png]]

# More information

* [[Plugin roadmap|Roadmap]]



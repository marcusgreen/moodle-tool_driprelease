## Version 1.4.3 of the Moodle driprelease tool Dec 2026
Stricter validation of the activity type (modtype) parameter on the drip release
page. Upgrading is recommended for all sites.
Thanks to Adam Jenkins for reporting this.

## Version 1.4.2 of the Moodle driprelease tool Oct 2026
Fixed a "Modulo by zero" exception on the drip release page when the
activities per session setting was missing or zero (e.g. when admin setting
defaults had not been saved). Fixed the form reading the wrong config keys
for the session length and activities per session defaults.

Added a Moodle Playground demo (blueprint.json and README badge), based on the one in qtype_gapfill.

## Version 1.4.1 of the Moodle driprelease tool April 2026
Ran automated tests to confirm Moodle 5.2 compatibility
Updated flags in version.php

## Version 1.4.0 of the Moodle driprelease tool Oct 2025
Moodle 5.1 compatibility

## Version 1.3.0 of the Moodle driprelease tool May 2025

Ran automated tests to confirm Moodle 5.0 compatibility
Filter out question banks from activities as they do not support setting availability

## Version 1.2.0 of the Moodle driprelease tool Jan 2025

Refactored most lib code into a driprlease class. Added a new unit test and other linting issues.
Thanks to Dan Marsden for reporting this as part of the review for the plugins databsae
https://github.com/marcusgreen/moodle-tool_driprelease/issues/2

## Version 1.1.0 of the Moodle driprelease tool Sept 2024

Added support for any valid course module. This introduces a new
Activity dropdown with refresh button.

## Version 1.0.1 of the Moodle driprelease tool Oct 2023

Fixed errors in the form code that showed when Debug was set higher than Normal.
Removed redundant variables (purely for code clarity)
Clarified some of the help strings in the form, which had references to when sessions
were measured in weeks not days. Setting in days means it can deal with a "one quiz a day" scenario, which is bound to be required at some point.

## Version 1.0.0 of the Moodle driprelease tool Oct 2023

Added course group option to create restriction sets to limit access both
between dates and by course group membership.

Changed date incrementation so it starts from the first selected checkbox, rather than the first item from the list of activities.


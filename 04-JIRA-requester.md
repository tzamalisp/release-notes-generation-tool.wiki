### Features when querying the Bugzilla API
Below are presented all the features that come with the querying of the Jira API with the RLGen tool.

Arguments:
* `--tracker -t <tracker: j>`
   * Select the tracker: in this case, Jira.
* `--release -r <'release_name 01'> <'release_name 02'>`
   * Define the releases you want to search for related issues.
   * Αdd each Target Release Name separated with SPACE character, inside quotes.
* `--issue -i <issue ID>`
   * Define the issue you want to retrieve information for.
* `--function -f <function>`
   * `r`: releases (can be used with the `--release` argument)
   * `b`: bug information (can be used with the `--issue` argument)
   * `c`: bug comments (can be used with the `--issue` argument)
* `--name -n <'custom field name 01'> --name -n <'custom field name 02'>`
   * Define the extra _Custom Field Names_ you want to search for beyond these that are declared in the `search_terms.conf` file. Each Custom Field Name must be _inside quotes_ and the number of the _Names_ must be _equal_ to the number of the _Custom Field IDs_ you will see below.
* `--customid -c <ID 01> <ID 02>`
   * Define the extra _Custom Field IDs_ you want to search for beyond these that are declared in the `search_terms.conf` file. Each Custom Field ID must be an _integer_ and the number of the _IDs_ must be _equal_ to the number of the _Custom Field Names_ you saw above.
* `--searchterms -s <'term 01'> <'term 02'>`
   * Define the extra terms you want to search for beyond these that are declared in the `search_terms.conf` file
* `--ascending -a <a, d>`
   * Define the order of the resulted Issues of the Release Notes that come as a response from the Jira API.
   * a: ascending, d: descending
   * Can only be used with the `--release` function
* `--zonetime -z <integer values: 0, 1>`
   * Enable/Disable the recording of the Report Time in the filename. By default is Disabled.
   * 0: Disable, 1: Enable
* `--loglevel -l <integer values: 0, 1, 2, 3, 4>`
   * Define the level of debugging.
   * 0: DEBUG, 1: INFO, 2: WARNING, 3: ERROR, 4: CRITICAL
* `--output -o <custom output path>`
   * Declare a custom path for exporting the AsciiDoc file of the current report.
* --help -h
   * Getting help about the functionalities of the tool.

### Examples

**Release Notes:**
* `python rlgen.py --tracker j --release '5.backlog.GA' --function r`
* `python rlgen.py --tracker j --release '5.backlog.GA' 'httpd 2.4.backlog.GA' --function r`

**Release Notes with results in Ascending/Descending order**
* `ascending: python rlgen.py --tracker j --release '5.backlog.GA' --function r --ascending a`
* `descending: python rlgen.py --tracker j --release '5.backlog.GA' --function r --ascending d`

**Bug Information:**
* `python rlgen.py --tracker j --issue JBCS-535 --function b`

**Bug Information by adding custom field search terms by user input from terminal:**
* `python rlgen.py --tracker j --issue JBCS-535 --function b --name 'TestFieldUserInput' --name 'TestFieldUserInput2' --customid 12311940 12310840`

**Bug Information by adding simple search terms by user input from terminal:**
* `python rlgen.py --tracker j --issue JBCS-535 --function b --searchterms 'worklog' 'progress'`

**Bug Comments:**
* `python rlgen.py --tracker j --issue JBCS-535 --function c`

_**Note:**_ If a field/term that is defined by the user (in command prompt or in the configuration file) is not a part of the fields that are included in bug or release note reports (of the corresponding API) then it will not be exported in the AsciiDoc file.
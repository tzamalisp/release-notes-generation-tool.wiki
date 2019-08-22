Arguments:
* --tracker _or_ -t **<_tracker: j_>**
* --release
   * add each Target Release Name separated with SPACE character, inside quotes
* --issue _or_ -i **<_issue ID_>**
* --function _or_ -f **<_function_>**
   * _r: releases_
   * _b: bug information_
   * _c: bug comments_
* --name _or_ -n:
* --customid _or_ -c:
* --searchterms _or_ -s:
* --zonetime _or_ -z **<0: Disable, 1: Enable - by default is Disabled>**
* --loglevel _or_ -l **<e.g. 0: DEBUG, 1: INFO, 2: WARNING>**
   * define the level of debugging (0: DEBUG, 1: INFO, 2: WARNING, 3: ERROR, 4: CRITICAL)
* --ascending _or_ -a **<a: ascending, d: descending>**
   * add the operation you want for ascending/descending order of the release note results retrieved from JIRA API (a: ascending, d: descending)
* --output _or_ -o **<_custom output path_>**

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
### Features when querying the Bugzilla API
Below are presented all the features that come with the querying of the Bugzilla API with the RLGen tool.

Arguments:
* `--tracker _or_ -t <tracker: b>`
   * Select the tracker: in this case, Bugzilla.
* `--release _or_ -r <'release_name'> <'release_name'>` 
   * Define the releases you want to search for related issues.
   * Αdd each Target Release Name separated with SPACE character, inside quotes.
* `--issue _or_ -i <issue ID>`
   * Define the issue you want to retrieve information for.
* `--user _or_ -u <username for retrieving information or bugs assigned to it>`
   * Define the user you want to retrieve information for.
* `--function _or_ -f <function>`
   * Define the function you want yo use with the appropriate arguments
      * `r`: releases (can be used with the `--release` argument)
      * `b`: bug information (can be used with the `--issue` argument)
      * `c`: bug comments (can be used with the `--issue` argument)
      * `h`: bug history (can be used with the `--issue` argument)
      * `a`: user assigned bugs (can be used with the `--user` argument)
      * `u`: user information (can be used with the `--issue` argument)
* `--name _or_ -n <'field'>  --name  _or_ -n <field>`
   * Define extra terms you want to search for beyond these that are declared in the `search_terms.conf` configuration file.
   * e.g. --name 'resolution' --name 'qa_contact'
* `--zonetime _or_ -z <integer values: 0, 1>`
   * Enable/Disable the recording of the Report Time in the filename. By default is Disabled.
   * 0: Disable, 1: Enable
* `--loglevel _or_ -l <integer values: 0, 1, 2, 3, 4>`
   * Define the level of debugging.
   * 0: DEBUG, 1: INFO, 2: WARNING, 3: ERROR, 4: CRITICAL
* `--output _or_ -o <custom output path>`
   * Declare a custom path for exporting the AsciiDoc file of the current report.
* --help or -h
   * Getting help about the functionalities of the tool.

### Examples
**release notes:**
* `python rlgen.py --tracker b --release 3.4 --function r`

**release notes, adding more than one releases to the query:**
* `python rlgen.py --tracker b --release 3.4 3.6 --function r`

**release notes, adding fields to export:**
* `python rlgen.py --tracker b --release 3.4 --function r --name 'resolution' --name 'qa_contact'`

**bug information:**
* `python rlgen.py --tracker b --issue 1376835 --function b`

**bug information, adding fields to export:**
* `python rlgen.py --tracker b --issue 1376835 --function b --name 'resolution' --name 'qa_contact'`

**bug comments:**
* `python rlgen.py --tracker b --issue 1376835 --function c`

**bug history:**
* `python rlgen.py --tracker b --issue 1376835 --function h`

**user info:**
* `python rlgen.py --tracker b --user johndoe@example.com --function u`

**user bugs:**
* `python rlgen.py --tracker b --user johndoe@example.com --function a`


## Fields
Below are presented the most used fields for retrieving information from the Release Notes Issues, and the Issues themselves.

|  Field   | Field Name(s) to search | Description |
|----------|:-------------:|----------|
| Assignee | assigned_to | The person in charge of resolving the bug. |
| Assignee Detailed Information | assigned_to_detail | Information about the person in charge of resolving the bug. |
| Blocks | blocks | This bug must be resolved before the bugs listed in this field can be resolved. |
| CC | cc | Users who may not have a direct role to play on this bug, but who are interested in its progress. |
| CC Information| cc_detail | Detailed information about users who may not have a direct role to play on this bug. |
| Clone Of | cf_clone_of | The bug listed here was the bug cloned to create this bug |
| Doc Type | cf_doc_type | This field is a pull-down used to indicate the type of documentation to appear in the next field "Doc Text". Depending on the value chosen, the template in the "Doc Text" field will change accordingly.  |
| Environment | cf_environment | This field is used for unformatted text that helps to further describe the bug report. |
| Fixed In Version | cf_fixed_in | The full package version. PGM uses to check if brew build is in errata tool. |
| Last Closed | cf_last_closed | When this bug was last marked as closed. Used for statistical purposes. |
| Release Notes | cf_release_notes | Notes about the release where the bug is shown. |
| Classification | classification | Bugs are categorized into Classifications, Products, and Components. classifications are the top-level categorization. |
| Component | | Components are second-level categories; each belongs to a particular Product. Select a Product to narrow down this list. |
| Creation date | creation_time | When the bug was filed. |
| Creator | creator | The creator of the issue report |
| Creator information | creator_detail | Detailed information about the creator of the issue report|
| Deadline | deadline | When the issue to be resolved |
| Depends On | depends_on | The bugs listed here must be resolved before this bug can be resolved. |
| Docs Contact | docs_contact | The person responsible for documenting once the bug has been resolved. |
| Dupe of | dupe_of | |
| Groups | groups | |
| Bug ID | id | The numeric id of a bug, unique within this entire installation of Bugzilla. |
| CC Accessible | is_cc_accessible | The issue is accessible by users of the report who may not have a direct role to play on this bug. |
| Confirmed | is_confirmed | The bug is unconfirmed (True/False) |
| Creator Accessible| is_creator_accessible | The issue is accessible by the creator of the report (True/false)|
| Open | is_open | If the issue is open (True/False) |
| Keywords | keywords | Keywords from a defined list to bugs, in order to easily identify and group them. |
| Changed | last_change_time | When this bug was last updated. |
| Operating System | op_sys | The Operating System |
| Hardware | platform | The hardware where the bug is shown |
| Priority | priority | Bug report's importance is indicated here: urgent, high, medium, low, unspecified |
| Product | product | Bugs are categorized into Products and Components. Select a Classification to narrow down this list. |
| QA Contact | qa_contact | The person responsible for confirming this bug if it is unconfirmed, and for verifying the fix once the bug has been resolved. |
| QA Contact information| qa_contact_detail | QA person's detailed information |
| Resolution | resolution | The Resolution field indicates what happened to this bug. |
| See Also | see_also | |
| Severity | severity | Bug report's importance and can have the following values: urgent, high, medium, low, unspecified |
| Status | status | The Status field indicates the current state of a bug. e.g. NEW, ASSIGNED, ON_DEV, POST, MODIFIED, ON_QA, VERIFIED, RELEASE_PENDING, CLOSED |
| Summary | summary | The bug summary is a short sentence which succinctly describes what the bug is about. |
| Target Milestone | target_milestone | The Target Milestone field is used to define when the engineer the bug is assigned to expects to fix it. |
| Target Release | target_release | The Target Release field is used to define when the bug is expected to be fixed. |
| URL | url | Bugs can have a URL associated with them - for example, a pointer to a web site where the problem is seen. |
| Version | version | The version field defines the version of the software the bug was found in. |
| Votes | votes | Some bugs can be voted for, and you can limit your search to bugs with more than a certain number of votes. |
| Whiteboard | whiteboard | Each bug has a free-form single-line text entry box for adding tags and status information. |

Related source links:
* [https://bugzilla.redhat.com/page.cgi?id=fields.html#target_release](https://bugzilla.redhat.com/page.cgi?id=fields.html#target_release)

_**Note:**_ If a field/term that is defined by the user (in command prompt or in the configuration file) is not a part of the fields that are included in bug or release note reports (of the corresponding API) then it will not be exported in the AsciiDoc file.
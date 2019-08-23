## Welcome to the Release Notes Generation Tool (RLGen)

The code in this repository was written for Google Summer of Code 2019 project for JBoss Community (Red Hat). 

### Requirements

As the RLGen tool queries request directly the Jira and the Bugzilla Issue Tracking Systems, the only requirements are the following:
* **Python 3.x**: I suggest run Python with the interpreter that comes with the installation of Anaconda/Conda Distribution, which is an Open Source (and of course free to use) distribution of the Python (and R) programming language that aims to simplify package management and deployment. Anaconda Distribution is the easiest way to perform tasks in Python on Linux, Windows, and Mac OS X. (link: https://www.anaconda.com/distribution/)
* **requests** library: You can install _requests_ via _pip_ -> `pip install requests`

### Installation/Run

RLGen is easy to use. To run the tool you have to fulfill the requirements described above and Clone or Download it from the Github repository to your local computer. Then you have to head to the directory where the `rlgen.py` is located and run the Python script with the appropriate arguments for each Issue Tracking System (Jira or Bugzilla). These arguments are presented for each system correspondingly to the following links:
* Bugzilla: https://github.com/tzamalisp/release-notes-generation-tool/wiki/03-Bugzilla-requester
* Jira: https://github.com/tzamalisp/release-notes-generation-tool/wiki/04-JIRA-requester

### Help

To get some help of the arguments that the tool is composed of please apply one of the following lines to your command line prompt:
* `python rlgen.py --help`
* `python rlgen.py -h`

### Authentication/Configuration

Check the [Configuration](https://github.com/tzamalisp/release-notes-generation-tool/wiki/02-Authentication-and-Configuration) page (https://github.com/tzamalisp/release-notes-generation-tool/wiki/02-Authentication-and-Configuration) to see how you can adjust the configuration file so you can access successfully each Issue Tracking System's API and retrieve the relevant information.

### Logging

The log files are stored by default under the _log_ folder inside the RLGen _program directory_. The log files are classified into two basic categories based on the Issue Tracking System the tool connects to retrieve information (Bugzilla, Jira). Each category's log filenames start with the 'bugzilla_' or the 'jira_' prefix to specify the Tracking System the tool requests information. For each prefixed category the corresponding log files are created:
* Bugzilla:
   * Target Releases
   * Execution Function
   * Data retriever
* Jira:
   * Configuration Terms
   * Connection
   * Target Releases
   * Issue Data
   * Main function

# Latest Versions

### v1.0

In this first version of the RLGen tool, the following functionalities requested by the JBoss Community (Red Hat) during the Google Summer of Code 2019 have been all developed successfully. The functions are described below based on each Issue Tracking System that the tool connects to fetch information:
* Jira Issue Tracking System:
   * Retrieving the _summary_ and the _description_ for each of the issues related to a _Release Note_.
   * _Multiple Release Notes_ including information (summary, description) about the associated issues can be requested to the API.
   * The Release Notes results can be exported in _ascending_ or _descending_ order.
   * Information about an Issue can be fetched by requesting directly the Jira API. This retrieved information can dynamically change each time either by adjusting the specified fields in the _'search_terms.conf'_ file that is located inside the 'conf' directory or by adding the extra fields you want to search for from the _command prompt by calling the related arguments_:
      * If the actor knows the field name of search, she can easily retrieve the related information.
      * If the actor knows an Issue's _Custom Field ID_ (some IDs are known only by the employees of an organization), can easily retrieve the relevant information.
   * _Users' comments_ related to an Issue can be retrieved.
   * The following _Authentication methods_ have been implemented:
      * _Basic Authentication_ (username, password)
      * _oAuth_ (Access Token, Access Token Secret, Consumer Key, Key Certificate Data file)
* Bugzilla Issue Tracking System:
   * Retrieving _fields of information_ for each of the issues related to a _Release Note_.
   * Retrieving information about an _Issue_:
      * Detailed _bug information_.
      * The _comments_ which are related to the bug.
      * The _history_ of the bug.
   * Retrieving information about a _User_:
      * The _bugs_ which are assigned to the user.
      * Detailed _information_ about the user (such as email, username, etc.)
   * By requesting directly the Bugzilla API the fields of the requested information can be dynamically changed by the user either by adjusting the specified fields in the _'search_terms.conf'_ file that is located inside the 'conf' directory or by adding the extra fields you want to search for from the _command prompt by calling the related arguments_. The fields of search can be adjusted for all the functions of the tool (release notes issues information, bug information, bug history, bug comments, user information, user-assigned bugs)
   * The following _Authentication methods_ have been implemented:
      * _Basic Authentication_ (username, password)
      * _oAuth_ (Bugzilla API key)
* For all the functions described above, some common functionalities for both Tracking Systems have been implemented:
   * The outcomes from each of the above processes are exported to _AsciiDoc_ report files.
   * The user can optionally set the _level of logging_ (debugging) for each query.
   * The _time of report_ can be enabled or disabled and printed out to the filename of the AsciiDoc report.
   * The AsciiDoc report file can be exported to _every path directory_ the user wants. This function can be modified either from the configuration file (inside the 'conf' directory) or by calling the command line argument that is responsible for that action. If no path is specified the tool will save the AsciiDoc reports by default inside the 'release-notes-docs' directory under the main directory of the RLGen tool.
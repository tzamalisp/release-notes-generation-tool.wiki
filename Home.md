## Welcome to the Release Notes Generation Tool (RLGen)

The code in this repository was written for Google Summer of Code 2019 project for JBoss Community (Red Hat). 

### Requirements
As the RLGen tool queries request directly the JIRA and the Bugzilla Issue Tracking Systems, the only requirements are the following:
* **Python 3.x**: I suggest run Python with the interpreter that comes with the installation of Anaconda/Conda Distribution, which is an Open Source (and of course free to use) distribution of the Python (and R) programming language that aims to simplify package management and deployment. Anaconda Distribution is the easiest way to perform tasks in Python on Linux, Windows, and Mac OS X. (link: https://www.anaconda.com/distribution/)
* **requests** library: You can install _requests_ via _pip_ -> `pip install requests`

### Installation/Run

RLGen is easy to use. To run the tool you have to fulfill the requirements described above and Clone or Download it from the Github repository to your local computer. Then you have to head to the directory where the `rlgen.py` is located and run the Python script with the appropriate arguments for each Issue Tracking System (JIRA or Bugzilla). These arguments are presented for each system correspondingly to the following links:
* JIRA: https://github.com/tzamalisp/release-notes-generation-tool/wiki/JIRA-requester
* Bugzilla: https://github.com/tzamalisp/release-notes-generation-tool/wiki/Bugzilla-requester

### Help
To get some help of the arguments that the tool is composed of please apply one of the following lines to your command line prompt:
* `python rlgen.py --help`
* `python rlgen.py -h`

### Configuration
Check the [Configuration](https://github.com/tzamalisp/release-notes-generation-tool/wiki/Configuration) page (https://github.com/tzamalisp/release-notes-generation-tool/wiki/Configuration) to see how you can adjust the configuration file so you can access each Issue Tracking System's API and retrieve the relevant information.

### Logging
The log files are stored under the _log_ folder inside the RLGen _program directory_.

# Latest Versions

### v1.0

In this first version of the RLGen tool, the following functionalities requested by the JBoss Community (Red Hat) during the Google Summer of Code 2019 have been all developed successfully. The functions are described below based on each Issue Tracking System that the tool connects to fetch information:
* JIRA Issue Tracking System:
   * Retrieving the _summary_ and the _description_ for each of the issues related to a _Release Note_.
   * _Multiple Release Notes_ including information (summary, description) about the associated issues can be requested to the API.
   * The Release Notes results can be exported in _ascending_ or _descending_ order.
   * Information about an Issue can be fetched by requesting directly the JIRA API. This retrieved information can dynamically change each time either by adjusting the specified fields in the 'search_terms.conf' file that is located inside the 'conf' directory or by adding the extra fields you want to search for from the command prompt by calling the related _arguments_:
      * If the actor knows an Issue's Custom Field ID (some IDs are known only by the employees of an organization), can easily retrieve the relevant information.
   * Users' comments related to an Issue can be retrieved.
* Bugzilla Issue Tracking System:
   * Retrieving fields of information for each of the issues related to a Release Note.
   * Retrieving information about an Issue:
      * Detailed bug information.
      * The comments which are related to the bug.
      * The history of the bug.
   * Retrieving information about a User:
      * The bugs which are assigned to the user.
      * Detailed information about the user (such as email, username, etc.)
   * By requesting directly the Bugzilla API the fields of the requested information can be dynamically changed by the user either by adjusting the specified fields in the 'search_terms.conf' file that is located inside the 'conf' directory or by adding the extra fields you want to search for from the command prompt by calling the related _arguments_. The fields of search can be adjusted for all the functions of the tool (release notes issues information, bug information, bug history, bug comments, user information, user-assigned bugs)
* For all the functions described above, some common functionalities for both Tracking Systems have been implemented:
   * The outcomes from each of the above processes are exported to an AsciiDoc report file.
   * The user can optionally set the level of logging (debugging) for each query.
   * The time of report can be enabled or disabled and printed out to the filename of the AsciiDoc report.
   * The AsciiDoc report file can be exported to every path directory the user wants. This function can be modified either from the configuration file (inside the 'conf' directory) or by calling the command line argument that is responsible for that action. If no path is specified the tool will save the AsciiDoc reports by default inside the 'release-notes-docs' directory under the main directory of the RLGen tool.
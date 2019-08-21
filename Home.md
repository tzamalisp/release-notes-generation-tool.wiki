## Welcome to the Release Notes Generation Tool (RLGen)

The code in this repository was written for Google Summer of Code 2019 project for JBoss Community (Red Hat). 

### Requirements
As the RLGen tool queries request straight away the JIRA and the Bugzilla Issue Tracking Systems, the only requirements are the following:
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
In this version, the following functionalities have been developed for each Issue Tracking System:
* JIRA:
   * Retrieving the summary and the description of the issues related to a Release Note.
   * Multiple Release Notes including information about the associated issues can be requested to the API.
   * Information about an Issue can be fetched by requesting the JIRA API. This information can dynamically change each time either by adjusting the specified fields in the 'search_terms.conf' file that is located inside the 'conf' directory or by adding 
## Welcome to the Release Notes Generation Tool (RLGen)

The code in this repository was written for Google Summer of Code 2019 project for JBoss Community (Red Hat). 

### Requirements
As the RLGen tool queries request straight away the JIRA and the Bugzilla Issue Tracking Systems, the only requirements are the following:
* **Python 3.x**: I suggest run Python with the interpreter that comes with the installation of Anaconda/Conda Distribution, which is an Open Source (and of course free to use) distribution of the Python (and R) programming language that aims to simplify package management and deployment. Anaconda Distribution is the easiest way to perform tasks in Python on Linux, Windows, and Mac OS X. (link: https://www.anaconda.com/distribution/)
* **requests** library: You can install _requests_ via _pip_ -> `pip install requests`

### Installation/Run

RLGen is easy to use. The only thing to run the tool is to fulfill the requirements described above and to Clone or Download it via Github to your local computer. Then you can 

### Help
To get some help of the arguments that compose the tool please apply the following one of the following lines to your command line prompt:
* `python rlgen.py --help`
* `python rlgen.py -h`

**Note 1:** Check the Configuration page to see how you can adjust the configuration file so you can access the APIs.

**Note 2:** The log files are stored under the _log_ folder inside the RLGen _program directory_.

#v1.0
In this version, the following functionalities have been developed:
* 
Macleod (Python2 / Alpha Version)
===========================================

Software Environment:
---------------------
These instructions are intended to be used with the following setup:
- Mac OSX 10.10+ (Yosemite and beyond)
- Python 2.7

For Windows, make sure to install:
* pywin32 https://github.com/mhammond/pywin32/releases
* wmi http://timgolden.me.uk/python/wmi/index.html

Installation:
-------------
For the Alpha GUI, the scripts appear to run on Python 2.7+.
1. Clone repo or download zip from GitHub.
2. Change file paths in macleod\_mac.conf (see conf/ folder)
3. Create provers/ folder with the corresponding LADR, Vampire, and Paradox binaries.
4. Give macleod folder executable permission (just in case OS-level permission errors show up):
```bash
chmod +x macleod
```
5. Check your Python version (should be Python 2.7+)
```bash
python --version
```
6. Install pip and texttable if you haven't already (rename to pip2 if you also have Python3 installed)
```bash
sudo easy_install pip
sudo pip install texttable
```
7. add src/ and task/ folders to PYTHONPATH variable on your machine
```bash
echo $PYTHONPATH
export PYTHONPATH=/path/to/macleod/src:/path/to/macleod/tasks:$PYTHONPATH
```
If you want to add this to the PYTHONPATH **permanently**, you will need to modify ~/.bash\_profile by appending this at the end of the file (located in home directory; e.g., /Users/cchui/ - this is a hidden file, make sure you enabled viewing hidden files in Finder)
```bash
export PYTHONPATH=/path/to/macleod/src:/path/to/macleod/tasks:$PYTHONPATH
```
8. Navigate to Macleod GUI folder and run the Alpha GUI script:
```bash
ls
cd macleod
python gui/gui_alpha.py
```
9. Open a clif file and see if it parses the imports correctly - if doing nested imports, your file directory in macleod\_mac.conf must be accurate otherwise you will get errors.  In this example, I am opening the related.clif file in the kinship hierarchy ([http://colore.oor.net/kinship/related.clif](http://colore.oor.net/kinship/related.clif)).
![related](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-29_22-02-34.jpg)

10. Click buttons to do desired translations or run a consistency check.

![buttons](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-29_22-06-21.jpg)

11. Check the Terminal window and the GUI for results of the check.
![consistency_check](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-29_22-05-49.jpg)


12.  Translations will go into the /generated and /conversions file of wherever you store your ontologies (in this case, mine go to the [colore](http://colore.oor.net) repository).

13.  Proofs and model output will be in the /output folder.


Consistency Check:
------------------
* LADR consistency check appears to work
![consistency](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2018-04-04_11-25-39.jpg)
* **vampire has been disabled** in the provers section of macleod\_mac.conf because it throws an OS-level error with python and it causes macleod to hang (will look at this later but it might also be because the vampire_mac binaries are too old)

Translations:
-------------
Tested and confirmed to work for:
* CLIF to Prover9 translation
* CLIF to TPTP translation

Translations will go into the /generated and /conversions file of wherever you store your ontologies.
(In this case, mine go to the [colore](http://colore.oor.net) repository on my mac)

![tptp](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2018-04-04_12-15-30.jpg)

Note:
-----
The Alpha GUI does hang for a little bit if working with big files with many nested imports.
Macleod (Python3 / Beta Version)
===========================================

Software Environment:
---------------------
These instructions are intended to be used with the following setup:
- Mac OSX 10.10+ (Yosemite and beyond)
- Python 3.7.2

For Windows, make sure to install:
* pywin32 https://github.com/mhammond/pywin32/releases
* wmi http://timgolden.me.uk/python/wmi/index.html

**NOTE: this version of macleod DOES NOT draw a diagram outlining the import structure of a hierarchy**

Installation:
-------------
For the beta GUI, the scripts appear to run on Python 3.0+.
1. Clone repo or download zip from GitHub.
2. Change file paths in macleod\_mac.conf (see conf/ folder)
3. Create provers/ folder with the corresponding LADR, Vampire, and Paradox binaries.
4. Give macleod folder executable permission (just in case OS-level permission errors show up):
```bash
chmod +x macleod
```
5. Check your Python version (should be Python 3.0+)
```bash
python --version
```
6. Install the following dependencies (rename to pip3 if you also have Python2 installed).  The dependencies versions are import if you are running Macleod on macOS 10.10 (Yosemite) as the binaries for version 5.10 or higher for PyQt5 will not work on Yosemite.  These are just the minimum version numbers required to work on macOS 10.10 (see https://github.com/thahmann/macleod/issues/33#issuecomment-496762466).
```bash
sudo easy_install pip3==19.0.2
sudo pip install ply==3.11
sudo pip install pyparsing==2.3.1
sudo pip install configparser==3.7.3
sudo pip install texttable==1.6.1
sudo pip install owlready==0.3.1
sudo pip install PyQt5==5.10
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
8. Navigate to Macleod GUI folder and run the Beta GUI script:
```bash
ls
cd macleod
python3 gui/gui_beta/gui_main.py
```
9. Open a clif file from the directory on the left hand side.
![gui](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-29_20-57-43.jpg)

10. To see if it parses the imports correctly, click on **Parse (w/ Imports)** - if doing nested imports, your file directory in macleod\_mac.conf must be accurate otherwise you will get errors.
![gui2](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-29_20-58-58.jpg)

11. To do a translation from CLIF to LADR or CLIF to TPTP, click on the **Check Consistency** button.
![gui2](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-29_20-59-30.jpg)

12. Open the Terminal/Command Prompt to check the output of the translation and the consistency check.  Each prover has their own output status code and macleod will tell you whether a proof or model was generated.
![consistency](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-29_21-00-21.jpg)

13. Translations will go into the /generated and /conversions file of wherever you store your ontologies (in this case, mine go to the [colore](http://colore.oor.net) repository)

14.  Proofs and model output will be in the /output folder.

Import Diagram of CLIF Files:
-----------------------------
Once you run the **Parse (w/ Imports)** option, you will be able to see the import structure of the CLIF file if there are import statements.

![imports](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-30_12-49-20.jpg)


Consistency Check:
------------------
* LADR and Paradox consistency check work.  Set the provers and model finders in macleod\_mac.conf.
* Vampire may throw OS-level threading errors on Mac. It's probably better to build the vampire binary from [https://github.com/vprover/vampire](https://github.com/vprover/vampire) and call it in a separate terminal.  I do not have a Windows or Linux machine to test, but YMMV (your mileage may vary).

Translations:
-------------
Tested and confirmed to work for:
* CLIF to Prover9 translation
* CLIF to TPTP translation

Translations will go into the /conversions folder of the corresponding hierarchy.
* .p9 is the translation of CLIF axioms into Prover9 syntax
* .tptp is the translation of CLIF axioms into TPTP syntax (used for Paradox, Vampire)
* .all.p9 and .all.tptp contain _all_ of the CLIF axioms that were translated

![translation](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-29_21-57-06.jpg)


Proofs and Models
-----------------
These output files will be found in the /output folder of the corresponding hierarchy.
* .m4.out is a Mace4 output file
* .par.out is a Paradox output file
* .p9.out is a Prover9 output file
* .vam.out is a Vampire output file

![output](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-04-29_21-54-45.jpg)


Note:
-----
Newer versions of the Common Logic Interchange Format (CLIF) grammar/standard will break all functionality! e.g., the `cl:text` and `cl:outdiscourse` tags will cause errors in all the scripts.  The macleod parser will need to be fixed to handle these CLIF changes.
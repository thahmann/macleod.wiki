# Software Environment

These instructions are intended to be used with the following setup:

* Mac OSX 10.10+ (Yosemite and beyond)
* Python 3.7.2

**NOTE:** This set of instructions assumes you've already installed macleod.

# Usage Instructions

To check the consistency of CLIF files using the command-line interface, commands are structured as follows:
`python3 bin/check_consistency_new.py -f [filename]`

1. Navigate to the `macleod` folder.

```bash
cd /Users/cchui/Documents/GitHub/macleod/
```

2. Call the `check_consistency_new.py` file using Python and use the `-f` flag to indicate your input file and press Enter.  For example:

```bash
python3 bin/check_consistency_new.py -f /Users/cchui/Documents/GitHub/colore/ontologies/between/bet.clif
```

3. This is the expected output for the above command:

![expectedoutput](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-08-08_11-44-22.jpg)

4.  Notice at the bottom of the above screenshot that the Prover9 process was aborted, but the Mace4 command returned a model.  This means that the theory is consistent.  Recall that a theory is **consistent** if:
* Prover9 cannot return a proof
* Mace4 returns a model (model is generated)

5.  The resulting output files can be found in the directory of the theory:

![output](https://raw.githubusercontent.com/carmenchui/macleod_py2/master/doc/img/2020-08-08_11-51-18.jpg)
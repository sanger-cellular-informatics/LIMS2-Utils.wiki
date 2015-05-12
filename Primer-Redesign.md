Redesign primers for designs and crisprs in LIMS2, mainly at the request of the lab staff
if the current primers in the system failed for whatever reason.

Main modules in this repository [LIMS2::Utils::QcPrimers::Redesign](https://github.com/htgt/LIMS2-Utils/blob/master/lib/LIMS2/Util/QcPrimers/Redesign.pm) which is a subclass of [LIMS2::Utils::QcPrimers](https://github.com/htgt/LIMS2-Utils/blob/master/lib/LIMS2/Util/QcPrimers.pm).
The LIMS2::Utils::QcPrimers module is used to generate the original primers for crisprs and designs.

## Process

Basic steps taken, for further details read the POD and comments in the modules.

### Input

* Design or Crispr
* Failed primer names
* Primer project name ( e.g. design_genotyping / crispr_pcr )

### Steps

* Process expected primers for given primer project.
* Setup basic parameters to send to Primer3: e.g which task to use
* Grabs the specified failed primers from the design / crispr.
* Does some basic checking to make sure the primers are the ones we expect.
    * If two primers given check they are in a pair
    * Make sure primer names match up to the primer project
    * etc
* Calculate region we need to look in / avoid when searching for primers.
    * Pass these as parameters we will send to Primer3
* If we are persisting new primers then mark all non validated primers as failed in LIMS2 ( of the types we are redesigning )
* Use Parent class to run primer generation tasks with the custom parameters we setup.

### Output

* New primers stored in LIMS2
* YAML file with details of primers generated


## Redesign Types

### Default
Mask off the area where the current failed primers are located by setting the `SEQUENCE_EXCLUDED_REGION`
parameter for Primer3. This will force Primer3 to pick new primers which will not overlap the region
of the previous failed primers.

### Poly Bases
If there are runs of 5 or more bases of the same type between the primer and the target region
this can disrupt the sequencing. If the poly_base_type attribute is set ( A/C/T/G ) then we will
try and identify the poly run of the specified base between the primer and the target region.
We will can then try and identify a region between the poly run and the target region where we can
design primers. This information can be sent to Primer3 via the `SEQUENCE_INCLUDED_REGION` parameter.
It is possible that the region identified will be too small to find primers in, we can't do much in this case.

### Primer Positions
The lab staff may request that the primers are put closer or further away from the target region.
In these cases you need to create a modified version of the primer project configuration files and
use these when redesigning the primers.

* Copy the relevant file, locations in `%PRIMER_PROJECT_CONFIG_FILES` hash in LIMS2::Utils::QcPrimers
* Modify the offset, size and expand parameters to expand or contract the primer search regions.
* Set the ENV variable so the module will use your new config file ( see `%PRIMER_PROJECT_CONFIG_FILES` )

## Usage

The [redesign_primers.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/redesign_primers.pl) script
is used to run the LIMS2::Util::QcPrimers::ReDesign module. The script has usage instructions supplied
which can be accessed using the --help or --man option. A few extra notes on its usage.

* Test out the primer redesign in a development system before running them into live.
* Be default primers are not persisted, use the --persist-primers option to do this.
* If redesigning multiple primers use the --redesign-file option.

The output is in YAML format, you will want to convert this to a csv file before sending it back
to the lab, I do this using this command.

```bash
     perl LIMS2-Scripts/bin/yaml_to_csv.pl redesign_primers.yaml column_names.txt > redesign_primers.csv
```

The 'column_names.txt' file is a list of columns names and allows you to order the columns.

## Notes
I use the [around](https://metacpan.org/pod/Moose::Manual::MethodModifiers#Around-modifiers) Moose method modifier to insert the new Primer3 parameters into the
methods used to generate the primers in the parent class.

Added a method to identify runs of 5 or more of the same base ( poly runs ).
This number was given to me by the lab, may need to modify it :question: 

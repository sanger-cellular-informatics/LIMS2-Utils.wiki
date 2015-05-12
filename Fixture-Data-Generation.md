Set of modules and scripts which help with the setup and generation of [LIMS2::WebApp](https://github.com/htgt/LIMS2-WebApp) test fixture data.
Originally all the LIMS2::WebApp tests were run using one universal set of fixture data, currently most tests are still run against this [legacy test data](https://github.com/htgt/LIMS2-WebApp/blob/devel/root/static/test/fixtures/legacy/10-load-fixture-data.sql) but you should try to use custom fixture data when writing new tests.

## Test Database Tasks

Helper methods to carry out following tasks on a LIMS2 test database.
Accessed through [fixture_data_helper.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/fixture_data_helper.pl) script, which has pod documentation which can be accessed like this:

```bash
fixture_data_helper.pl --man
```

When using this script you must provide the name of the test database you are working on though the --db option.

```bash
fixture_data_helper.pl --db LIMS2_TEST
```

### Clear Test Database
Wipes all non reference data from test database and updates reference data if it is not up to date.

```bash
fixture_data_helper.pl --db LIMS2_TEST --clean
```

### Load Test Class Data
Load all custom test data for a particular LIMS2 test class into test database.

```bash
fixture_data_helper.pl --db LIMS2_TEST --class LIMS2::Model::Plugin::Design
```

### Dump Test Data
Dump all the data in a test database into a folder ( in csv files ), not including reference data.

```bash
fixture_data_helper.pl --db LIMS2_TEST --dump ~/workspace/LIMS2-WebApp/root/static/test/fixtures/LIMS2/t/Model/Plugin/Design
```

## Fixture Data Generation
There are multiple fixture data generation methods, each dealing with different sets of data.
For all the methods below you must provide a source database ( usually your test database ) and a destination database ( usually LIMS2_LIVE ).

Common options for scripts:
* --source-db : where to copy data from ( defaults to LIMS2_LIVE )
* --dest-db : where to copy data to ( e.g. LIMS2_TEST )
* --persist  : persist data to destination db ( if not set everything is rolled back within a transaction )

### Plate and Wells
Given a plate will attempt to copy all the wells on the plate from the source to the destination
database, recursivly copies all the wells ancestors ( including the base design or crispr ).
[fixture_data_plate_wells.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/fixture_data_plate_wells.pl)

```bash
fixture_data_plate_wells.pl --plate SEP0029_7 --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

You can optionally specify a well name to just import that well and its ancestors.

```bash
fixture_data_plate_wells.pl --plate SEP0029_7 --well A01  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

### Crispr and Crispr Pairs
Copies over a crispr or crispr pair. Currently the abilty to copy over a crispr group has not been added though it should be easy to add this.
[fixture_data_crisprs.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/fixture_data_crisprs.pl)

```bash
fixture_data_crisprs.pl --crispr 1234  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
fixture_data_crisprs.pl --crispr_pair 34  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

### Designs
Copies over a design, including all its oligos and genotyping primers.
[fixture_data_designs.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/fixture_data_designs.pl)

```bash
fixture_data_designs.pl --design 20032  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

### BAC Clones
Copy over BAC clones, for mouse.
[fixture_data_bacs.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/fixture_data_bacs.pl)

```bash
fixture_data_bacs.pl --bac RP24-270K21  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

## Usage Example


## Issues
* Need to keep the process type subroutines up to data in  PlateAndWells
* Update `%TABLE_NAMES` to be able to dump table data

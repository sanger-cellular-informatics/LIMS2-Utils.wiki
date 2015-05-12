Set of modules and scripts which help with the setup and generation of [LIMS2::WebApp](https://github.com/htgt/LIMS2-WebApp) test fixture data.

## LIMS2 Fixture Data Overview

Originally all the LIMS2::WebApp tests were run using one universal set of fixture data, currently most tests are still run against this [legacy test data](https://github.com/htgt/LIMS2-WebApp/blob/devel/root/static/test/fixtures/legacy/10-load-fixture-data.sql) but you should try to use custom fixture data when writing new tests.

The custom data takes a form of multiple csv files, one for each table you need data for, stored in the
fixture data folder corresponding to the test class you are working on. For example if you were working on
the LIMS2::Model::Plugin::Crispr module the custom fixture data would be in the following folder:

    LIMS2-WebApp/root/static/test/fixtures/LIMS2/t/Model/Plugin/Crispr

## Test Database Tasks

Helper methods to carry out following tasks on a LIMS2 test database.
Module that does all the work is [LIMS2::Utils::TestDatabase](https://github.com/htgt/LIMS2-Utils/blob/master/lib/LIMS2/Util/TestDatabase.pm).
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

:exclamation: **NOTE** You may have to update the `%TABLE_NAMES` hash in LIMS2::Utils::TestDatabase to add any new tables.

## Fixture Data Generation
There are multiple fixture data generation methods, each dealing with different sets of data. The 'generation'
of test data is really the copying of some already existing data from a LIMS2 database.

Base class for all modules: [LIMS2::Utils::FixtureDataLoad](https://github.com/htgt/LIMS2-Utils/blob/master/lib/LIMS2/Util/FixtureDataLoad.pm).

For all the methods below you must provide a source database and a destination database ( e.g. LIMS2_LIVE :arrow_right: LIMS2_TEST ).

Common options for scripts:
* --source-db : where to copy data from ( defaults to LIMS2_LIVE )
* --dest-db : where to copy data to ( e.g. LIMS2_TEST )
* --persist  : persist data to destination db ( if not set everything is rolled back within a transaction )

### Plate and Wells
Given a plate will attempt to copy all the wells on the plate from the source to the destination
database, recursivly copies all the wells ancestors ( including the base design or crispr ).
Module:  [LIMS2::Utils::FixtureDataLoad::PlateAndWells](https://github.com/htgt/LIMS2-Utils/blob/master/lib/LIMS2/Util/FixtureDataLoad/PlateAndWells.pm).
Script: [fixture_data_plate_wells.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/fixture_data_plate_wells.pl)

```bash
fixture_data_plate_wells.pl --plate SEP0029_7 --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

You can optionally specify a well name to just import that well and its ancestors.

```bash
fixture_data_plate_wells.pl --plate SEP0029_7 --well A01  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

:exclamation: **NOTE** The module could deal with all the process types at the time of writing but it will not
be able to deal with any new process types without some modifications. To do this you will need to add
a new subroutine to LIMS2::Utils::FixtureDataLoad::PlateAndWells for any new process types.

### Crispr and Crispr Pairs
Copies over a crispr or crispr pair. Currently the abilty to copy over a crispr group has not been added though it should be easy to add this.
Module:  [LIMS2::Utils::FixtureDataLoad::Crisprs](https://github.com/htgt/LIMS2-Utils/blob/master/lib/LIMS2/Util/FixtureDataLoad/Crisprs.pm).
Script: [fixture_data_crisprs.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/fixture_data_crisprs.pl)

```bash
fixture_data_crisprs.pl --crispr 1234  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
fixture_data_crisprs.pl --crispr_pair 34  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

### Designs
Copies over a design, including all its oligos and genotyping primers.
Module:  [LIMS2::Utils::FixtureDataLoad::Designs](https://github.com/htgt/LIMS2-Utils/blob/master/lib/LIMS2/Util/FixtureDataLoad/Designs.pm).
Script: [fixture_data_designs.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/fixture_data_designs.pl)

```bash
fixture_data_designs.pl --design 20032  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

### BAC Clones
Copy over BAC clones, for mouse :mouse:.
Module:  [LIMS2::Utils::FixtureDataLoad::Bacs](https://github.com/htgt/LIMS2-Utils/blob/master/lib/LIMS2/Util/FixtureDataLoad/Bacs.pm).
Script: [fixture_data_bacs.pl](https://github.com/htgt/LIMS2-Utils/blob/master/bin/fixture_data_bacs.pl)

```bash
fixture_data_bacs.pl --bac RP24-270K21  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

## Usage Example

### Loading Well Data
In this example we are creating some test fixture data based around a PIQ plate well. The tests are for a new utility module LIMS2::Model::Util::Foo.

These are the following steps you need to take:

1 Setup a clean LIMS2 test database, it only has the current reference data in it:

```bash
fixture_data_helper.pl --db LIMS2_SP12 --clean
```

2 Now copy over the assembly well along with all this ancestors plus linked design and crisprs.

```bash
fixture_data_plate_wells.pl --plate PIQ_HUEDQ0015 --well D02  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

3 Now dump the data to the correct test fixture data folder so the test class for the LIMS2::Model::Util::Foo module can load the data.

```bash
fixture_data_helper.pl --db LIMS2_SP12 --dump ~/workspace/LIMS2-WebApp/root/static/test/fixtures/LIMS2/t/Model/Util/Foo
```

### Modify Current Custom Test Data
Lets say you want to add more test fixture data for a already existing test class, in this example we will use
LIMS2::Model::Util::Crispr.

1 Setup a clean LIMS2 test database, it only has the current reference data in it:

```bash
fixture_data_helper.pl --db LIMS2_SP12 --clean
```

2 Load up the current test class data into your database.

```bash
fixture_data_helper.pl --db LIMS2_SP12 --class LIMS2::Model::Util::Crispr
```

3 Now add any new data you want, for example a new crispr.

```bash
fixture_data_crisprs.pl --crispr 1234  --dest-db LIMS2_SP12 --source-db LIMS2_LIVE --persist
```

4 Now dump the new data out into the appropriate folder, it will overwrite the old csv files.

```bash
fixture_data_helper.pl --db LIMS2_SP12 --dump ~/workspace/LIMS2-WebApp/root/static/test/fixtures/LIMS2/t/Model/Util/Crispr
```

### Other Data
You may want test data that is not covered by the helper modules, in this case you have a few options:
* If its useful add another module to the LIMS2::Utils::FixtureDataLoad namespace to automate the process for yourself and anyone wanting to do this in the future :godmode:
* Use another method to populate the data into your test database ( custom script / LIMS2 API ) :suspect:
* Put the data in manually via SQL insert statments :rage4:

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
Fixture data generation methods for:
* Plate ( and wells ), including all ancestor wells
* crispr and crispr_pair data
* design data
* bac clone data


## Issues
* Need to keep the process type subroutines up to data in  PlateAndWells
* Update `%TABLE_NAMES` to be able to dump table data

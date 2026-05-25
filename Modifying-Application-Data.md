#Overview

The content of the applications is partly based on JSON data shared between the front ends and the back ends.

The following table shows you where the data is located.

| Application | Deployment mode  | Location |
| --          | ---              | ---      |
| IT Help     | Development      | $TICKETWEB_REPO_ROOT/apps/ithelp/src/ticketweb_apps_ithelp/shared-data/init_data.json |         |
|             | Production       | /var/lib/ticketweb/<build_id>/apps/ithelp/init_data.json         |
| Reporting   | Development      | $TICKETWEB_REPO_ROOT/apps/ithelp/src/ticketweb_apps_reporting/shared-data/init_data.json |           |
|             | Production       | /var/lib/ticketweb/<build_id>/apps/reporting/init_data.json         |

In the above table, the meaning of _$TICKETWEB_REPO_ROOT_ is described [here](Setting-up-the-development-environment), and the meaning of <build_id> is described [here](Setting-up-a-production-environment).

If the deployment mode is "Development" you will be changing actual source code in local repository. If the deployment mode is "Production" you will only be changing installed data. When deploying in production mode, upon reinstall (possibly because of an update), if the source data files don't match the existing data files, no overwrite will occur. Instead the new file will still be installed, but the suffix _.new_ will be appended to it. This is so you don't accidentally undo changes that you made to production data.

After modifying the data, you don't have to do any server restarts (either in development or production), because the server re-loads this data on every http request. Furthermore, you don't have to rebuild the front end, since the web-browser re-loads the data on every page fetch. However, because of how browsers cache data behind the scenes, a user may have to wait a minute or two before page reloading will actually have an effect.

# Examples

## Adding the _Junior Awards Officer_ position the _Student Awards/Donor Relations_ category.

Supposing that you wanted to add the _Junior Awards Officer_ position to the _Student Awards/Donor Relations_ category in the _Please select employee position_ tree, you would do the following:

1. Open up the _IT Help App_ data file for editing (the location is indicated in the table above).
2. Add the following dictionary item to the top level _xlat_ dictionary:
   ```json
   "jun_awd_officer": "Junior Awards Officer"
   ```
3. In the _org_tree/awd/donor_relations_ dictionary add the following entry:
   ```json
   "jun_awd_officer": []
   ```
After you have completed the above steps, you are done. No server restarts are required, but you may have to wait five minutes because browsers sometimes cache this type of data and may not refresh it immediately.

## Adding a _Certificates_ option to the _Faculty of Health Sciences (FHS)_ subsection of the _Programs and Plans_ section of the _Student data request_ in the _Reporting_ app.

To make this modification follow these steps:
1. Open up the _IT Help App_ data file for editing (the location is indicated in the table above).
2. Add the following entry to the _faculties_student_/FHS/progs_ dictionary:
   ```json
   "certs":{
          "longhand": "Certificates",
          "extension": {
               "heading": "Certificate Selection",
               "extension_type": "some_all"
           }
   }
   ```
   After completing the above two steps, no server restart of any kind is required. The _extension_type_ of _some_all_ means that the user will be able to choose "Select All" or enter in a custom selection. The alternative to _some_all_ is just "some" where the user can only enter in a manual selection.


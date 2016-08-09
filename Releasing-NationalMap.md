Here is the process that we use at Data61 to release a new version of NationalMap to Geoscience Australia.

## Configure your Amazon Web Services credentials

You need:
* Access to the nationalmap account on AWS.
* Appropriate AWS credentials configured in a `nationalmap` profile so that you can upload files to S3 and deploy a CloudFormation stack.

## Release TerriaJS

NationalMap releases should always use an official version of TerriaJS released on npm.  To publish a new version of TerriaJS to npm, you'll need to be listed as a collaborator [here](https://www.npmjs.com/package/terriajs).  Existing collaborators can add new ones.  Then:

* Checkout and pull master.
* Bump the version number in `package.json`.  Follow [semver](http://semver.org/).
* Review and edit CHANGES.md.  It can be helpful to diff against the last version to verify that all the changes made it into the right section.  Make sure the section name matches the version you set in `package.json` above.
* Commit and push your changes.  Directly to master is fine.
* `rm -rf wwwroot/build`
* Make sure you don't have any changes in your working directory.
* `npm publish`

The above will publish a new version to npm and also tag that version on GitHub.

## Prepare NationalMap on GitHub

* Update `package.json` to refer to the new version of TerriaJS that you published above.  Verify that both NationalMap and TerriaJS use the same version of terriajs-cesium and react.  Usually you'll update NationalMap to match TerriaJS.

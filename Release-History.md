### [v18.0.0](https://github.com/dpla/exhibitions/releases/tag/v18.0.0)
* Update and improve metadata overlay on DPLA story and theme pages
  * Add link to view item in portal [(#7661)](https://issues.dp.la/issues/7661)
  * Add Standardized Rights field (MAPV3.1 compatible) [(#7662)](https://issues.dp.la/issues/7662)
  * Replace Data Provider field with Contributing Institution field (MAPV3.1 compatible) [(#7628)](https://issues.dp.la/issues/7628)
  * Parse api return values that are in Array format [(#7659)](https://issues.dp.la/issues/7659)
  * Move logic from story and theme views to DPLA helper [(#7652)](https://issues.dp.la/issues/7652)

Starting with Release v18.0.0, release names will follow the [Semantic Versioning](http://semver.org/) standard.

### [v17.0](https://github.com/dpla/exhibitions/releases/tag/v17.0)
* Privileged manually entered metadata for items with hasVersion ([#7561](https://issues.dp.la/issues/7561))

### v16.1 
* Added Tutorials to Help menu ([#7566](https://issues.dp.la/issues/7566))

### v16.0
* Fixed pagination issues. ([#7558](https://issues.dp.la/issues/7558))
* Added note to README.md about log file.
* Fixed config file and log file that were committed to the repo.
* Added .gitignore in `application/config`.

**Upgrading to 16.0:**
* Back up `application/config/config.ini`!  If you do a `git checkout` or `git pull` to this release, it will remove this file.
* Optionally, back up `application/logs/errors.log`.
* After you have upgraded the code, copy the backed-up `config.ini` back into place.
* Create a new empty file `application/logs/errors.log`.
 
### v15.0
* Attempted pagination fix

### v14.0
* Add new navigation for DPLA WordPress information architecture changes

### v13.0 
* Replace outdated Google Analytics plugin with slightly modified version of [Wayne Graham's plugin](https://github.com/waynegraham/omeka-google-analytics) - fixes [#6673](https://issues.dp.la/issues/6673)

### v12.0
* Replace ZoomIt with OpenSeadragon [(#6511)](https://cyber.law.harvard.edu/projectmanagement/issues/6511)
* Fix Omeka's ability to autopopulate metadata in exhibit views from the API [(#7100)](https://issues.dp.la/projectmanagement/issues/7100)
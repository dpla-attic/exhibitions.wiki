### As of Jul 6, 2016, release notes can be found in the [Changelog](https://github.com/dpla/exhibitions/blob/develop/Changelog.md).

### [v18.1.3](https://github.com/dpla/exhibitions/releases/tag/v18.1.3) - Apr 2, 2016

* Update menu

### [v18.1.2](https://github.com/dpla/exhibitions/releases/tag/v18.1.2) - Dec 7, 2015

* Update menu

### [v18.1.1](https://github.com/dpla/exhibitions/releases/tag/v18.1.1) - Oct 20, 2015

* Fix education outreach link

### [v18.1.0](https://github.com/dpla/exhibitions/releases/tag/v18.1.0) - Oct 20, 2015

* Add Education menu

### [v18.0.14](https://github.com/dpla/exhibitions/releases/tag/v18.0.14) - Oct 5, 2015

* Changes to top-level menu items (fixes [#8054](https://issues.dp.la/issues/8054))

### [v18.0.13](https://github.com/dpla/exhibitions/releases/tag/v18.0.13) - Sep 10, 2015
* Edit nav menu (fixes [#7988](https://issues.dp.la/issues/7988))

### [v18.0.12](https://github.com/dpla/exhibitions/releases/tag/v18.0.12) - Aug 28, 2015
* Edit nav menu (fixes [#7895](https://issues.dp.la/issues/7895))

### [v18.0.11](https://github.com/dpla/exhibitions/releases/tag/v18.0.11) - June 10, 2015
* Fix word wrap on lefthand sidebar (task [#7824](https://issues.dp.la/issues/7824))

### [v18.0.10](https://github.com/dpla/exhibitions/releases/tag/v18.0.10) - June 9, 2015
* Fix theme menu layout (task [#7818](https://issues.dp.la/issues/7818))

### [v18.0.9](https://github.com/dpla/exhibitions/releases/tag/v18.0.9) - May 22, 2015
* Change nav link

### [v18.0.8](https://github.com/dpla/exhibitions/releases/tag/v18.0.8) - May 18, 2015
* Remove extra paragraph tag from citation

### [v18.0.7](https://github.com/dpla/exhibitions/releases/tag/v18.0.7) - May 14, 2015
* Change nav link

### [v18.0.6](https://github.com/dpla/exhibitions/releases/tag/v18.0.6)
* Revert "Modified UsersController to set cache-cancelling cookie for proxy

### [v18.0.5](https://github.com/dpla/exhibitions/releases/tag/v18.0.5)
* Add citation to exhibit using description field

### [v18.0.4](https://github.com/dpla/exhibitions/releases/tag/v18.0.4)
* Update DPLAfest 2015 link

### [v18.0.3](https://github.com/dpla/exhibitions/releases/tag/v18.0.3)
* Update DPLA 'Get Involved' nav
* Change licensing information

### [v18.0.2](https://github.com/dpla/exhibitions/releases/tag/v18.0.2)
* Increase max upload size to 25M (task [#7703](https://issues.dp.la/issues/7703), pull request [#23](https://github.com/dpla/exhibitions/pull/23))

### [v18.0.1](https://github.com/dpla/exhibitions/releases/tag/v18.0.1)
* Add "GIF IT UP" link to "Get Involved" menu (task [#7721](https://issues.dp.la/issues/7721), pull request [#25](https://github.com/dpla/exhibitions/pull/25))
* Add "Bookshelf" link to footer (task [#7601](https://issues.dp.la/issues/7601), pull request [#24](https://github.com/dpla/exhibitions/pull/24))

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
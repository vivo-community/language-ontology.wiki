## development Process

## Build Process

The figure below shows the files and processes that are used to create `lang.owl`.
![development and build process](https://github.com/mconlon17/language-ontology/blob/master/src/images/Lang%20build%20process.png)
*Figure 1. Build processes for `lang.owl` Hand-edited files (green) are merged with temporary files (grey) resulting from the processing of registry authority and non-project files (yellow).*

## Release process

*Note: We haven't had a release yet*

Language ontology releases are denoted by the date of their release, as per OBO standards.  The Language Ontology does not use version numbers.

1. `src/ontology/prepare-release.sh` is run to create the artifacts, including lang.owl, variants, and reports.
1. The Github repository is updated and the release tagged with the release date.
1. Release notes are prepared in this wiki.
1. The release is communicated.
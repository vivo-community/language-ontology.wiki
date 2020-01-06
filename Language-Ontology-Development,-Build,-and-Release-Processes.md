## Development Process

The Language Ontology development process is evolving.  Here's what it might look like:

1. Developers and the public open issues in this repository.
1. Developers fork this repository.
1. Developers make improvements to the hand-edited files (green in Figure 1 below) using an editor of their choice -- protégé or other.
1. Changes can be tested by developers by running `src/ontology/build.sh` on their forked repository.
1. Developers should correct any validation errors found during the build process.
1. Developers develop pull requests based on their edits.
1. Pull requests are discussed and merged by the maintainers.

## Build Process

The figure below shows the files and processes that are used to create `lang.owl`.
![development and build process](https://github.com/mconlon17/language-ontology/blob/master/src/images/Lang%20build%20process.png)
*Figure 1. Build processes for `lang.owl` Hand-edited files (green) are merged with temporary files (grey) resulting from the processing of registry authority and non-project files (yellow).*

The python elements of the build process must be run by hand for now.  These elements create temporary files which are used in the build process.

A build incorporating hand edits and the temporary files as shown in Figure 1 can be created using `src/ontology/build.sh` which merges the elements together and creates `lang.owl`.  Validations are run by the build process.

## Release process

*Note: We haven't had a release yet*

Language ontology releases are denoted by the date of their release, as per OBO standards.  The Language Ontology does not use version numbers.

When the maintainers decide to create a new release, they will:

1. Run `src/ontology/prepare-release.sh` to create the artifacts, including lang.owl, variants, and reports.
1. This Github repository is updated and the release tagged with the release date.
1. Release notes are prepared in this wiki.
1. The release is communicated.
## Major Classes
* Shipment (`lib/shipment.rb`)
Responsible for the part of the filesystem that encompasses a "shipment" of works that occupy a chunk of the filesystem. Inside the shipment there is one directory per _object_ (i.e., volume). By default each object has one level of hierarchy: a single directory named for the object's barcode. Subclasses like `DLXSShipment` have a nested hierarchy with a facility to translate bidirectionally between filesystem subpath and _object identifier_ (`objid`).

  The class is responsible for creating and populating a `source/` directory with an original copy of the shipment's contents. It can also create temporary directories on behalf of stages that need a place for file conversion intermediates.

  `shipment.metadata` is a Hash mainly used for recording fixity data.

* Processor (`lib/processor.rb`)
This class runs the show for a single shipment, around which it creates a `Shipment` object and tells it to do the necessary setup.
It then creates the stages indicated by its configuration file(s) and command-line options. Before running the stages, it constructs an `Agenda` object which encapsulates the stages and objids it needs to run. It then passes the relevant part of the agenda to each stage in turn.

* Stage (`lib/stage.rb` with subclasses in `lib/stage/`)
A discrete unit of work in processing workflow. `Stage` is meant to be subclassed. The main entry point is the `run!` method which does setup and in turn calls the `run` method required of subclasses. `Stage` provides a `Shipment` (and various wrappers around `Shipment` methods) to subclasses, as well as a `ProgressBar` instance.

* Config (`lib/config.rb`)
Handles merging command-line options and YAML config files. Exposes a Hash-style interface to a data structure merged from config files and command-line options.

* Agenda (`lib/agenda.rb`)
A list of objids to processed, as well as a list of stages to be run. Created by `Processor` and updated each time a stage is run. If an error is encountered for a particular objid, that objid is removed from the agenda for subsequent stages. Instances are typically initialized with "everything"; however, in cases where there have been errors detected, only objids that have had fixity changes in the `source/` directory (that is, some problem has been corrected) are added to the agenda for reprocessing. A failed shipment with no updated files will produce an empty agenda and do essentially nothing.

## `status.json`
`Processor` creates this file at the top level of the shipment. The `Shipment` (mainly for its fixity metadata) and ordered list of `Stage`s are serialized here. If any stages have encountered errors in the course of running against the shipment, they are saved as part of the object. The `Config` instance used for running the workflow is also serialized into this file (to eliminate the need for particular command-line options when re-running or when using the `query.sh` program.)

## Stages
### Preflight
* Creating and populate `source` directory -- if it doesn’t exist already -- for image masters.
* Make sure TIFF files conform to 8.3 lowercase convention, e.g., “00000001.tif”
* Warn/remove `Thumbs.db` and `.DS_Store files`
* Error on any other type of file except `status.json`
* Run well-formedness check on object ids (for non-DLXS objects this is a Luhn check)
* There must be at least one object directory, and each must contain one or more files.

### Pagination Check
Detect skipped and (shouldn’t happen) duplicate pagination.

### Tagger
Uses the external `tiffset` program (via `lib/tiff.rb`) to add metadata to all TIFF files in the shipment.
* Sets 274 orientation (set to ‘1’) and 315 artist (sets to `dcu`) tags by default.
* Supports options like `--tagger-scanner=copibookv` and `--tagger-software=limb` for further customization. See `lib/tag_data.rb` for a complete list of artist/make/model/software codes.

### Compressor
Compresses bitonal TIFF files and converts contone TIFF files to JPEG2000. This is a complex class with heavy reliance on third-party executables: `tiffinfo`, `tiffset`, `exiftool`, ImageMagick, Kakadu.

### Postflight
* JHOVE validation by means of the Perl script pointed at by configuration key `feed_validate_script`.
* Check objid list against list in metadata to make sure nothing was deleted in the course of processing.
* Fixity check with SHA checksums of each file in `shipment_directory/source` against shipment metadata (from `Preflight`) for added/removed/modified source files.

## Testing
The test directory contains a Ruby Minitest suite. `test_helper.rb` contains a facility for creating test shipments based on a simple minilanguage using minimal TIFF and JP2 fixtures.
```
> bundle exec rake test
> bundle exec rubocop
```

### Running on `tang`
The shell scripts `{process.sh, query.sh, shipments.sh}` should hide the slight complexity of using Bundler from outside the RSVP directory. You should be able to call them from anywhere. Thus…
```
> /l1/dev/moseshll/rsvp/process.sh /path/to/shipment/to/process
> /l1/dev/moseshll/rsvp/query.sh /path/to/shipment/to/query
```

## Next Steps
Vendor Validation (https://tools.lib.umich.edu/confluence/display/DCC/Vendor+shipment+processing)

The first script selects 10% of images for visual QC and copies everything to a second validation directory. I think this can be left as-is for now.

The second script updates date time metadata format (this functionality is no longer needed, as the vendor specs have been updated) and runs jhove validation to make sure that images (compressed tiffs and jp2s) conform to ingest specs.

It would be helpful for this second script to output to the same type of status file as in-house image processing, for tracking purposes.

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
Handles merging command-line options and YAML config files. Exposes a Hash-style interface to a data structure merged from config files and command-line options. The Ruby source file has an in-depth description of the class, which will not be reproduced here.

* Agenda (`lib/agenda.rb`)
A list of objids to be processed, as well as a list of stages to be run. Created by `Processor` and updated each time a stage is run. If an error is encountered for a particular objid, that objid is removed from the agenda for subsequent stages. Instances are typically initialized with "everything"; however, when a previous run detected an error (and recorded it in `status.json`), only objids that have had fixity changes in the `source/` directory (that is, some problem has presumably been corrected) are added to the agenda for reprocessing. A failed shipment with no updated files will produce an empty agenda and do essentially nothing.

## `status.json`
`Processor` creates this file at the top level of the shipment. The `Shipment` (mainly for its fixity metadata) and ordered list of `Stage`s are serialized here. If any stages have encountered errors in the course of running against the shipment, they are saved as part of the object. The `Config` instance used for running the workflow is also serialized into this file (to eliminate the need for particular command-line options when re-running or when using the `bin/query` program.)

## Stages
### Preflight
* Verifies that the shipment contains at least one objid and records objids in `shipment.metadata[:initial_barcodes]`
* Iterates non-directory files at the shipment's top level and deals with those that can be ignored or deleted, anything else causes an error.
* Run well-formedness check on each objid (for non-DLXS objects this is a Luhn check).
* Iterates each objid directory checking for unknown (non-ignorable, non-deletable, non-image) files or directories. TIFF and JP2 files must conform to 8.3 lowercase naming convention.
* Bails out if an error is detected at this point.
* Creates and populates `source` directory -- if it doesn’t exist already -- for image masters.

### Pagination Check
Detect skipped and (shouldn’t happen) duplicate pagination.

### Tagger
Uses the external `tiffset` program (via `lib/tiff.rb`) to add metadata to all TIFF files in the shipment.
* Sets 274 orientation (set to `1`) and 315 artist (sets to `dcu`) tags by default.
* Supports options like `--tagger-scanner=X` and `--tagger-software=X` for further customization. See `lib/tag_data.rb` for a complete list of artist/make/model/software codes.

### Compressor
Compresses bitonal TIFF files and converts contone TIFF files to JPEG2000. This is a complex class with heavy reliance on third-party executables: `tiffinfo`, `tiffset`, `exiftool`, ImageMagick, Kakadu.

### Postflight
* Runs JHOVE against each objid (config key `feed_validate_script` points to the Perl code in the [HathiTrust `feed` repo](https://github.com/hathitrust/feed)).
* Checks `shipment.metadata[:initial_barcodes]` objid list to make sure nothing was deleted in the course of processing.
* Runs fixity check with SHA checksums of each file in `source` against shipment metadata (from `Preflight`) for added/removed/modified source files.

## Testing
The test directory contains a Ruby Minitest suite. `test/test_shipment.rb` contains a facility for creating test shipments based on a simple minilanguage using minimal TIFF and JP2 fixtures.
```
> bundle exec rake test
> bundle exec rubocop
```

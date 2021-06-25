## Major Classes
* Shipment (`lib/processor.rb`)
_Note: internal details of this class are in flux as we work toward DLXS support._
Responsible for the part of the filesystem that encompasses a "shipment" of works that occupy a chunk of the filesystem. This class is responsible for creating and populating a `source/` directory with an original copy of the shipment's contents. Inside the shipment there are "barcodes" (directories, or sequences of directories in the case of DLXS shipments, or indeed any  scheme that can be translated bidirectionally between filesystem objects and volume identifiers). The `Shipment` class can also create temporary directories on behalf stages that need a place for file conversion intermediates.

`shipment.metadata` is a Hash mainly used for recording fixity data.

* Processor (`lib/processor.rb`)
This class runs the show for a single shipment, around which it creates a `Shipment` object and tells it to do the necessary setup, if any.
It then creates the stages indicated by its configuration file(s) and command-line options. Before running the stages, it constructs an `Agenda` object which encapsulates the stages and barcodes it needs to run. It then passes the relevant part of the agenda to each stage in turn.

* Stage (`lib/stage.rb` with subclasses in `lib/stage/`)
A discrete unit of work in processing workflow. `Stage` is meant to be subclassed. The main entry point is the `run!` method which does setup and in turn calls the `run` method required of subclasses. `Stage` provides a `Shipment` (and various wrappers around `Shipment` methods) to subclasses, as well as a `ProgressBar` instance.

## Stages
* Preflight
It’s this stage’s responsibility for creating and populating the source directory -- if it doesn’t exist already -- to store image masters. This is the first step in the process.
Make sure TIFF files conform to 8.3 lowercase convention, e.g., “00000001.tif”
Warn/remove Thumbs.db and .DS_Store files
Error on any other type of file except status.json (review just_do_everything.sh list of exceptions -- do we wish to maintain any/all of these? -- {aiim.tif aiim.jp2 notes.txt rit.tif checksum.md5 prodnote.tif})
Run Luhn check on all barcode directories (TODO: make a test case for non-numeric characters in the barcode. Also see https://tools.lib.umich.edu/confluence/display/DCC/Process+for+UM+digitization+projects+bound+for+HT)
There must be at least one barcode directory, and each must contain one or more files. A barcode directory must not contain any directories.
We can call tiffinfo here and store the value (either the whole output or fields of interest) for later use by tagging stages or in a UI, especially if we want to do something more elegant with scanner/software tagging/display.

* Pagination Check
Detect skipped and (shouldn’t happen) duplicate pagination. May need to have a way to skip a stage like this -- or some part of its behavior -- for processing single-page replacements. Something like --disable pagination-check on the command line.

* Tagger
As of the GitHub step, only the 274 orientation (set to ‘1’)  and 315 artist tags are set. Some now-legacy code will need to be resurrected if some variation on the existing three-step extraction/conversion/tagging procedure is needed.
Now supports invocations like ./process.rb --scanner=copibookv --software=limb shipment_dir for non-interactive run. Should error out if called non-interactively without these flags as the script will just stall looking for user input (I don’t know how to detect non-interactive use at this stage, leaving it as a note for later. I don’t think automation is on the docket for this round of development.). This is probably something that can be discussed later. 
It may be that tag extraction can be done in Preflight and queried, maybe presented in a special UI. It would also save us an additional shellout to tiffinfo if it’s done once in preflight and the output either stored or used within that stage.

* Compressor
Ruby derivative of process-tiffs.sh
Optionally, create checksum.md5 in each barcode directory. The current codebase does this, but probably is not needed at this early stage and can be commented out.

* Postflight
JHOVE validation via Perl, using path to /l/local/feed/bin/validate_images.pl in config/config.yml
Every sanity check under the sun can be introduced here as needed. See https://github.com/hathitrust/ht_sip_validator
Check barcode list against list in metadata to make sure nothing was deleted in the course of processing.
Compare SHA checksums of each file in shipment_directory/source against shipment metadata (from Preflight) for added/removed/modified source files.



## Testing
The test directory contains a Ruby Minitest suite. test_helper.rb contains a facility for creating test shipment directories based on a simple minilanguage using TIFF and fixtures for the actual content. Code coverage is currently about 95% at time of writing.

### Testing on tang
The repo on tang is now checked out from GitHub and will be kept synchronized when updates are merged in.

There are two shell scripts, /l1/dev/moseshll/rsvp/{process.sh, query.sh}, that should hide the slight complexity of using bundler with the Ruby scripts. You should be able to call them from anywhere. query.sh is a wrapper around the query command, and process.sh wraps process. (I will be adding the .rb extension soon in an update so they get added to the testsuite automatically.) Thus…

/l1/dev/moseshll/rsvp/process.sh /path/to/shipment/to/process
/l1/dev/moseshll/rsvp/query.sh /path/to/shipment/to/query

Real example:
cd /l1/dev/moseshll/rsvp
.query.sh ../dcu_examples/ark+\=28722\=h2280530x

## Next Steps
Flesh out testsuite (within reason)
Store barcode metadata (as part of a “metadata” section of the status.json struct perhaps) for Postflight to check for missing material.
Run JHOVE under Perl (feed repository) scaffolding.
Split off query script -- that’s our API for nice display
Maybe find some weird TIFFS (now looking at some of the examples in /l1/dev/moseshll/dcu_examples)
Think about GitHub
Run against real-world examples on tang
Create derivatives alongside masters within the shipment directory. (And for peace of mind consider running an optional checksum on the masters to make sure they are not inadvertently modified by any of the scripts.)
Organize error messages by using barcode-aware error objects (GitHub #23)
Rewrite processing logic to abort at the barcode level instead of at the stage level (GitHub #25)
Rewrite reprocessing logic to run on only the stages and barcodes needed to completely process a shipment, and none that have already succeeded (GitHub #25 or derivative)
Interface existing vendor validation with status file, for tracking and querying
(Later in the year) consider Sinatra as a lighter-weight alternative to Rails for running a web application.

## Vendor Validation (as part of next steps)

https://tools.lib.umich.edu/confluence/display/DCC/Vendor+shipment+processing

The first script selects 10% of images for visual QC and copies everything to a second validation directory. I think this can be left as-is for now.

The second script updates date time metadata format (this functionality is no longer needed, as the vendor specs have been updated) and runs jhove validation to make sure that images (compressed tiffs and jp2s) conform to ingest specs.

It would be helpful for this second script to output to the same type of status file as in-house image processing, for tracking purposes.

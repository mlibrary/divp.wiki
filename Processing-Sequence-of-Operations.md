_Note: Please see the usage screen for `bin/process` for a summary of command-line options._

`bin/process` is the program that exposes the bulk of RSVP functionality. The most common use case is end-to-end processing of one or more shipments. The following is the sequence of events that occurs when the binary is called without parameters:

- A Processor object is initialized with the shipment directory.
  - A `Shipment` object is created for the passed-in directory.
  - The shipment directory's `status.json` file, if it exists, is parsed.
- The `Processor`'s `run` method is called
  - If any files in the `<shipment>/source` directory have changed (since last invocation), those modified object directories are copied in.
  - The processor creates an `Agenda` object (by default containing all object ids in the shipment) which is essentially a list of object ids.
  - Each stage in the configuration file is initialized and the `#run!` method is called with that stage's part of the agenda. _Note: this happens even if the agenda is empty._
- The processor's `#finalize` method is called to finalize the shipment (remove the `source` directory) if possible.
- The processor's `#write_status_file` method writes `status.json` to the shipment directory, overwriting any existing file.
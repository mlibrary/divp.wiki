Inside `rsvp/bin` you will find:

- `jhove` Runs JHOVE validation on one or more directories (**not** necessarily shipments) and writes an error summary to a timestamped `jhov e_<timestamp>_errors.txt` file in the current directory. With the `-v` option writes the raw JHOVE output without deduplication or reformatting.
- `process` Runs the full RSVP processing pipeline on one or more shipments. See the usage summary (`bin/process -h`) and 
- `query`
- `shipment_mover.sh`
- `shipments`
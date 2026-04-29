# Basic Testing
There are both `minitest` tests and rspec tests. New tests should be done with `rspec`.

## Rspec
The `spec` directory contains the `rspec` tests. To run them:

```
docker compose run --rm app bundle exec rspec
```

## Minitest
The `test` directory contains a Ruby Minitest suite. `test/test_shipment.rb` contains a facility for creating test shipments based on a simple minilanguage using minimal TIFF and JP2 fixtures.

```
docker compose run --rm app bundle exec rake test
```

### `Shipment` Subclass Testing
`test/test_helper` contains a crude facility that generates parallel tests based on `Shipment` and its `DLXSShipment` subclass. Further subclasses should be added to the `generate_tests` class methods as they are created. Most or all of the `Stage` tests use this, so there is plenty of example code. Any class that interfaces with `Shipment` should be tested against all subclasses.


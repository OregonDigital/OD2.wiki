```
app
  assets
    stylesheets
      bulkrax_overrides.scss
  controllers
    concerns
      oregon_digital
        importer_controller_behavior
  factories
    bulkrax
      oregon_digital_object_factory
  helpers
    oregon_digital
      importer_helper
    bulkrax_helper #copied from Bulkrax::ApplicationHelper
  jobs
    bulkrax
      export_work_job
      exporter_job
    oregon_digital
      export_batch_job #based on Bulkrax::ExportWorkJob
      exporter_write_job
  matchers
    bulkrax
      csv_matcher
  models
    bulkrax
      concerns
        has_local_processing
    concerns
      bulkrax
        has_local_processing
  parsers
    bulkrax
      bagit_complex_parser #someday come back to this
      parser_export_record_set
        local_collection
        importer_with_file_set
    oregon_digital
      parser_export_record_set_behavior
  views
    bulkrax
      exporters
        _form #needed for local_coll
        show #needed for local_coll
      importers
        _csv_fields #needed for visibility options
        show #needed for verify buttons
  spec
    controllers
      bulkrax
        importers_controller_spec
    factories
      bulkrax_entries
      bulkrax_exporter_runs
      bulkrax_exporters
      bulkrax_importers
    parsers
      bulkrax
        csv_parser_spec
        parser_export_record_set_spec
        parser_export_record_set
          importer_with_file_set_spec
    views
      bulkrax
        exporters
          _form
        importers
          csv_fields
bin
  importer
config
  bulkrax_api
  routes #overridden
  initializers
    bulkrax
      #classes modified:
      ApplicationMatcher
      CsvEntry
      CsvFileSetEntry
      CsvCollectionEntry
      ParserExportRecordSet::Base
      CsvParser
      Exporter
      ImportersController
      ExportersController
      ObjectFactory
      ObjectFactoryInterface
      ScheduleRelationshipsJob
      CreateRelationshipsJob
      ApplicationParser
  environments
    production
    development
    test
```
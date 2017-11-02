## Install Postgresql
    $brew install postgresql
    $initdb -D db/postgres -U postgres
    $createuser -s -U postgres
## Setup the application database
`$RDS_USERNAME=postgres RDS_DB_NAME=postgres ACTIVE_JOB_QUEUE_ADAPTER=sidekiq bin/setup`
## Run Postgres
`$postgres -D db/postgres&`
## Run Fedora
`$fcrepo_wrapper&`
## Run SOLR
`$solr_wrapper&`
## Run Sidekiq
`$RDS_USERNAME=postgres RDS_DB_NAME=postgres ACTIVE_JOB_QUEUE_ADAPTER=sidekiq bundle exec sidekiq&`
## Run the Rails app
`$RDS_USERNAME=postgres RDS_DB_NAME=postgres ACTIVE_JOB_QUEUE_ADAPTER=sidekiq bundle exec rails s`

# Installation

1. Add ```gem 'oneclick_refernet', github: 'camsys/oneclick_refernet'``` to your gemfile.
1. Run ```bundle install```
1. Run ```rake oneclick_refernet:install:migrations```
1. Run ```rake db:migrate```
1. Run ```rake oneclick_refernet:load_database``` to pull the database from ReferNET. This will take a while.
1. Run ```rake sunspot:reindex``` after the database is loaded to index it for keyword search.

See [[https://github.com/camsys/oneclick-core/wiki/Developer-Setup-&-Notes#oneclick-refernet]] for ReferNET setup in the context of OneClick.
# Installation

1. Add ```gem 'oneclick_refernet', github: 'camsys/oneclick_refernet'``` to your gemfile.
1. Run ```bundle install```
1. Run ```rake oneclick_refernet:install:migrations```
1. Run ```rake db:migrate```
1. Run ```rake oneclick_refernet:load_database``` to pull the database from ReferNET. This will take a while.

See [[https://github.com/camsys/oneclick-core/wiki/Developer-Setup-&-Notes#oneclick-refernet]] for ReferNET setup in the context of OneClick.

# Keyword Search

OneclickReferNET uses the [[sunspot_rails|https://github.com/sunspot/sunspot]] gem for searching, which leverages the [[Solr|http://www.solrtutorial.com/solr-search-relevancy.html]] search engine.

After making changes to how searching is done, you may need to re-index the tables. Do this by running ```rake sunspot:reindex``` and ```rake sunspot:solr:restart```. This should be done automatically by the engine (in the `load_database` task) when mounted on another application.
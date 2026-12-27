### 0.9.1 (Next)

* [#78](https://github.com/mongoid/mongoid_fulltext/pull/78): Pin GitHub Actions to commit SHAs, and have Dependabot update ruby-gem-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* [#78](https://github.com/mongoid/mongoid_fulltext/pull/78): Update danger-pr-comment to 0.4.0 - [@dblock](https://github.com/dblock).
* [#78](https://github.com/mongoid/mongoid_fulltext/pull/78): Upgrade ruby-gem-release to 0.12.0 - [@dblock](https://github.com/dblock).
* Your contribution here.

### 0.9.0 (2026/11/24)

* [#75](https://github.com/mongoid/mongoid_fulltext/pull/75): Ignore `vendor/bundle` so the release workflow's clean-checkout check passes after `bundler-cache` installs gems - [@dblock](https://github.com/dblock).
* [#71](https://github.com/mongoid/mongoid_fulltext/pull/71): Release with ruby-gem-release from a manually dispatched GitHub Actions workflow using RubyGems Trusted Publishing, with dry runs - [@dblock](https://github.com/dblock).
* [#70](https://github.com/mongoid/mongoid_fulltext/pull/70): Fix scoped searches ignoring criteria on document ids with Mongoid 7.0 and older - [@dblock](https://github.com/dblock).
* [#68](https://github.com/mongoid/mongoid_fulltext/pull/68): Cover candidate-budget boundaries and combine coverage from actual legacy and modern drivers - [@dblock](https://github.com/dblock).
* [#61](https://github.com/mongoid/mongoid_fulltext/pull/61): Support weighted fields with configurable maximum or summed field-score aggregation - [@dblock](https://github.com/dblock).
* [#60](https://github.com/mongoid/mongoid_fulltext/pull/60): Extract ngram calculation and index-definition planning for maintainability without changing model APIs or search behavior - [@tomasc](https://github.com/tomasc), [@dblock](https://github.com/dblock).
* [#59](https://github.com/mongoid/mongoid_fulltext/pull/59): Document and cover class-level indexing timeout options - [@dblock](https://github.com/dblock).
* [#52](https://github.com/mongoid/mongoid_fulltext/pull/52): Fix full-text index creation before any documents exist - [@dblock](https://github.com/dblock).
* [#58](https://github.com/mongoid/mongoid_fulltext/pull/58): Support localized fields with locale-tagged ngrams in one index collection; existing localized indexes must be rebuilt - [@tomasc](https://github.com/tomasc), [@dblock](https://github.com/dblock).
* [#57](https://github.com/mongoid/mongoid_fulltext/pull/57): Respect criteria and single-collection inheritance, skip dangling references, and apply result limits after filtering - [@tomasc](https://github.com/tomasc), [@dblock](https://github.com/dblock).
* [#56](https://github.com/mongoid/mongoid_fulltext/pull/56): Support Unicode-aware regular expressions for alphabets without enumerating characters - [@dblock](https://github.com/dblock).
* [#54](https://github.com/mongoid/mongoid_fulltext/pull/54): Insert ngrams in a batch per document index and continue past empty indexes - [@dblock](https://github.com/dblock).
* [#53](https://github.com/mongoid/mongoid_fulltext/pull/53): Support indexing array fields containing strings - [@dblock](https://github.com/dblock).
* [#55](https://github.com/mongoid/mongoid_fulltext/pull/55): Correct query ngram sampling to respect the configured limit and cover both ends of the query - [@dblock](https://github.com/dblock).
* [#51](https://github.com/mongoid/mongoid_fulltext/pull/51): Modernize CI through Ruby 4.0, Mongoid 9, and MongoDB 8 with real coverage, RuboCop 1.92, and fork-safe Danger workflows - [@dblock](https://github.com/dblock).
* [#45](https://github.com/mongoid/mongoid_fulltext/pull/45): Allow for class level ngram updates to not timeout - [@roykolak](https://github.com/roykolak).
* [#77](https://github.com/mongoid/mongoid_fulltext/pull/77): Upgrade danger-pr-comment to 0.3.0 from the `danger` organization and skip empty Danger report comments - [@dblock](https://github.com/dblock).
* [#72](https://github.com/mongoid/mongoid_fulltext/pull/72): Lint Markdown, YAML, and spelling with rubocop-md, rubocop-prose, rubocop-spellcheck, and rubocop-yaml in a separate Lint workflow, and clean up documentation - [@dblock](https://github.com/dblock).
* [#73](https://github.com/mongoid/mongoid_fulltext/pull/73): Run CI pushes only on the default branch, cancel superseded pull request runs, skip duplicate lint in the test matrix, and bound job times - [@dblock](https://github.com/dblock).

### 0.8.2 (2018/08/05)

* [#35](https://github.com/mongoid/mongoid_fulltext/pull/35): Mongoid 7 compatibility - [@tomasc](https://github.com/tomasc).

### 0.8.0 (2017/01/19)

* [#28](https://github.com/mongoid/mongoid_fulltext/pull/28): Moved to the mongoid organization - [@dblock](https://github.com/dblock).
* [#28](https://github.com/mongoid/mongoid_fulltext/pull/29): Compatibility with Mongoid 6 - [@dblock](https://github.com/dblock).
* [#28](https://github.com/mongoid/mongoid_fulltext/pull/28): Only testing on Ruby 2.3.1 and MongoDB 3.2 - [@dblock](https://github.com/dblock).
* [#31](https://github.com/mongoid/mongoid_fulltext/pull/31): Added danger, PR linter - [@dblock](https://github.com/dblock).

### 0.7.1 (2015/11/18)

* [#24](https://github.com/mongoid/mongoid_fulltext/pull/24): Fix: `undefined method 'create_indexes' for module 'Mongoid::Indexable::ClassMethods'` - [@dblock](https://github.com/dblock).

### 0.7.0 (2015/09/18)

* Compatible with Mongoid 4 and 5 - [@dblock](https://github.com/dblock).
* Rewritten .gemspec, removed Jeweler - [@dblock](https://github.com/dblock).
* Added RuboCop - [@dblock](https://github.com/dblock).

### 0.6.1 (2013/04/03)

* [#6](https://github.com/mongoid/mongoid_fulltext/pull/6): Upgrade to Mongoid ~> 3.0 - [@simi](https://github.com/simi).

### 0.6.0 (2012/07/16)

* [#2](https://github.com/mongoid/mongoid_fulltext/pull/2): Upgrade to Mongoid 3.0 - [@volmer](https://github.com/volmer).
* [#1](https://github.com/mongoid/mongoid_fulltext/pull/1): Fix: downcase destroys non-latin strings - [@netoneko](https://github.com/netoneko).

### 0.5.8 (2012/03/08)

* Fix: do not CGI.unescape inside fulltext search - [@dblock](https://github.com/dblock).
* Refactored array filter API, allowing for overriding filter query method - [@ethul](https://github.com/ethul).
* Fix: check for the existence of the Mongoid.logger before calling it in case it was configured to false - [@AaronH](https://github.com/AaronH).
* Added install instructions to Readme - [@Nerian](https://github.com/Nerian).

### 0.5.7 (2012/01/11)

* Added `reindex_immediately` option to suppress automatic reindexing - [@joeyAghion](https://github.com/joeyAghion).
* Fix: treatment of word separators, adding newlines, tabs and dashes into the set of default word separators - [@aaw](https://github.com/aaw).

### 0.5.4 (2011/11/08)

* Made full word and prefix bumps inversely proportional to the length of the string - [@aaw](https://github.com/aaw).

### 0.5.3 (2011/11/08)

* Added an option to index short prefixes of words - [@aaw](https://github.com/aaw).

### 0.5.2 (2011/11/05)

* Added the ability to index full words that are less than the ngram length and not stop words - [@aaw](https://github.com/aaw).

### 0.5.1 (2011/11/02)

* Reducing the score for a full-word match (these used to be counted multiple times for multiple occurrences) and adding a list of stopwords to the config. Stopwords aren't given a score boost when matched as full words - [@aaw](https://github.com/aaw).
* Added UTF8 downcasing - [@zepplock](https://github.com/zepplock).

### 0.5.0 (2011/10/11)

* Fix: inconsistet scoring words with the same length as the ngram length - [@aaw](https://github.com/aaw).

### 0.4.5 (2011/10/05)

* Added `update_if` config option to control when index updates occur - [@nickhoffman](https://github.com/nickhoffman).

### 0.4.4 (2011/08/31)

* Added `remove_accents` - [@tdp2110](https://github.com/tdp2110).

### 0.4.3 (2011/08/03)

* Fix: including `Mongoid::FulltextSearch` and not using it causes created_indexes to fail - [@dblock](https://github.com/dblock).

### 0.4.2 (2011/06/28)

* Delay-creating indexes in sync with how Mongoid creates indexes on normal collections - [@dblock](https://github.com/dblock).

### 0.4.1 (2011/06/27)

* Using `Mongoid.logger` for logging - [@dblock](https://github.com/dblock).
* Changed `ensure_index` to index in the background, avoid blocking booting app - [@dblock](https://github.com/dblock).

### 0.4.0 (2011/06/19)

* Removing all use of map-reduce - [@aaw](https://github.com/aaw).
* Support class name with module for example (Module::ClassConstantName) - [@steverandy](https://github.com/steverandy).

### 0.3.7 (2011/06/07)

* Added support for updating model indexes in bulk - [@dblock](https://github.com/dblock).

### 0.3.6 (2011/05/27)

* Skipping words that are shorter than the n-gram - [@dblock](https://github.com/dblock).
* Added `index_full_words` - [@dblock](https://github.com/dblock).
* Keeping max score of ngram in the ngram hash - [@dblock](https://github.com/dblock).

### 0.3.5 (2011/05/25)

* Added index on document_id for faster remove - [@dblock](https://github.com/dblock).
* Addeda way to return scored results - [@dblock](https://github.com/dblock).

### 0.3.4 (2011/05/16)

* Added support for array filters - [@dblock](https://github.com/dblock).
* Added support for Ruby 1.8.7 - [@dbussink](https://github.com/dbussink).

### 0.3.2 (2011/04/19)

* Exposing `update_ngram_index` and `remove_from_ngram_index` for fast bulk-updating the index - [@aaw](https://github.com/aaw).

### 0.3.1 (2011/04/14)

* Support for mongo versions >= 1.7.4 - [@aaw](https://github.com/aaw).

### 0.3.0 (2011/04/13)

* Adding the ability to define filters on an index - [@aaw](https://github.com/aaw).

### 0.2.0 (2011/04/13)

* Multiple indexes per model, removing internal indexes entirely - [@aaw](https://github.com/aaw).

### 0.1.1 (2011/04/11)

* Keep garbage in the index from blowing up `fulltext_search` - [@aaw](https://github.com/aaw).
* Indexing the results of `to_s` if no fields are provided - [@aaw](https://github.com/aaw).
* Adding a `before_destroy` callback for external indexes - [@aaw](https://github.com/aaw).

### 0.1.0 (2011/04/07)

* Initial public release - [@aaw](https://github.com/aaw).

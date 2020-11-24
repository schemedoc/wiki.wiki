# Documentation sources

## First-hand sources

RnRS standards -- TeX markup parser in progress under this schemedoc github organization

SRFI documents -- official S-expression-based metadata format/API planning in progress on [srfi-discuss mailing list](https://srfi-email.schemers.org/srfi-discuss). The [SRFI Explorations](https://github.com/srfi-explorations/) GitHub organization has code to support things hashed out on the mailing list.  

Indexes -- We're collecting the [signatures of all SRFIs](https://github.com/scheme-requests-for-implementation/srfi-common/blob/master/index/signatures.scm) manually, planning to create an index of all SRFI definitions.  The list is not yet##  complete.  Volunteers are welcome.  It would be great if someone would contribute compatible indexes of R6RS, R7RS, Snow, etc.  Please contact [Arthur A. Gleckler](srfi@speechcode.com), the current SRFI editor, if you'd like to help.

Implementations -- Ideally write an SRFI to specify a common documentation/metadata dump format for Scheme implementations. Would have to find a format that's as easy as possible for existing implementations. Ideally S-expression-based for easiest parsing, but whatever gets the most implementors on board is best.

Libraries -- No proposals for aggregating library documentation yet. Would be very useful. Ideas?

## Second-hand sources

[SchemeCrossReference](http://practical-scheme.net/wiliki/schemexref.cgi) wiki at practical-scheme.net collects a lot of metadata manually

The [Akku.scm](https://akkuscm.org/) package manager has a huge S-expression file listing exports and dependencies for all its packages: https://archive.akkuscm.org/archive/metadata.scm.xz Includes all [snow-fort](http://snow-fort.org/) packages.

[Vonuvoli Scheme's documentation directory](https://github.com/volution/vonuvoli-scheme/tree/development/documentation) has a great R7RS translation with S-expression metadata.

The [chez-srfi](https://akkuscm.org/packages/chez-srfi/) package provides most SRFIs -- cross-validate the exported symbols and arg lists with other sources.
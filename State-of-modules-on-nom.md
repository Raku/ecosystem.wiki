(please keep the list sorted)

# Working:
+ Acme::Meow
+ Benchmark
+ Benchmark::Plot
+ Digest::Sum
+ File::Tools
+ gamebase
+ HTTP::Easy
+ HTTP::Status
+ IO::Select
+ IoC
+ link-c
+ lolsql (but... but it has no tests!)
+ mandelbrot
+ Math::RungeKutta
+ MIME::Base64
+ Net::IRC::Bot
+ Pod::To::HTML
+ ppm
+ SCGI
+ SVG
+ SVG::Plot
+ Term::ANSIColor
+ Text::Tabs
+ Tree
+ ufo
+ XML::Writer

# Broken (failing tests):
+ ABC (regexes)
+ Algorithm::Soundex
+ Algorithm::Diff
+ Algorithm::Viterbi
+ BSON ("nom" branch works)
+ CGI::Application
+ Config::INI (Method 'ast' not found for invocant of class 'Nil')
+ DateTime::Parse
+ DateTime::Utils
+ Digest::MD5
+ Exemel (Method 'nodes' not found for invocant of class 'Nil')
+ HTML::Template
+ HTTP::Client
+ IRC::Utils
+ Lingua::EN::Numbers::Ordinal – only one test! Come on!
+ List::Utils
+ Math::Prime
+ Math::Quaternion
+ messagepack-pm6
+ MIME::Types
+ Nonogram
+ MongoDB ("nom" branch works)
+ Perl6::Literate
+ perl6-puppet-parser
+ Plorusin
+ String::CRC32
+ Testing
+ Test::Builder
+ Text::CSV – Method 'at_key' not found for invocant of class 'Any'
+ Text-Levenshtein
+ Text-Tabs-Wrap
+ Yapsi
 
# Broken (don't build):
+ Algorithm::Viterbi – doesn't build: Method 'list' not found for invocant of class 'Undef'
+ Bennu              – Proto regex body must be {*} (or <*> or <...>, which are deprecated)
+ bioperl6           – In "has" declaration, typename Bio::Strand must be predeclared (or marked as declarative with :: prefix)
+ Datetime::Parse    – CHECK FAILED: Undefined routine '&chars' called
+ Datetime::Utils    – Object of type 'Sub' cannot be referenced without having been assigned a serialization context
+ DBDI               – The following packages were stubbed but not defined: java::sql::Connection, java::sql::Driver
+ Digest::SHA256     – Confused at line 3, near "module Dig"
+ Druid              – Could not find Web::Request
+ Facter             – CHECK FAILED: Undefined routine '&Facter' called (line 1)
+ faz                – Attribute %!components not declared in class ComponentProxy
+ form               – Missing block at line 31, near "when Align"
+ GGE                – Enumeration values must be known at compile time
+ Hash::Has          – Null PMC access in set_pmc_keyed()
+ HashConfig         – error:imcc:syntax error, unexpected PREG, expecting '(' ('$P1')
+ HTTP::Server::Simple – No applicable candidates found to dispatch to for 'trait_mod:<of>'
+ io-prompt         – Dynamic variable %*VM not found
+ Math::Model        – Incorrect pre-compiled version of lib/SVG/Plot.pm loaded (I believe that's a Rakudobug)
+ Math::Polynomial   - Object of type 'Sub' cannot be referenced without having been assigned a serialization context
+ Math::Vector       – Unable to parse blockoid, couldn't find final '}' at line 46
+ november           – Could not find Digest::MD5
+ JSON::RPC          – error:imcc:syntax error, unexpected PREG, expecting '(' ('$P1')
+ JSON::Tiny         – protoregexes not yet implemented at line 10, near ";\ntoken va"
+ Perl6-Math-Quaternion – Object of type 'Sub' cannot be referenced without having been assigned a serialization context
+ perl6-sqlite       – Could not find SQLite3:from<parrot>
+ Sort::Naturally    – A symbol &nsort has already been exported
+ statistics-lite    – This appears to be Perl 5 code. If you intended it to be Perl 6 code, please use a Perl 6 style package block
+ SVG::Plot          - PAST::Compiler can't compile node of type SVG::Plot::AxisPosition
+ TestML             – Too late for semicolon form of $*PKGDECL definition at line 13, near "has $.meta"
+ Test::Mock         – Cannot understand $!log in this context at line 56, near ".log-metho"
+ Text::Diff         – Confused at line 1, near "package Te"
+ Text::Wrap         – Method 'rxtype' not found for invocant of class 'PAST;Regex'
+ Tree::Simple       – =begin must be followed by an identifier; (did you mean "=begin pod"?)
+ URI                – Malformed $*PKGDECL at line 46, near "=> $init_g"
                       Typed arrays/hashes/callables not yet implemented at line 45, near ", Bool :$n"
+ Vector             – Object of type 'Sub' cannot be referenced without having been assigned a serialization context
+ xml                – Unrecognized regex metacharacter (must be quoted to match literally)
+ XML::OPML          – =begin without matching =end

# Depends on a broken module:
+ Cache::Memcached     – String::CRC32
+ Flower               – Exemel
+ Math::Model          - SVG::Plot
+ MiniDBI              – NativeCall
+ IO::Prompter         - Testing
+ JSON::RPC            – LWP::Simple
+ LWP::Simple          – URI
+ MPD                  – NativeCall
+ SDL                  — NativeCall
+ Tardis               – Yapsi
+ Text::Diff           – Algorithm::Diff
+ WWW::App             – Mime::Types
+ XXX                  – YAML
+ YAML                 – TestML

# No data:
The rest of them
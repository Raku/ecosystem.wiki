# Working:
+ Acme::Meow
+ Term::ANSIColor
+ IoC
+ ufo
+ Text::Tabs
+ XML::Writer
+ SVG
+ Math::RungeKutta

# Broken (failing tests):
+ ABC
+ Algorithm::Soundex
+ Algorithm::Diff
+ Benchmark
+ BSON
+ Config::INI
+ DateTime::Parse
+ DateTime::Utils
+ Digest::Sum
+ String::CRC32
+ Exemel
+ HTML::Template
+ MIME::Base64
+ Math::Quaternion
+ Numbers::Ordinal
+ Math::Prime
 
# Broken (don't build):
+ Algorithm::Viterbi – doesn't build: Method 'list' not found for invocant of class 'Undef'
+ CGI::Application   – Symbol '$callback' not predeclared in <anonymous> (lib/CGI/Application.pm:62)
+ Digest::SHA256     – Confused at line 3, near "module Dig"
+ File::Tools        – Could not find sub &warn
+ Hash::Has          – Null PMC access in set_pmc_keyed()
+ HashConfig         – error:imcc:syntax error, unexpected PREG, expecting '(' ('$P1')
+ JSON::RPC          – error:imcc:syntax error, unexpected PREG, expecting '(' ('$P1')
+ JSON::Tiny         – protoregexes not yet implemented at line 10, near ";\ntoken va"
+ List::Utils        – Null PMC access in set_pmc_keyed()
+ Sort::Naturally    – A symbol &nsort has already been exported
+ Test::Mock         – Cannot understand $!log in this context at line 56, near ".log-metho"
+ Text::Diff         – Confused at line 1, near "package Te"
+ URI                – Malformed $*PKGDECL at line 46, near "=> $init_g"
                       Typed arrays/hashes/callables not yet implemented at line 45, near ", Bool :$n"
+ Text::Wrap         – Method 'rxtype' not found for invocant of class 'PAST;Regex'
+ SVG::Plot          - PAST::Compiler can't compile node of type SVG::Plot::AxisPosition
+ CGI::Application   - Symbol '$callback' not predeclared in <anonymous> (lib/CGI/Application.pm:62)

# Depends on a broken module:
Math::Model          - SVG::Plot

# No data:
The rest of them
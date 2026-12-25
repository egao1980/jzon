## v1.1.4.5 (egao1980 fork)

Changes relative to [v1.1.4.4](#v1144-egao1980-fork)

* `(parse "")` signals `json-eof-error`, not a `TYPE-ERROR` (upstream Zulu-Inuoe/jzon#92, from `develop`)
* The same for empty octet vectors and empty streams: `%calc-pos` gives line 1, column 0 when nothing was read

## v1.1.4.4 (egao1980 fork)

Changes relative to [v1.1.4.3](#v1143-egao1980-fork)

* ABCL (`char-code-limit` #x10000): a code point past U+FFFF reads as its UTF-16 surrogate pair of characters, as Java strings hold it, instead of a character with the high bits dropped. Covers `\uD834\uDD1E` escapes, raw 4-octet UTF-8 in octet vectors, binary streams and pathnames (read as octets there: ABCL's UTF-8 file streams mangle them). Other Lisps unchanged.
* `stringify` keeps writing surrogate characters as `\uXXXX`, so on ABCL a pair goes out as its escaped pair and parses back to the same string

## v1.1.4.3 (egao1980 fork)

Changes relative to [v1.1.4.2](#v1142-egao1980-fork)

* Fix a full WARNING compiling `%read-json-string` on SBCL 2.6.7 x86-64 (string accumulator declared `(vector character)`)

## v1.1.4.2 (egao1980 fork)

Changes relative to [v1.1.4.1](#v1141-egao1980-fork)

* `parse` accepts a lone surrogate escape (`\uD83D` with no low half after it, or a lone `\uDC00`): it keeps the code point where the Lisp has surrogate characters (SBCL), as `JSON.parse` and Python `json.loads` do, else U+FFFD
* `stringify` writes surrogate characters as `\uXXXX` escapes, as `JSON.stringify` does, so the output is valid UTF-8

## v1.1.4.1 (egao1980 fork)

Changes relative to [v1.1.4](#v114)

* Fix surrogate pairs past plane 1 decoding to the wrong code point (`logior` → `+`); drop when upstream merges the fix

## v1.1.4

Changes relative to [v1.1.3](#v113)

* Skip optional failing unit test on ECL (https://github.com/Zulu-Inuoe/jzon/issues/59)
* CLISP suport by removing PLN usage (https://github.com/Zulu-Inuoe/jzon/issues/53)
* Fix bogus float serialization for certain floats (thanks https://github.com/atgreen)

## v1.1.3

Changes relative to [v1.1.2](#v112)

* LispWorks 8 Structure Serialization
* Fix error when reading/writing from/to pathnames on LispWorks (https://github.com/Zulu-Inuoe/jzon/issues/56)
* Export `jzon:parser`
* Fix unit tests on LispWorks (https://github.com/Zulu-Inuoe/jzon/issues/57)
* Fix stack overflow on deeply nested JSON on SBCL 2.3.10+

## v1.1.2

Changes relative to [v1.1.1](#v111)

* Fix printing non-square multidimensional arrays https://github.com/Zulu-Inuoe/jzon/issues/43
* Fix serializing CLOS objects on LispWorks https://github.com/Zulu-Inuoe/jzon/issues/49
* `jzon:span` support for `cl:stream`
* Fix serializing non-square multidimensional arrays https://github.com/Zulu-Inuoe/jzon/pull/44
* Can now test jzon via `asdf:test-system` https://github.com/Zulu-Inuoe/jzon/pull/51

## v1.1.1

Changes relative to [v1.1.0](#v110)

* **Major fix** - Fix printing floating point without fractional or exponent parts. https://github.com/Zulu-Inuoe/jzon/issues/45

## v1.1.0

Changes relative to [v1.0.0](#v100)

* [ECL][ecl] Support https://github.com/Zulu-Inuoe/jzon/issues/36
* Add `jzon:parse-next-element` utility function for parsing a full element using the streaming reader.
* bugfix - signal `jzon:json-eof-error` when we encounter an incomplete unicode escape sequence such as `\uAD`. Used to signal `cl:type-error`.
* bugfix - `jzon:parse-next` no longer returns 3 values on `:object-key`
* Add `jzon:span` for easier subsequence support for `jzon:parse` and `jzon:parser` https://github.com/Zulu-Inuoe/jzon/issues/30
* `jzon:parse-next` no longer 'over-reads' strings, objects, and arrays.
* `allow-multiple-content` in reader functions now prevents jzon from scanning content after the toplevel object to signal error. Can be used to support formats like [JSON Lines][json-lines].
* faster parsing from (vector (unsigned-byte 8)) and binary streams https://github.com/Zulu-Inuoe/jzon/issues/29
* bugfix - `allow-trailing-comma` was not being properly applied when reading from vectors or pathnames
* bugfix - `max-string-length` was not being properly applied when reading from vectors or pathnames
* `max-depth` in reader/writer functions can now be set to `t` to indicate 'default'
* Fix Clozure Common Lisp, and LispWorks support https://github.com/Zulu-Inuoe/jzon/issues/27
* Add new `jzon:json-limit-error` conditions so users can discriminate between invalid JSON, and JSON that exceeds set limits
* Signal `jzon:json-write-error` rather than `error` when issuing invalid commands to `jzon:writer`
* Resolve issues around `max-string-length` and introduce the ability to choose default `t` and 'no limit' `nil`

Incompatible changes relative to [v1.0.0](#v100):

* `:key-fn` being `nil` now disables pooling, and `t` enables the default pool for `jzon:parse` and `jzon:make-parser`. This is for consistency with other arguments.

## v1.0.0

Initial Release

:tada:

[json-lines]: https://jsonlines.org/
[ecl]: https://gitlab.com/embeddable-common-lisp/ecl

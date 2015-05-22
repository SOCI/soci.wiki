This is a tentative roadmap or wish list with no specific dates attached yet shown below. For detailed roadmap discussion and agreed tasks assigned to future releases, refer to the [Issues Milestones](https://github.com/SOCI/soci/issues/milestones).

If you'd like to discuss anything listed below or anything new, you are welcome to do so and post to [SOCI mailing lists](https://sourceforge.net/p/soci/mailman/).

## Future

* C++11 support
  * [#336](https://github.com/SOCI/soci/pull/336) adds support for C++11 compilation mode
  * Switch would mean SOCI would be no longer backward compatible with C++03 or previous versions.
* New API for DDL operations to provide unified way to ```CREATE```, ```DROP``` and ```ALTER``` database objects.
* New backend for [VoltDB](https://github.com/VoltDB/voltdb)
* New backend for Microsoft SQL Server (native, not based on ODBC, see [FreeTDS](http://www.freetds.org))
* New backend for Sybase (see [FreeTDS](http://www.freetds.org))
* ~~New backend for DB2.~~ (already in 3.2).
* Neo4j + Cipher support?
* [NoSQL](http://en.wikipedia.org/wiki/NoSQL) support?
  * New backend for [Apache CouchDB](http://couchdb.apache.org/)

## Version 4.0.0 (future)

* [v4.0.0 milestone](https://github.com/SOCI/soci/milestones/4.0.0)
* Rename headers from ```.h``` to ```.hpp``` and replace ```-``` with ```_``` in all file names.
* Complete support for C++ integer types (see [[RFC1]])
* Create backend-specific namespaces and drop backend name prefix from names (i.e. ```odbc_soci_error``` would become ```odbc::soci_error```)
* Refactor public API to Non-Virtual Interface Idiom (NVI).
* [#332](https://github.com/SOCI/soci/issues/332) Documentation in Markdown with [Sphinx](http://sphinx-doc.org/) (or [cldoc](jessevdk.github.io/cldoc/))
* Add BOOLEAN data type support.
* Add NUMERIC/DECIMAL data type support (prototype for ```soci::numeric``` in [mloskot/postgresql](https://github.com/mloskot/workshop/tree/master/postgresql), alternative is [Boost.Multiprecision](http://www.boost.org/libs/multiprecision/))
* Add BINARY data transfer support
  * Critical if we would like to support features like (geometry, raster or point cloud data types) and geometry data available in most DBMS.
* Add Unit Tests with mocking
  * [Alex Ott](https://github.com/alexott)'s article on [Test-driven development and unit testing](http://alexott.net/en/cpp/CppTestingIntro.html) with brief [discussion](http://alexott.net/en/cpp/CppTestingIntro.html#comment-821532900) with Alex on Boost.Test and [Turtle](http://turtle.sourceforge.net/) (Boost-oriented library, might be proposed).
* Style unification
  * [ClangFormat](http://clang.llvm.org/docs/ClangFormat.html) could make it easy.

## Version 3.2.4 (next, no release planned)

* See [[Branches]] for details on [release/3.2](https://github.com/SOCI/soci/tree/release/3.2) maintenance
* [3.2.4 milestone](https://github.com/SOCI/soci/milestones/3.2.4)

## Version 3.2.3 (current)

* [3.2.3 milestone](https://github.com/SOCI/soci/milestones/3.2.3)

## Version 3.2.2

* [3.2.2 milestone](https://github.com/SOCI/soci/issues?milestone=5)

## Version 3.2.1

* [3.2.1 milestone](https://github.com/SOCI/soci/issues?milestone=4)

## Version 3.2.0

* [3.2.0 milestone](https://github.com/SOCI/soci/issues?milestone=3)

## Version 3.1.0 (minimal maintenance, preferably none)

* Bug fixes reported to SOCI 3.1.0 and earlier versions will be released with SOCI 3.2.0 or SOCI 4.0.0.

## Version 2.X.Y (not maintained)

* If you use SOCI 2.X.Y, you should update ASAP.
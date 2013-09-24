This is a tentative roadmap or wish list with no specific dates attached yet shown below. For detailed roadmap discussion and agreed tasks assigned to future releases, refer to the [Issues Milestones](https://github.com/SOCI/soci/issues/milestones).

If you'd like to discuss anything listed below or anything new, you are welcome to do so and post to [SOCI mailing lists](https://sourceforge.net/p/soci/mailman/).

## Future

* Migration to C++11
  * Implies SOCI would be no longer backward compatible with C++03 or previous versions.
* New API for DDL operations to provide unified way to ```CREATE```, ```DROP``` and ```ALTER``` database objects.
* New backend for [VoltDB](https://github.com/VoltDB/voltdb)
* New backend for Microsoft SQL Server (native, not based on ODBC, see [FreeTDS](http://www.freetds.org))
* New backend for Sybase (see [FreeTDS](http://www.freetds.org))
* ~~New backend for DB2.~~ (already in 3.2).
* [NoSQL](http://en.wikipedia.org/wiki/NoSQL) support?
  * New backend for [Apache CouchDB](http://couchdb.apache.org/)

## Version 4.0.0 (future)

* [v4.0.0 milestone](https://github.com/SOCI/soci/issues?milestone=1)
* [#25](https://github.com/SOCI/soci/issues/25) - Buried headers - install SOCI headers in a dedicated subdirectory ```{includedir}/soci```, similarly to [Boost](http://boost.org) headers.
  * This may be a good opportunity to switch headers extension from ```.h``` to ```.hpp``` and replace ```-``` with ```_``` in all file names.
* Complete support for C++ integer types (see [[RFC1]])
* [#51](https://github.com/SOCI/soci/issues/51) - Throw on truncation if no indicator if provided instead of silently ignoring it, virtually guaranteeing bugs in the code.
* Create backend-specific namespaces and drop backend name prefix from names (i.e. ```odbc_soci_error``` would become ```odbc::soci_error```)
* Refactor public API to Non-Virtual Interface Idiom (NVI).
* Documentation:
  * Maintain and host for each release separately (old docs for SOCI 3.x.y, new docs for SOCI 4.0.0, etc.)
  * Use simple unobtrusive plain-text format: Markdown, reStructured-Text, [Boost QuickBook](www.boost.org/tools/quickbook/index.html).
  * Generate end-user documentation in various HTML and other formats: [Sphinx](http://sphinx-doc.org/) or [Boost QuickBook](www.boost.org/tools/quickbook/index.html)
  * The LLVM thread on [Moving to Sphinx for LLVM and friends documentation](http://lists.cs.uiuc.edu/pipermail/llvmdev/2010-August/thread.html) gives very good insights on QuickBook vs Sphinx, and why it's worth to make producing docs easy!
  * Examples: [cpp-netlib](http://cpp-netlib.org) website and docs based on Sphinx (see [rationale](http://cpp-netlib.org/) explained)
* Add BOOLEAN data type support.
* Add NUMERIC/DECIMAL data type support (prototype for ```soci::numeric``` in [mloskot/postgresql](https://github.com/mloskot/workshop/tree/master/postgresql), alternative is [Boost.Multiprecision](http://www.boost.org/libs/multiprecision/))
* Add BINARY data transfer support
  * Critical if we would like to support features like (geometry, raster or point cloud data types) and geometry data available in most DBMS.
* **New tests**:
  * Unit tests with mocking
  * Integration tests against real databases
  * Modular maintainable implementationbased on one of popular frameworks like big fully-featured (Boost.UTF, googletest) or lightweight ([C++ TUT](http://tut-framework.sourceforge.net/) or [CATCH](https://github.com/philsquared/Catch))
  * [Alex Ott](https://github.com/alexott)'s article on [Test-driven development and unit testing](http://alexott.net/en/cpp/CppTestingIntro.html) with brief [discussion](http://alexott.net/en/cpp/CppTestingIntro.html#comment-821532900) with Alex on Boost.Test and [Turtle](http://turtle.sourceforge.net/) (Boost-oriented library, might be proposed).
* Style unification
  * [ClangFormat](http://clang.llvm.org/docs/ClangFormat.html) could make it easy.


## Version 3.x.y (next)

* [3.x.y milestone](https://github.com/SOCI/soci/issues?milestone=7)

https://github.com/SOCI/soci/issues?milestone=7&state=open

## Version 3.2.2 (current)

* [3.2.2 milestone](https://github.com/SOCI/soci/issues?milestone=5)

## Version 3.2.1

* [3.2.1 milestone](https://github.com/SOCI/soci/issues?milestone=4)

## Version 3.2.0

* [3.2.0 milestone](https://github.com/SOCI/soci/issues?milestone=3)

## Version 3.1.0 (minimal maintenance, preferably none)

* Bug fixes reported to SOCI 3.1.0 and earlier versions will be released with SOCI 3.2.0 or SOCI 4.0.0.

## Version 2.X.Y (not maintained)

* If you use SOCI 2.X.Y, you should update ASAP.
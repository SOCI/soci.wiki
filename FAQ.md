This page lists Frequently Asked Questions about SOCI project. Feel free to contribute new question or both question and answer by adding a new section below.

## What is SOCI?

SOCI is a database access library written in C++.

Originally developed by [Maciej Sobczak](http://www.msobczak.com/) as **Simple Oracle Call Interface** (SOCI), as a C++ friendly alternative to [OCI][oci] interface in Oracle.

Later, several new database backends have been developed for SOCI, thus the long name has lost its practicality. Currently, if you like, SOCI may stand for _Simple Open (Database) Call Interface_ or something similar.

## What databases are supported?

You can find all available database backends implemented for SOCI in the [src/backends][master] directory of the source tree, where each subdirectory is named after a database.

The current list of supported database backends included in officially released of SOCI versions is given in the [documentation][socisf].

## What compilers are supported?

Generally, any fairly recent C++ compilers should be able to compile SOCI sources.

We don't have any means to test SOCI against every compiler in every version available. We do our best to keep SOCI tested with the following compilers:

* GCC 4.x on Linux
* Visual C++ from Visual Studio 2010 and Visual Studio 2012 on Windows.
* clang on OSX and Linux

If anyone has compiled SOCI using MinGW, please feel free to add the details above.

# Firebird

_TODO_

# MySQL

_TODO_

# MySQL

_TODO_

# ODBC

_TODO_

# Oracle

_TODO_

# PostgreSQL

_TODO_

[master]:https://github.com/SOCI/soci/tree/master/
[socisf]:http://soci.sourceforge.net/
[oci]:http://www.oracle.com/technetwork/database/features/oci/index.html
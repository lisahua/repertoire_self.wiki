1. comment out benchmark/php-deps/Makefile cp flex line
2. edit benchmark/lighttpd/Makefile wget pure line to http://ftp.cs.stanford.edu/pub/exim/pcre/
3. hg cannot be used in Ubuntu with Python 2.7. Has to comment out benchmark/Makefile: hg with gmp and python.
Copy gmp-src and python-src from build/benchmark/ to benchmark/


1. Ubuntu 14.04 has bug with Python 2.7 thus hg(Mercurial) cannot be used.


http://redmine.lighttpd.net/projects/lighttpd/repository/1/revisions/2662/diff
https://hg.python.org/cpython/rev/69935
http://git.savannah.gnu.org/cgit/gzip.git/commit/?id=884ef6
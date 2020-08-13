Ripped from https://www.gnu.org/software/libtool/manual/html_node/Updating-version-info.html.

1. Update the version info of all shared libraries:
    * In src/lib/Makefile.am and src/gtk-helpers/Makefile.am locate lines with `-version-info c:r:a` where __c__ (current), __r__ (revision) and __a__ (age) are numbers. Follow these steps when updating them:
        1.  If the library source code has changed at all since the last update (since last release), then increment revision (‘c:r:a’ becomes ‘c:r+1:a’).
        2. If any interfaces have been added, removed, or changed since the last update, increment current, and set revision to 0.
        3. If any interfaces have been added since the last public release, then increment age.
        4. If any interfaces have been removed or changed since the last public release, then set age to 0. 

Refer to https://github.com/abrt/abrt/wiki/Release-Process for general steps for Autotools projects.

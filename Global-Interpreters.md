The "global-interpreters" branch contains code to support non-JDK IDEs, most notably CLion.

The interpreter is located in this order:

1. Run/Debug Configuration interpreter path (if "Use Module SDK" is unchecked)
2. Module SDK interpreter path (if Module exists and Module SDK is set)
3. Project SDK interpeter path (if Project SDK is set)
4. Global Default interpreter path (if a Default interpreter is defined)

To scan/re-scan for installed interpreters, click the Refresh button beside the list.

![Global Interpreters Screenshot](https://bitbucket.org/repo/jga8o/images/1644591918-Screenshot%20from%202016-01-29%2018-46-57.png)
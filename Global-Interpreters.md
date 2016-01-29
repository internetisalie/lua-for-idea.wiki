The "global-interpreters" branch contains code to support non-JDK IDEs, most notably CLion.

The interpreter is located in this order:

1. Run/Debug Configuration interpreter path (if "Use Module SDK" is unchecked)
2. Module SDK interpreter path (if Module exists and Module SDK is set)
3. Project SDK interpeter path (if Project SDK is set)
4. Global Default interpreter path (if a Default interpreter is defined)

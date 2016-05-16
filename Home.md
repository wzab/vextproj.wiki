## TODO

1. Support for git repositories. For IP blocks handled by "include" it should be possible to define, that the sources should be checked out (using git archive?) as specific version from specific repository starting from specific directory. If the particular IP block is developped, then it should be included directly from the local clone of the repository [[1]](http://stackoverflow.com/questions/2866358/git-checkout-only-files-without-repository).
That solution allows also having different versions of IP subblocks used in different bocks of the design as long as those blocks are marked OOC. Different versions are exported into different directories and then included into appropriate OOC blocksets.
1. Support for conditional commands in EPRJ files (e.g. depending on the platform - different lowest level blocks should be included for Xilinx and for Altera - idea suggested by Marek Gumiński)
1. The above point of course implies that the port for Altera/Quartus is finished. It is in very initial stage yet...




This guide is for installing the EFI-EST back-end tools and dependencies.

## Dependencies

### Perl
THe `XML::Writer`, `XML::LibXML`, `XML::Parser`, `DBI`, `DBD::SQLite`, `DBD::mysql`, `List::MoreUtils`, `File::Slurp`, `Array::Utils`, `Capture::Tiny`, and `GD` modules are used by the EFI tools. Most of these modules should come installed with a typical Perl installation.

#### Solutions for Non-Administrators TO-DO
If the required Perl modules are not available, follow the instructions at [[https://metacpan.org/pod/local::lib#The-bootstrapping-technique]].

### R
The R software package for statistical computation and graphics is used to generate graphs for analyzing EST computations.  If it is not already installed on your system, use your Linux package management system (e.g. `apt-get` or `yum`) to install R.  If that option is not available, download a binary by going to one of [the R software mirror repositories](https://cran.r-project.org/mirrors.html), and installing it by following the instructions in the Advanced Installation section below.

* BLAST 2.2

# Prerequisits #

Before trying to compile ffead-cpp make sure you have installed the
following software packages,

- c++ compiler
- autotools
- ssl libraries
- zlib

To use the ORM feature provided by the sdorm module, you would also need a couple of additional libraries,

- odbc (for **SQL** databases)
- mongoc/bson (for **mongodb**)
- uuid

To use the caching feature provided by the cache module, you need,

- libmemcached, libmemcachedutil and libmemcachedprotocol (for **memcached**)
- libhiredis (for **redis**)


**Dependency intsallation for Operating Systems**

**MAC OS X**

*Make sure Xcode is installed or at-least the Command line tools are present*

	#Install homebrew first using,
	ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go/install)"

	#Install openssl,
	brew install openssl

	#Install unixodbc
	brew install unixodbc

**SOLARIS** 

	pkgutil -y -i autoconf automake libtool unixodbc unixodbc_dev libssl1_0_0 libssl_dev

**BSD**

	(portsnap fetch extract/portsnap fetch update)
	cd /usr/ports/security/openssl && make install
	cd /usr/ports/databases/unixODBC && make install
	cd /usr/ports/devel/autoconf && make install
	cd /usr/ports/devel/automake && make install
	cd /usr/ports/devel/libtool && make install

**Unix/Linux**

	#For Redhat/Centos
	yum install gcc-c++ glibc-headers readline libyaml-devel readline-devel zlib zlib-devel openssl openssl-devel unixODBC unixODBC-devel autoconf automake libtool

	#For Ubuntu/Debian
	apt-get install bison build-essential libyaml-dev libreadline6 libreadline6-dev zlib1g zlib1g-dev libssl libssl-dev unixODBC unixODBC-devel autoconf automake libtool

**CYGWIN(x86)**

*To install dependencies on cygwin use the cygwin setup.exe/setup-x86.exe to add required packages, package names are,*

	gcc-g++
	autoconf (select all 3 packages - Wrapper scripts, Script builder and Extension package of m4 macros)
	automake (select all packages including versions 1.10 through to the recent one and the Wrapper scripts)	
    bison,yacc,flex,gdb,readline,binutils
    libtool, libltdl

	#Download ftp://ftp.unixodbc.org/pub/unixODBC/unixODBC-2.3.2.tar.gz
		then "./configure" and "make install" as usual

	#Download openssl source code from https://github.com/openssl/openssl 
		then "./configure" and "make install" as usual

    #You can even downloand and build/install openssl/unixODBC yourself

**MINGW(x86)**

	#Install mingw and msys
	mingw-get update(command line)

	#Then using the MinGW installation Manager or command line install the beloe mentioned packages
	mingw-get install mingw-developer-toolkit(command line)

	#Make sure you have autotools, autoconf, automake, libtool, libltdl, gcc, gcc-c++ installed
	mingw-get install msys-base(command line)
	mingw-get install mingw32-libpthreadgc(command line)
	mingw-get install mingw32-libz(command line)
	mingw-get install mingw32-zlib(command line)

	#Download ftp://ftp.unixodbc.org/pub/unixODBC/unixODBC-2.3.2.tar.gz	and make the following changes to the following files in the uniODBC distribution
		- uodbc_extras.h (comment line 76 - extern int strncasecmp (const char *s1, const char *s2, int n );)
		- include/ini.h (add the below lines before the last #endif
							#define EOVERFLOW 139
							#define EWOULDBLOCK EAGAIN
						 )
		then "./configure" and "make install" as usual
	
	#Download the latest source ditsribution from https://code.google.com/p/dlfcn-win32
		then "./configure --enable-static=yes --enable-shared=yes" and "make  install"
	
	#Follow instructions at http://go.kblog.us/2009/07/mingw-porting-gnu-regex-to-windows.html	to install libregex in mingw	
	#Follow instructions at https://qt-project.org/wiki/Compiling-OpenSSL-with-MinGW to install openssl libraries and development files in mingw	
	#Warning - installing msys regex/openssl libraries would not be useful here as we will be natively building ffead-cpp on mingw and hence we need mingw compiled libraries

**MINGW-W64**

	Setup autoconf, automake and libtool, Download
	    http://ftp.gnu.org/gnu/autoconf/autoconf-2.65.tar.gz
	    http://ftp.gnu.org/gnu/automake/automake-1.11.1.tar.gz
	    http://ftp.gnu.org/gnu/libtool/libtool-2.4.tar.gz
		extract each and run './configure --prefix=/mingw && make install'
	Setup OpenSSL, Download and extract 
		https://github.com/openssl/openssl/releases
		./Configure -â€”prefix=/mingw no-idea no-mdc2 no-rc5 shared mingw64
		make depend && make && make install
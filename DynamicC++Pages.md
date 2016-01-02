# Dynamic C++ Pages #

A Dynamic C++ page (DCP) is a hybrid HTML page that can contain C++ code interspersed in between. The resulting C++ code is compiled and built at run-time. Every DCP page can have a single header section, multiple body sections, multiple import declarations and multiple function sections.

Tags for sections

1. `<DCPH>` - Header
2. `<DCPB>` - Body
3. `<DCPF>` - Function

An implicit `screen` object is also provided in order to emit HTML to the resulting page from within function and body blocks. The `<import>` tag is used to import another DCP page withing a given DCP page.

Example DCP page

<u>testheader.dcp</u>

		
	<input type="submit"/>
	lsdflsdkfjsdlflk
	<DCPB>
		string h1;
		h1 = "sdfsdf";
	</DCPB>
	
	<input type="submit"/>
	
	<DCPB>
		cout << h1 << flush;
	</DCPB>

<u>test.dcp</u>

	<DCPH>
		#include "string"
		#include <iostream>
		using namespace std;
	</DCPH>
	<html>
	<head>
	</head>
	<body>
	<input type="1"/>
	lsdflsdkfjsdlflk
	<DCPB>
		string h;
		h = "sdfsdf";
	</DCPB>
	<import>testheader.dcp</import>
	<input type="2"/>
	<input type="3"/>
	
	<DCPB>
		screen << "<button>From Screen</button>";
		cout << h << flush;
	</DCPB>
	
	<DCPF>
		void printscrn()
		{
			cout << "sdfsdfsdf" << flush;
		}
	</DCPF>
	
	</body>
	</html>

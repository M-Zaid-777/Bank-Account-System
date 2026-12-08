Bank Account System project files
=================================

See ../README.md for setup, usage, and current limitations.

Bank Account.vcxproj defines the Windows console application. It has Debug
and Release configurations for Win32 and targets the Visual C++ 2012
(v110) toolset. The .vcxproj.filters file groups files in Solution Explorer.

Bank Account.cpp includes MainMenu.h, which contains main() and the console
menu. Account.h implements account records and balance operations. Time.h,
logo.h, and Bar.h provide the console display helpers.

stdafx.cpp builds the precompiled header for stdafx.h. targetver.h includes
the Windows SDK version header.

Records are stored in memory for the current session. Persistent storage
has yet to be implemented.

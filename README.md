# Bank Account System

A menu-driven C++ program for managing bank account records. It was built as a university project and runs as a Windows console application.

## What it does

- Creates and maintains account-holder records.
- Handles deposits, withdrawals, and balance enquiries.
- Lets the user list, update, and delete records through menu options.
- Stores account records in a linked list. The data is cleared when the program closes.

## Project files

- `Bank Account.sln` is the Visual Studio solution.
- `Bank Account/Bank Account.cpp` is the source file compiled by the project. It includes `MainMenu.h`, where `main()` is defined.
- `Bank Account/MainMenu.h` contains the main menu and application flow.
- `Bank Account/Account.h` defines account data and operations.

## Build it locally

1. Open `Bank Account.sln` in Visual Studio on Windows with the **Desktop development with C++** workload and a Windows SDK installed.
2. Choose the `Win32` platform. The solution defines `Debug` and `Release` configurations and was created with the Visual C++ 2012 (`v110`) toolset. If `v110` is unavailable, retarget the project to an installed toolset and SDK.
3. Build the solution and start the console application. The project uses `stdafx.h` for precompiled headers. If the compiler reports that the header is missing from `Bank Account.cpp`, include it before `MainMenu.h` or update the precompiled header settings for that source file.

## Known limitations

- File or database storage, including SQLite, has yet to be implemented.
- The console prompts for identity and contact details. Use sample data when trying the university project.

## Hosting

GitHub can host the source code, but GitHub Pages cannot run a C++ console program.

## License

No license file was included with the project. Confirm ownership and asset permissions before redistributing it.

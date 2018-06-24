Compiling CCEmuX from Java source code is extremely simple.

1. Download the source files from the repository, using the download button in the top right.

2. Extract the source code in an easily accessible location (such as your desktop).

3. Open the extracted folder.

4. Windows users, hold your left hand shift key and right click in file explorer, then select PowerShell (or command prompt if that's what your file explorer gives you). macOS users, go to your Applications folder, into your Utilities folder and open your terminal. Linux users and macOS users, I expect at this point you know how to use your terminals, you are after all building a programming based computer emulator. Tsk.

5. type `./gradlew build` and wait for the build to succeed.

6. Navigate to ./build/libs and you'll have 4 Jar files.

7. Run the `cc` Jar for normal CC emulation or the `cct` Jar for CCTweaked compatible emulation.


Firstly, ensure you have the following installed:
- [CMake](https://cmake.org/) - Check by seeing if you can execute the `cmake` command in your terminal
- [Doxygen](https://www.doxygen.nl/) - Check by trying to execute `doxygen` (Non-windows) or see if you have the doxywizard executable (Windows)

# Initial Setup
Firstly, clone the repository:

```sh
git clone https://github.com/Questionable-Engineering-Decisions/Hortrog
```

Once the repository is cloned, open it in Visual Studio Code. After a short while it should prompt you to install the *Recommended Extensions*:

![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/f4c74837-bcdc-4f61-ae5d-da8cd96b1ffc)

This will take you to the Extensions view, where you should install the recommended extensions:

![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/b6c4c07f-96eb-49c1-934c-5c97aef1164e)

When you open a `.cpp` file, the `clangd` extension should prompt you to install the language server (if not already installed):

![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/c75c2304-a5b7-437c-a77f-a0b3799f16de)


# Building
After installing CMake Tools it will prompt you to configure the project, which you should accept:

![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/293d765c-224c-4eff-8322-0cad26c55ddb)

Depending on your platform, you will then be prompted so select a preset. Select whichever one is available to you:

![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/c82b3977-97e6-490f-87a2-34e97884e6a0)

**NOTE:** The `windows` preset requires the use of the MSVC compiler, which can be installed using the Visual Studio Installer

After this CMake will configure the project and setup all the dependencies. This may take a significant amount of time depending on your internet connection, so go have a coffee/tea while you wait :). Once configured, you should see something like this:

![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/3cb9501c-47ad-4b1c-ac81-2b372d9cc0f1)

To compile the project, you can simply hit `F7`. This will compile both the main executable and the test executables and will also take quite a bit of time.
![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/362e8e64-f110-4978-9043-50f978573b71)


# Running
To run the final executable, press `Shift+F5`. On first use, you will be prompted to select which launch target to run. Select `COS214_FinalProject`

![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/2af5be95-95a8-471e-8f1b-50a356d94a6b)

After a while it should build and execute the project and - if all went well - you should be greeted with a window:

![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/0c50a73e-7093-4e19-b676-7eda3afaeaaf)

# Contributing
A couple of things to note:
1. When you get an unresolved link error when compiling, this is most probably cause it didn't pick up a .cpp file. Just reconfigure the project (as seen above)
2. When you add any asset files, be sure to rebuild the project (F7 by default). This copies the assets to the right folder before you execute the program

# Testing
To run unit tests, go the `Testing` tab, where you should see a button to execute all the tests:

![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/25525445/1d1f3c4c-10b9-4952-bf3e-8e93660c1e5f)



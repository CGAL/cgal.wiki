# Compile GMP for Windows with Visual Studio

## Compile GMP using vcpkg

* Install VCPKG with (see [here](https://vcpkg.io/en/getting-started.html) for more details). Note that the third command (`cmd`) should be run from the `x64 Native Tools Command Prompt for VS 2022` (or another version of your choice):
```
git clone https://github.com/Microsoft/vcpkg --depth=1
cd vcpkg
cmd /c bootstrap-vcpkg.bat
```

* Compile GMP with vcpkg (still in the Native VS command prompt) with
```
vcpkg install gmp --triplet=x64-windows-static
```

At the end of the compilation process, a message mentioning the path to a ZIP archive is displayed. In my setup, it was 
```
Stored binary cache: "C:\Users\Me\AppData\Local\vcpkg\archives\da\da0a40b7e8a4e8d8e5bceb23a9367183e50f797aee81a97fde84886e5412bd1e.zip"
```

Unzip this archive, it contains the headers and libraries to use GMP.

## Add custom compiler options


## About MPIR
It is also possible to install [MPIR](https://mpir.org/) instead of GMP. MPIR is a fork of GMP, with same interface.
To install MPIR, run `vcpkg install mpir`. Note that this requires to delete GMP package first, because only one of MPIR or GMP can be installed.

## Sources
* [how to compile gmp for windows using Visual Studio](https://stackoverflow.com/questions/47359417/how-to-compile-gmp-for-windows-using-visual-studio)
* [add compiler flags to vcpkg on windows](https://stackoverflow.com/questions/57118853/how-to-add-a-compiler-option-to-every-port-being-built)

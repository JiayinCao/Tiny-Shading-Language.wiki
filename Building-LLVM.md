TSL comes with pre-compiled LLVM. However, for some reason, if there is a need to compile LLVM manually, below are the steps.

# LLVM source code
TSL is built with LLVM 10. Though in theory, it should be fine to use newer version as long as future versions are backward compatible, it is still suggested to use llvm 10.0 as this is the version tsl is built with.
To access llvm 10.0, here is the [link](https://github.com/llvm/llvm-project/releases/tag/llvmorg-10.0.0).


# Compiling on MacOS
As Apple is transiting from Intel Mac to Apple Silicon, there are two different platforms available on the market.

Note, be very careful when do cross compiling. The following method may or may not work. However, if you are building Arm build on an Arm Mac or Intel build on an Intel Mac, it should work.

## Compiling on Arm Mac
Simply run the following command on Mac in the root directory of the source code.
- mkdir build
- cd build
- cmake -DLLVM_TARGET_ARCH=aarch64 -DCMAKE_INSTALL_PREFIX=./llvm -DCMAKE_BUILD_TYPE=Release ../llvm
- make -j 6
- make install

After these steps, there will be a new folder ```llvm``` in the newly created ```build``` folder. And copying the folder to tsl dependency folder should work.

## Compiling on Intel Mac
Simply run the following command on Intel Mac in the root directory of the source code.
- mkdir build
- cd build
- cmake -DLLVM_TARGET_ARCH=host -DCMAKE_INSTALL_PREFIX=./llvm -DCMAKE_BUILD_TYPE=Release ../llvm
- make -j 6
- make install

After these steps, there will be a new folder ```llvm``` in the newly created ```build``` folder. And copying the folder to tsl dependency folder should work.
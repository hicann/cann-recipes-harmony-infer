# AscendCL

English | [简体中文](README.md)

<span style="font-size:24px;">harmony_acl provides ACL APIs unified with the Ascend platform, making it convenient for you to deploy model inference based on the same set of APIs</span>

## Prerequisites

### Development Environment

Use Ubuntu 24.04 LTS or later and install the build-essential package, which provides the host-side compilation environment for building the UT. You can install it with the following command.
`sudo apt-get install build-essential`

### Project Compilation Tools

Open the website <https://developer.huawei.com/consumer/en/download/command-line-tools-for-hmos>, download the native development environment commandline-tools-linux-x64 for linux, and refer to <https://developer.huawei.com/consumer/en/doc/harmonyos-guides/build-with-ndk-cmake> to set up the ohos development environment. Configure the directory where the downloaded and extracted command-line-tools on the host machine is located into the CMD_LINE_TOOLS_DIR variable in build.sh.

### Project Compilation Dependency Environment Preparation

1. Obtain dependency header files from the CANN repository
By default, manual processing is not required; they are obtained automatically in the build.sh script. If the git command in the build script fails, refer to the following websites and click the download button on gitcode to download the file packages.
Put the downloaded file packages into the cann-recipes-harmony-infer/harmony_acl/depends directory.

        (1) runtime/acl  Visit the website https://gitcode.com/cann/runtime/tree/master/include/external/acl, download the file package named runtime-master-include-external-acl.zip, and place it in the depends directory.

        (2) ge  Visit the website https://gitcode.com/cann/ge/tree/master/inc, download the file package named ge-master-inc.zip, and place it in the depends directory.

        (3) metadef  Visit the website https://gitcode.com/cann/metadef/tree/master/inc, download the file package named metadef-master-inc.zip, and place it in the depends directory.

2. Obtain the json processing header file
Handle it in the same way as above. By default, manual processing is not required. If the script fails, visit the website <https://gitcode.com/GitHub_Trending/js/json/tags/v3.12.0>, download the v3.12.0 source (zip), and place it in the depends directory.

3. Install the gtest development package
You can install it with the following command: `sudo apt-get install libgtest-dev`

## Compilation

After completing the above dependency operations, go to the harmony_acl directory under the source code directory of the cann-recipes-harmony-infer repository and execute the script ./build.sh.

## Test and Run

For ut running, after compilation is complete, cd into the build/ut directory, run the command export LD_LIBRARY_PATH=`pwd` to configure the environment variables, and then execute ./ascendcl_ut.

## Development Guide

The header files of the ascendcl library are in the cann-recipes-harmony-infer/harmony_acl/include directory, and the library file libhiai_ascendcl.so is in the cann-recipes-harmony-infer/harmony_acl/build directory. For integration, refer to the [acl documentation](docs/en/acl.md).

# exqudens-conan-libusb

## how-to-create-github-conan-package

01. `cmake -P cmake/util.cmake -- conan_create_github_package URL https://github.com/libusb/libusb/archive/refs/tags/v1.0.26.zip EXPECTED_MD5 f929f80f6af30a0570a289c7c9b09399 NAME github-libusb VERSION 1.0.26 USER exqudens CHANNEL development CHECK_FILE README`
01. *(optional)* check `conan list 'github-libusb/1.0.26:*'`
01. *(optional)* check ``conan cache path 'github-libusb/1.0.26:${conan list-output-packages[0]}'``
01. *(optional)* check ``ls -1a ${conan-cache-path-output}``
01. *(optional)* `conan upload github-libusb/1.0.26 --remote gitlab`

## how-to-test-all-presets

01. `git clean -xdf`
01. `cmake --list-presets | cut -d ':' -f2 | xargs -I '{}' echo '{}' | xargs -I '{}' bash -c "cmake --preset {} || exit 255"`
01. `cmake --list-presets | cut -d ':' -f2 | xargs -I '{}' echo '{}' | xargs -I '{}' bash -c "cmake --build --preset {} --target cmake-test || exit 255"`

## how-to-build-all-presets

01. `git clean -xdf`
01. `cmake --list-presets | cut -d ':' -f2 | xargs -I '{}' echo '{}' | xargs -I '{}' bash -c "cmake --preset {} || exit 255"`
01. `cmake --list-presets | cut -d ':' -f2 | xargs -I '{}' echo '{}' | xargs -I '{}' bash -c "cmake --build --preset {} --target cmake-install || exit 255"`

## how-to-export-all-presets

01. `conan list 'libusb/*'`
01. `conan remove -c 'libusb'`
01. `git clean -xdf`
01. `cmake --list-presets | cut -d ':' -f2 | xargs -I '{}' echo '{}' | xargs -I '{}' bash -c "cmake --preset {} || exit 255"`
01. `cmake --list-presets | cut -d ':' -f2 | xargs -I '{}' echo '{}' | xargs -I '{}' bash -c "cmake --build --preset {} --target conan-export || exit 255"`

## vscode

01. `git clean -xdf`
01. `cmake --preset ${preset}`
01. `cmake --build --preset ${preset} --target vscode`
01. use vscode debugger launch configurations: `test-app`

### extensions

For `command-variable-launch.json`
use [Command Variable](https://marketplace.visualstudio.com/items?itemName=rioj7.command-variable#pickstringremember) `version >= v1.69.0`

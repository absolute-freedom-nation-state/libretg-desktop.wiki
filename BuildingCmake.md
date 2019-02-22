`git clone --recursive git@github.com:absolute-freedom-nation-state/libretg-desktop.git tdesktop`

Workaround for Breakpad's broken build:
```
pwd
/home/user/tbuild/Libraries/breakpad/out/Default
cd ../../src
mv testing testing.orig
git clone https://github.com/google/googletest testing
cd tools
../../../gyp/gyp  --depth=. --generator-output=.. -Goutput_dir=../out tools.gyp --format=cmake
cd ../../out/Default
cp ../../src/tools/mac/symupload/minidump_upload.m ../../src/tools/linux/symupload/minidump_upload.m
```

https://github.com/telegramdesktop/tdesktop/issues/4285
https://github.com/telegramdesktop/tdesktop/issues/4275

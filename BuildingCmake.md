`git clone --recursive git@github.com:absolute-freedom-nation-state/libretg-desktop.git tdesktop`

Workaround for Breakpad's broken build:
```
pwd
/home/user/tbuild/Libraries/breakpad/out/Default
cd ../../src
mv testing testing.orig
git clone https://github.com/google/googletest testing
```

https://github.com/telegramdesktop/tdesktop/issues/4285
https://github.com/telegramdesktop/tdesktop/issues/4275

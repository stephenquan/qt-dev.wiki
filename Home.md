Welcome to the qt-dev wiki!

~/Qt5.10.0/5.10.0/clang_64/mkspecs/macx-clang
QMAKE_MAC_SDK = macosx10.13

If that doesn't work create a symbolic link in
/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs

In my case Qt wanted to use MacOSX10.12.sdk but I only had MacOSX10.13.sdk so I did:

sudo ln -s MacOSX10.13.sdk MacOSX10.12.sdk

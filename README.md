name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -o JarvisAI.zip
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: temurin
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.11.1'
      - run: gradle assembleDebug --stacktrace
        working-directory: JarvisAI
      - uses: actions/upload-artifact@v4
        with:
          name: JarvisAI-apk
          path: JarvisAI/app/build/outputs/apk/debug/app-debug.apk

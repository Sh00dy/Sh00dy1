name: Build APK

on:
  push:
      branches: [ main ]
        pull_request:
            branches: [ main ]

            jobs:
              lint:
                  runs-on: ubuntu-latest
                      steps:
                            - uses: actions/checkout@v4

                                  - uses: actions/setup-java@v4
                                          with:
                                                    java-version: '17'
                                                              distribution: 'temurin'
                                                                        cache: gradle

                                                                              - run: chmod +x gradlew

                                                                                    - name: Run Lint
                                                                                            run: ./gradlew lint

                                                                                              test:
                                                                                                  runs-on: ubuntu-latest
                                                                                                      steps:
                                                                                                            - uses: actions/checkout@v4

                                                                                                                  - uses: actions/setup-java@v4
                                                                                                                          with:
                                                                                                                                    java-version: '17'
                                                                                                                                              distribution: 'temurin'
                                                                                                                                                        cache: gradle

                                                                                                                                                              - run: chmod +x gradlew

                                                                                                                                                                    - name: Run Unit Tests
                                                                                                                                                                            run: ./gradlew test

                                                                                                                                                                              build-debug:
                                                                                                                                                                                  runs-on: ubuntu-latest
                                                                                                                                                                                      needs: [ lint, test ]
                                                                                                                                                                                          steps:
                                                                                                                                                                                                - uses: actions/checkout@v4

                                                                                                                                                                                                      - uses: actions/setup-java@v4
                                                                                                                                                                                                              with:
                                                                                                                                                                                                                        java-version: '17'
                                                                                                                                                                                                                                  distribution: 'temurin'
                                                                                                                                                                                                                                            cache: gradle

                                                                                                                                                                                                                                                  - run: chmod +x gradlew

                                                                                                                                                                                                                                                        - name: Build Debug APK
                                                                                                                                                                                                                                                                run: ./gradlew assembleDebug

                                                                                                                                                                                                                                                                      - name: Upload Debug APK
                                                                                                                                                                                                                                                                              uses: actions/upload-artifact@v4
                                                                                                                                                                                                                                                                                      with:
                                                                                                                                                                                                                                                                                                name: app-debug
                                                                                                                                                                                                                                                                                                          path: app/build/outputs/apk/debug/app-debug.apk
                                                                                                                                                                                                                                                                                                                    retention-days: 30

                                                                                                                                                                                                                                                                                                                      build-release:
                                                                                                                                                                                                                                                                                                                          runs-on: ubuntu-latest
                                                                                                                                                                                                                                                                                                                              needs: [ lint, test ]
                                                                                                                                                                                                                                                                                                                                  if: github.ref == 'refs/heads/main' && github.event_name == 'push'
                                                                                                                                                                                                                                                                                                                                      steps:
                                                                                                                                                                                                                                                                                                                                            - uses: actions/checkout@v4

                                                                                                                                                                                                                                                                                                                                                  - uses: actions/setup-java@v4
                                                                                                                                                                                                                                                                                                                                                          with:
                                                                                                                                                                                                                                                                                                                                                                    java-version: '17'
                                                                                                                                                                                                                                                                                                                                                                              distribution: 'temurin'
                                                                                                                                                                                                                                                                                                                                                                                        cache: gradle

                                                                                                                                                                                                                                                                                                                                                                                              - run: chmod +x gradlew

                                                                                                                                                                                                                                                                                                                                                                                                    - name: Build Release APK
                                                                                                                                                                                                                                                                                                                                                                                                            run: ./gradlew assembleRelease

                                                                                                                                                                                                                                                                                                                                                                                                                  - name: Upload Release APK
                                                                                                                                                                                                                                                                                                                                                                                                                          uses: actions/upload-artifact@v4
                                                                                                                                                                                                                                                                                                                                                                                                                                  with:
                                                                                                                                                                                                                                                                                                                                                                                                                                            name: app-release
                                                                                                                                                                                                                                                                                                                                                                                                                                                      path: app/build/outputs/apk/release/app-release.apk
                                                                                                                                                                                                                                                                                                                                                                                                                                                                retention-days: 90
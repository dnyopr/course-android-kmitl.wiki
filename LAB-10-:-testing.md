### mobile testing

### unit testing


เอาไว้เก็บผลของcoverage
```
debug {
    testCoverageEnabled true
}
```

ระบุเวอร์ชั่น
```
jacoco {
    toolVersion = "0.7.4+"
}
```

android studio ไม่เก็บผลของunit test

เป็นการcustomให้มันเก็บบ หรือignorอันที่ไม่ต้องการไป
```
task fullCoverageReport -ตั้งเองได้จ้า-(type: JacocoReport) {
    dependsOn 'createDebugCoverageReport'
    dependsOn 'testDebugUnitTest'
    reports {
        xml.enabled = true
        html.enabled = true
    }

    def fileFilter = ['**/R.class', '**/R$*.class', '**/BuildConfig.*', '**/Manifest*.*',
                      '**/*Test*.*', 'android/**/*.*',
                      '**/*_MembersInjector.class',
                      '**/Dagger*Component.class',
                      '**/Dagger*Component$Builder.class',
                      '**/*_*Factory.class',
                      '**/*ComponentImpl.class',
                      '**/*SubComponentBuilder.class']
    def debugTree = fileTree(dir: "${buildDir}/intermediates/classes/debug", excludes: fileFilter)
    def mainSrc = "${project.projectDir}/src/main/java"

    sourceDirectories = files([mainSrc])
    classDirectories = files([debugTree])
    executionData = fileTree(dir: "$buildDir", includes: [
            "jacoco/testDebugUnitTest.exec",
            "outputs/code-coverage/connected/*coverage.ec"
    ])
}
```
ความลำบากคือต้องเซ็ตเอง



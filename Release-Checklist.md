For publishing a release we should do:
- adapt code, close issues
- tag it
    `git tag vX.Y.Z`
    `git push origin vX.Y.Z`
- build locally
    `cd openhab2-master/git/openhab2-addons/addons/binding/org.openhab.binding.resol`
    `mvn -DskipChecks=true clean install`
- checkin into git releases branch
    `git checkout resolReleases`
    `git commit org.openhab.binding.resol-2.2.0.jar`
- publish on marketplace

if you get
`java.lang.UnsupportedClassVersionError: org/eclipse/tycho/core/p2/P2ArtifactRepositoryLayout : Unsupported major.minor version 52.0`
you likely forgot to set the PATH to the correct JDK.
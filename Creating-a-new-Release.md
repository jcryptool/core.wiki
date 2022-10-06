The weekly build process involves a number of steps, all integrated into a scripted procedure:

1) Checking for changed subprojects (100+) since the last release [1]
2) updating version numbers for all subprojects and features containing them
3) build the release using maven
4) sign the release using our signing server
5) upload the update site to cryptool.org
6) upload the release artifacts (zip, tar) to github.com/jcryptool/core/releases
7) upload the release artifacts (zip, tar) to cryptool.org
8) tag the new release version
9) push the changed files back to the original repository.

## Prerequisites

As can be gleaned, this is an involved process. Notably, there are permissions and keys required for:
- working with the cryptool.org server for artifact upload
- working with the cryptool signing server for JCrypTool to sign the release
- working with github.com/jcryptool/releases programmatically to upload the release
  - /home/snuc/sandbox/bct/nets/sub/jctbuild/src/main/scala/libjctbuild/SimleiGithub.scala `releaseupload_token`
    - https://docs.github.com/en/enterprise-server@3.4/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token


 To be able to set up your machine to perform you will have to acquire permission/keys to connect to the JCT signing server. Contact the CrypTool project lead for the following components:
- Key to connect to cryptool.org

[1] This is done using git tags; every weekly build is tagged in git and the git log shows which projects have changed. For this, all pertinent repositories are required to have that tag in their history.